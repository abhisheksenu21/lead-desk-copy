# Incident 1: Late-night leads missing from the daily digest
## file: server/lib/digest.js
## Problem

What was happening?

Leads created shortly after midnight IST did not appear in the daily summary.
## How I found it

How was the issue investigated?

I checked the date-window calculation in server/lib/digest.js and tested its boundaries with the timezone set to UTC.
## Root Cause

Why was the bug happening?

The start time had no offset, so it depended on the server's local timezone. Under UTC the window began at 05:30 IST.
## Fix

What code was changed?

Added +05:30 to the start time and corrected the misleading comment.

**Before**
```javascript // The server runs in the Mumbai region, so local midnight is IST midnight.
const start = new Date(`${ymd}T00:00:00`);
``` 
**After**
```javascript Explicit IST offset, so the window does not depend on the server timezone.
const start = new Date(`${ymd}T00:00:00+05:30`);
``` 
**Updated code**
```javascript 
const IST_OFFSET_MS = 5.5 * 60 * 60 * 1000;
const SALES_HEAD = 'sales-head@leaddesk.example';

// The daily summary covers "yesterday" in India (IST).
export function digestWindow(now = new Date()) {
  const ymd = new Date(now.getTime() - 24 * 60 * 60 * 1000 + IST_OFFSET_MS).toISOString().slice(0, 10);
  // Explicit IST offset, so the window does not depend on the server timezone.
  const start = new Date(`${ymd}T00:00:00+05:30`);
  const end = new Date(`${ymd}T23:59:59.999+05:30`);
  return { ymd, start, end };
}

export async function runDigest(db, mailer, now = new Date()) {
  const { ymd, start, end } = digestWindow(now);
  const leads = db
    .prepare('SELECT id, name, email, team, created_at FROM leads WHERE created_at >= ? AND created_at <= ? ORDER BY created_at')
    .all(start.toISOString(), end.toISOString());

  const lines = leads.map((l) => `- ${l.name} (${l.email}), ${l.team}`);
  const body = leads.length ? `${leads.length} new leads on ${ymd}:\n${lines.join('\n')}` : `No new leads on ${ymd}.`;
  await mailer.send({ to: SALES_HEAD, subject: `Lead summary for ${ymd}`, body });

  return { date: ymd, count: leads.length, leads };
}
``` 
## Test

What regression test was added?

Two tests in ```server/lib/digest.test.js:``` exact window limits, and which boundary leads are included.

## Verification

Did the test pass?

Run on an isolated copy with Node 22 (node --test). Before the fix: 0 passed, 2 failed. After the fix: 2 passed, 0 failed.
The actual project's test suite has not been run yet.

# Incident 2: Managers could see every team's leads
## File: server/lib/access.js.

## Problem

What was happening?
Users with the manager role had access to every team's leads

## How I Found It


How was the issue investigated?

I compared the code of ```leadScope()``` with the access rules documented above it..

## Root Cause

Why was the bug happening?

Admins and managers shared one condition, so both received '1 = 1' (no filter).

## Fix

What code was changed?

Added a separate manager condition: 'leads.team = ?' with ```[user.team].```
**Before**
```javascript 
if (user.role === 'admin' || user.role === 'manager') return { where: '1 = 1', params: [] };
``` 
**After**
```javascript 
if (user.role === 'admin') return { where: '1 = 1', params: [] };
if (user.role === 'manager') return { where: 'leads.team = ?', params: [user.team] };
``` 
**Updated code**
```javascript 
// Who can see which leads.
//   admin   - every lead
//   manager - every lead in their team
//   member  - leads in their team that are assigned to them or unassigned
export function leadScope(user) {
  if (user.role === 'admin') return { where: '1 = 1', params: [] };
  if (user.role === 'manager') return { where: 'leads.team = ?', params: [user.team] };
  return {
    where: 'leads.team = ? AND (leads.owner_id = ? OR leads.owner_id IS NULL)',
    params: [user.team, user.id],
  };
}
``` 
## Test

What regression test was added?

A manager team-scope test, plus checks for admin and member behaviour.

## Verification

Did the test pass?

Run earlier on an isolated copy with ```Node 22 (node --test)```. Before the fix: 2 passed, 1 failed. After the fix: 3 passed, 0 failed.

The actual project's test suite has not been run yet.


# Incident 3: Managers could see every team's leads
## File: server/app.js.

## Problem

What was happening?

The dashboard count of today's leads fell below the real number.

## How I Found It

How was the issue investigated?

I traced leadsToday through ```server/app.js``` and tested a newly started app with leads already in the database.

## Root Cause

Why was the bug happening?

The count was held in memory and lost on restart. Its day boundary also depended on the server's timezone.

## Fix

What code was changed?
Removed the in-memory counter. /api/stats now counts today's (IST) leads from the database.

**Before**
```javascript 
let leadsToday = 0;
let counterDay = clock().toDateString();
// ...
if (clock().toDateString() !== counterDay) {
  counterDay = clock().toDateString();
  leadsToday = 0;
}
leadsToday += 1;
// ...
res.json({ leadsToday });
``` 
**After**
```javascript 
// Counted from the database, for the current day in India (IST).
app.get('/api/stats', (req, res) => {
  const ymd = new Date(clock().getTime() + 5.5 * 60 * 60 * 1000).toISOString().slice(0, 10);
  const start = new Date(`${ymd}T00:00:00+05:30`).toISOString();
  const { count } = db
    .prepare('SELECT COUNT(*) AS count FROM leads WHERE datetime(created_at) >= datetime(?)')
    .get(start);
  res.json({ leadsToday: count });
});
``` 
**Updated code**
```javascript 
import express from 'express';
import { createMailer } from './lib/mailer.js';
import { leadScope } from './lib/access.js';
import { runDigest } from './lib/digest.js';

const TEAMS = ['sales', 'accounts'];

export function createApp({ db, mailer = createMailer(db), clock = () => new Date() } = {}) {
  const app = express();
  app.use(express.json());

  function currentUser(req) {
    const id = Number(req.get('x-user-id'));
    if (!id) return null;
    return db.prepare('SELECT * FROM users WHERE id = ?').get(id) ?? null;
  }

  function requireUser(req, res, next) {
    const user = currentUser(req);
    if (!user) return res.status(401).json({ error: 'Not signed in' });
    req.user = user;
    next();
  }

  // Returns the lead only if this user is allowed to see it.
  function findVisibleLead(user, id) {
    const scope = leadScope(user);
    return db.prepare(`SELECT * FROM leads WHERE leads.id = ? AND (${scope.where})`).get(Number(id), ...scope.params);
  }

  app.get('/api/health', (req, res) => res.json({ ok: true }));

  app.get('/api/users', (req, res) => {
    res.json(db.prepare('SELECT id, name, role, team FROM users ORDER BY id').all());
  });

  // Public enquiry form.
  app.post('/api/leads', async (req, res) => {
    const { name, email, phone, message, team, submission_id } = req.body ?? {};
    if (!name?.trim() || !email?.includes('@') || !message?.trim()) {
      return res.status(400).json({ error: 'Name, a valid email and a message are required' });
    }
    const leadTeam = TEAMS.includes(team) ? team : 'sales';

    await mailer.send({
      to: email,
      subject: 'Thanks for your enquiry',
      body: `Hi ${name.trim()}, thanks for getting in touch. Our ${leadTeam} team will reply shortly.`,
    });

    const result = db
      .prepare('INSERT INTO leads (name, email, phone, message, team, submission_id) VALUES (?, ?, ?, ?, ?, ?)')
      .run(name.trim(), email.trim(), phone ?? null, message.trim(), leadTeam, submission_id ?? null);

    res.status(201).json({ id: Number(result.lastInsertRowid) });
  });

  // Counted from the database, for the current day in India (IST).
  app.get('/api/stats', (req, res) => {
    const ymd = new Date(clock().getTime() + 5.5 * 60 * 60 * 1000).toISOString().slice(0, 10);
    const start = new Date(`${ymd}T00:00:00+05:30`).toISOString();
    const { count } = db
      .prepare('SELECT COUNT(*) AS count FROM leads WHERE datetime(created_at) >= datetime(?)')
      .get(start);
    res.json({ leadsToday: count });
  });

  app.get('/api/leads', requireUser, (req, res) => {
    const scope = leadScope(req.user);
    const leads = db
      .prepare(`SELECT * FROM leads WHERE ${scope.where} ORDER BY created_at DESC`)
      .all(...scope.params);

    const rows = leads.map((lead) => {
      const owner = lead.owner_id ? db.prepare('SELECT name FROM users WHERE id = ?').get(lead.owner_id) : null;
      const { count } = db.prepare('SELECT COUNT(*) AS count FROM notes WHERE lead_id = ?').get(lead.id);
      return { ...lead, owner_name: owner?.name ?? null, notes_count: count };
    });

    res.json(rows);
  });

  app.get('/api/leads/:id', requireUser, (req, res) => {
    const lead = findVisibleLead(req.user, req.params.id);
    if (!lead) return res.status(404).json({ error: 'Lead not found' });

    const notes = db
      .prepare(
        `SELECT notes.id, notes.content AS text, notes.created_at, users.name AS author
         FROM notes JOIN users ON users.id = notes.author_id
         WHERE notes.lead_id = ? ORDER BY notes.created_at`,
      )
      .all(lead.id);

    res.json({ ...lead, notes });
  });

  app.post('/api/leads/:id/notes', requireUser, (req, res) => {
    const text = req.body?.text?.trim();
    if (!text) return res.status(400).json({ error: 'Note text is required' });
    const lead = findVisibleLead(req.user, req.params.id);
    if (!lead) return res.status(404).json({ error: 'Lead not found' });

    const result = db
      .prepare('INSERT INTO notes (lead_id, author_id, body, content) VALUES (?, ?, ?, ?)')
      .run(lead.id, req.user.id, text, text);
    res.status(201).json({ id: Number(result.lastInsertRowid) });
  });

  // Called by the scheduler every morning at 9:00 AM IST.
  app.post('/api/internal/digest', async (req, res) => {
    res.json(await runDigest(db, mailer, clock()));
  });

  return app;
}
``` 
## Test

What regression test was added?

```server/app.stats.test.js:``` restart persistence and the new-day boundary.

## Verification

Did the test pass?

Run on an isolated copy with Node 22, using a stand-in for Express and a test schema.
Before the fix: 1 passed, 1 failed (restart test). After the fix: 2 passed, 0 failed.
The new-day test passed both times, so it guards behaviour rather than reproducing the bug.
Not yet run with real Express or the project's test suite.


# Incident 4: Leads list is slow
## File: server/app.js.

## Problem

What was happening?

The leads list took longer to load as the number of leads grew.

## How I Found It

How was the issue investigated?

I read the ```GET /api/leads``` route and counted the database queries in a test.

## Root Cause

Why was the bug happening?

The route ran extra queries for each lead's owner name and note ```count (N+1).```

## Fix

What code was changed?
Replaced the per-lead queries with one query using joins and a grouped note count.

**Before**
```javascript 
const rows = leads.map((lead) => {
  const owner = lead.owner_id ? db.prepare('SELECT name FROM users WHERE id = ?').get(lead.owner_id) : null;
  const { count } = db.prepare('SELECT COUNT(*) AS count FROM notes WHERE lead_id = ?').get(lead.id);
  return { ...lead, owner_name: owner?.name ?? null, notes_count: count };
});
``` 
**After**
```javascript 
// One query for the whole list, instead of two extra queries per lead.
const rows = db
  .prepare(
    `SELECT leads.*, users.name AS owner_name, COALESCE(n.total, 0) AS notes_count
     FROM leads
     LEFT JOIN users ON users.id = leads.owner_id
     LEFT JOIN (SELECT lead_id, COUNT(*) AS total FROM notes GROUP BY lead_id) AS n ON n.lead_id = leads.id
     WHERE ${scope.where}
     ORDER BY leads.created_at DESC`,
  )
  .all(...scope.params);
``` 
**Updated code**
```javascript 
import express from 'express';
import { createMailer } from './lib/mailer.js';
import { leadScope } from './lib/access.js';
import { runDigest } from './lib/digest.js';

const TEAMS = ['sales', 'accounts'];

export function createApp({ db, mailer = createMailer(db), clock = () => new Date() } = {}) {
  const app = express();
  app.use(express.json());

  function currentUser(req) {
    const id = Number(req.get('x-user-id'));
    if (!id) return null;
    return db.prepare('SELECT * FROM users WHERE id = ?').get(id) ?? null;
  }

  function requireUser(req, res, next) {
    const user = currentUser(req);
    if (!user) return res.status(401).json({ error: 'Not signed in' });
    req.user = user;
    next();
  }

  // Returns the lead only if this user is allowed to see it.
  function findVisibleLead(user, id) {
    const scope = leadScope(user);
    return db.prepare(`SELECT * FROM leads WHERE leads.id = ? AND (${scope.where})`).get(Number(id), ...scope.params);
  }

  app.get('/api/health', (req, res) => res.json({ ok: true }));

  app.get('/api/users', (req, res) => {
    res.json(db.prepare('SELECT id, name, role, team FROM users ORDER BY id').all());
  });

  // Public enquiry form.
  app.post('/api/leads', async (req, res) => {
    const { name, email, phone, message, team, submission_id } = req.body ?? {};
    if (!name?.trim() || !email?.includes('@') || !message?.trim()) {
      return res.status(400).json({ error: 'Name, a valid email and a message are required' });
    }
    const leadTeam = TEAMS.includes(team) ? team : 'sales';

    await mailer.send({
      to: email,
      subject: 'Thanks for your enquiry',
      body: `Hi ${name.trim()}, thanks for getting in touch. Our ${leadTeam} team will reply shortly.`,
    });

    const result = db
      .prepare('INSERT INTO leads (name, email, phone, message, team, submission_id) VALUES (?, ?, ?, ?, ?, ?)')
      .run(name.trim(), email.trim(), phone ?? null, message.trim(), leadTeam, submission_id ?? null);

    res.status(201).json({ id: Number(result.lastInsertRowid) });
  });

  // Counted from the database, for the current day in India (IST).
  app.get('/api/stats', (req, res) => {
    const ymd = new Date(clock().getTime() + 5.5 * 60 * 60 * 1000).toISOString().slice(0, 10);
    const start = new Date(`${ymd}T00:00:00+05:30`).toISOString();
    const { count } = db
      .prepare('SELECT COUNT(*) AS count FROM leads WHERE datetime(created_at) >= datetime(?)')
      .get(start);
    res.json({ leadsToday: count });
  });

  app.get('/api/leads', requireUser, (req, res) => {
    const scope = leadScope(req.user);

    // One query for the whole list, instead of two extra queries per lead.
    const rows = db
      .prepare(
        `SELECT leads.*, users.name AS owner_name, COALESCE(n.total, 0) AS notes_count
         FROM leads
         LEFT JOIN users ON users.id = leads.owner_id
         LEFT JOIN (SELECT lead_id, COUNT(*) AS total FROM notes GROUP BY lead_id) AS n ON n.lead_id = leads.id
         WHERE ${scope.where}
         ORDER BY leads.created_at DESC`,
      )
      .all(...scope.params);

    res.json(rows);
  });

  app.get('/api/leads/:id', requireUser, (req, res) => {
    const lead = findVisibleLead(req.user, req.params.id);
    if (!lead) return res.status(404).json({ error: 'Lead not found' });

    const notes = db
      .prepare(
        `SELECT notes.id, notes.content AS text, notes.created_at, users.name AS author
         FROM notes JOIN users ON users.id = notes.author_id
         WHERE notes.lead_id = ? ORDER BY notes.created_at`,
      )
      .all(lead.id);

    res.json({ ...lead, notes });
  });

  app.post('/api/leads/:id/notes', requireUser, (req, res) => {
    const text = req.body?.text?.trim();
    if (!text) return res.status(400).json({ error: 'Note text is required' });
    const lead = findVisibleLead(req.user, req.params.id);
    if (!lead) return res.status(404).json({ error: 'Lead not found' });

    const result = db
      .prepare('INSERT INTO notes (lead_id, author_id, body, content) VALUES (?, ?, ?, ?)')
      .run(lead.id, req.user.id, text, text);
    res.status(201).json({ id: Number(result.lastInsertRowid) });
  });

  // Called by the scheduler every morning at 9:00 AM IST.
  app.post('/api/internal/digest', async (req, res) => {
    res.json(await runDigest(db, mailer, clock()));
  });

  return app;
}
``` 
## Test

What regression test was added?

```server/app.list.test.js: ``` fixed query count, and unchanged order, names, counts and scope.

## Verification

Did the test pass?

Run on an isolated copy with Node 22, using a stand-in for Express and a test schema.
Before the fix: 1 passed, 1 failed (query count). After the fix: 2 passed, 0 failed.
Query count was tested, not load time. Not yet run with real Express or the project's test suite.


# Incident 5: Old notes appear empty
## File: server/migrations/003_notes_content.sql

## Problem

What was happening?

Notes created before the content column was added showed no text.

## How I Found It

How was the issue investigated?

I read migration 003 and ran it against a test database containing old notes.

## Root Cause

Why was the bug happening?

The backfill used WHERE content IS NOT NULL, which matched no rows.

## Fix

What code was changed?
Added migration 004 to copy body into content where content is NULL.

**Before**
```javascript 
UPDATE notes SET content = body WHERE content IS NOT NULL;
``` 
**After**
```javascript 
-- 003 copied nothing because of an inverted condition. Fill in the missing text.
UPDATE notes SET content = body WHERE content IS NULL;
``` 
**Updated code**
```javascript 
-- Notes move to a new `content` column so we can store longer, formatted text.
-- `body` is kept for now and will be dropped in a later release.
ALTER TABLE notes ADD COLUMN content TEXT;
UPDATE notes SET content = body WHERE content IS NULL;
``` 
## Test

What regression test was added?

```server/migrations.notes.test.js``` checks that old notes keep their text.
## Verification

Did the test pass?

Run on a test database with Node 22. Before the fix: failed. After the fix: passed.
Not yet run through the project's migration runner.


# Incident 6: Duplicate leads and duplicate thank-you emails
## File: server/app.js.

## Problem

What was happening?

Notes created before the content column was added showed no text.

## How I Found It

How was the issue investigated?

I read migration 003 and ran it against a test database containing old notes.

## Root Cause

Why was the bug happening?

The backfill used WHERE content IS NOT NULL, which matched no rows.

## Fix

What code was changed?
Added migration 004 to copy body into content where content is NULL.

**issue 1**
```javascript 
await mailer.send({ ... });

const result = db
  .prepare('INSERT INTO leads (...) VALUES (?, ?, ?, ?, ?, ?)')
  .run(..., submission_id ?? null);
```

**issue 2**
```javascript // The lead is saved first, so a mail failure cannot lose it.
try {
  await mailer.send({
    to: email,
    subject: 'Thanks for your enquiry',
    body: `Hi ${name.trim()}, thanks for getting in touch. Our ${leadTeam} team will reply shortly.`,
  });
} catch (err) {
  console.error('Thank-you email failed for lead', Number(result.lastInsertRowid), err.message);
}
```
**Updatd code**
```javascript 
import express from 'express';
import { createMailer } from './lib/mailer.js';
import { leadScope } from './lib/access.js';
import { runDigest } from './lib/digest.js';

const TEAMS = ['sales', 'accounts'];

export function createApp({ db, mailer = createMailer(db), clock = () => new Date() } = {}) {
  const app = express();
  app.use(express.json());

  function currentUser(req) {
    const id = Number(req.get('x-user-id'));
    if (!id) return null;
    return db.prepare('SELECT * FROM users WHERE id = ?').get(id) ?? null;
  }

  function requireUser(req, res, next) {
    const user = currentUser(req);
    if (!user) return res.status(401).json({ error: 'Not signed in' });
    req.user = user;
    next();
  }

  // Returns the lead only if this user is allowed to see it.
  function findVisibleLead(user, id) {
    const scope = leadScope(user);
    return db.prepare(`SELECT * FROM leads WHERE leads.id = ? AND (${scope.where})`).get(Number(id), ...scope.params);
  }

  app.get('/api/health', (req, res) => res.json({ ok: true }));

  app.get('/api/users', (req, res) => {
    res.json(db.prepare('SELECT id, name, role, team FROM users ORDER BY id').all());
  });

  // Public enquiry form.
  app.post('/api/leads', async (req, res) => {
    const { name, email, phone, message, team, submission_id } = req.body ?? {};
    if (!name?.trim() || !email?.includes('@') || !message?.trim()) {
      return res.status(400).json({ error: 'Name, a valid email and a message are required' });
    }
    const leadTeam = TEAMS.includes(team) ? team : 'sales';

    // A retry or double click sends the same submission_id. There is no await between
    // this check and the insert, so two requests in this process cannot both pass it.
    if (submission_id) {
      const existing = db.prepare('SELECT id FROM leads WHERE submission_id = ?').get(submission_id);
      if (existing) return res.status(201).json({ id: Number(existing.id) });
    }

    const result = db
      .prepare('INSERT INTO leads (name, email, phone, message, team, submission_id) VALUES (?, ?, ?, ?, ?, ?)')
      .run(name.trim(), email.trim(), phone ?? null, message.trim(), leadTeam, submission_id ?? null);

    // The lead is saved first, so a mail failure cannot lose it.
    try {
      await mailer.send({
        to: email,
        subject: 'Thanks for your enquiry',
        body: `Hi ${name.trim()}, thanks for getting in touch. Our ${leadTeam} team will reply shortly.`,
      });
    } catch (err) {
      console.error('Thank-you email failed for lead', Number(result.lastInsertRowid), err.message);
    }

    res.status(201).json({ id: Number(result.lastInsertRowid) });
  });

  // Counted from the database, for the current day in India (IST).
  app.get('/api/stats', (req, res) => {
    const ymd = new Date(clock().getTime() + 5.5 * 60 * 60 * 1000).toISOString().slice(0, 10);
    const start = new Date(`${ymd}T00:00:00+05:30`).toISOString();
    const { count } = db
      .prepare('SELECT COUNT(*) AS count FROM leads WHERE datetime(created_at) >= datetime(?)')
      .get(start);
    res.json({ leadsToday: count });
  });

  app.get('/api/leads', requireUser, (req, res) => {
    const scope = leadScope(req.user);

    // One query for the whole list, instead of two extra queries per lead.
    const rows = db
      .prepare(
        `SELECT leads.*, users.name AS owner_name, COALESCE(n.total, 0) AS notes_count
         FROM leads
         LEFT JOIN users ON users.id = leads.owner_id
         LEFT JOIN (SELECT lead_id, COUNT(*) AS total FROM notes GROUP BY lead_id) AS n ON n.lead_id = leads.id
         WHERE ${scope.where}
         ORDER BY leads.created_at DESC`,
      )
      .all(...scope.params);

    res.json(rows);
  });

  app.get('/api/leads/:id', requireUser, (req, res) => {
    const lead = findVisibleLead(req.user, req.params.id);
    if (!lead) return res.status(404).json({ error: 'Lead not found' });

    const notes = db
      .prepare(
        `SELECT notes.id, notes.content AS text, notes.created_at, users.name AS author
         FROM notes JOIN users ON users.id = notes.author_id
         WHERE notes.lead_id = ? ORDER BY notes.created_at`,
      )
      .all(lead.id);

    res.json({ ...lead, notes });
  });

  app.post('/api/leads/:id/notes', requireUser, (req, res) => {
    const text = req.body?.text?.trim();
    if (!text) return res.status(400).json({ error: 'Note text is required' });
    const lead = findVisibleLead(req.user, req.params.id);
    if (!lead) return res.status(404).json({ error: 'Lead not found' });

    const result = db
      .prepare('INSERT INTO notes (lead_id, author_id, body, content) VALUES (?, ?, ?, ?)')
      .run(lead.id, req.user.id, text, text);
    res.status(201).json({ id: Number(result.lastInsertRowid) });
  });

  // Called by the scheduler every morning at 9:00 AM IST.
  app.post('/api/internal/digest', async (req, res) => {
    res.json(await runDigest(db, mailer, clock()));
  });

  return app;
}
``` 

## Test

What regression test was added?

```server/app.duplicate.test.js:``` repeated submissions, separate submissions and email failure.

The log line Thank-you email failed for lead 1 mail down is expected, because the failure test triggers it on purpose.
## Verification

Did the test pass?

Run on an isolated copy with Node 22, using a stand-in for Express and a test schema.
Before the fix: 1 passed, 2 failed. After the fix: 3 passed, 0 failed.
Not yet run with real Express or the project's test suite.

Not verified: real email delivery. I used a fake mailer, a stand-in for Express, a test database and a copy of the relevant routes. To check delivery, submit the form once in your running app and look for the email or your mailer's record of it.
