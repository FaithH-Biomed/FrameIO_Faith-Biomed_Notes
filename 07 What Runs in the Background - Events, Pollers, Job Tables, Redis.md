![[7.svg]]

## The big picture

Same Risin outlet, right after the receptionist saves something. Two things happen, at two different times.

**During the save request (steps 1 to 3). The receptionist's screen waits for these.**
- **Save = writing in the appointment book** (`data_records`).
- **Push = a PA announcement** to screens that are open and listening. If nobody's listening, it's gone.
- **Log = one line in the outlet's logbook** (`platform_events`): "booking b7 updated by the receptionist, 3:02pm". It records what happened. It isn't a to-do list, and lines are never torn out.

**Later, on timers (steps 4 to 6). Nobody is waiting.**
- **Event-triggers = back-office staff reading the logbook.** Every 10 s, each plugin reads the new lines since its own bookmark. A line that matches one of its rules becomes a ticket in its tray.
- **Job tables = the trays.** One per plugin: `plugin_data_orchestrator_executions`, `plugin_business_process_instances`, `approval_requests`.
- **Runners = workers emptying the trays.** Every 5 s a worker takes one ticket, locks it so nobody else grabs it, does it, and writes the result on the ticket.
- **Schedules (60 s) = the wall calendar.** "Every Monday 9am, send the report" puts a ticket in the tray without any logbook line.

**Redis = the receptionist's sticky notes.** Quick answers, so nobody walks to the filing cabinet (Postgres) every time. Nothing waits in it.

## Where I got stuck

**My Agile Eg.**
- **`platform_events` = the board's History tab.** Every change, who made it, when. It's read, not worked from, and nothing is ever removed.
- **Job tables = the backlogs,** one per team (plugin).
- **Event-triggers (10 s) = each team's triager.** Reads the new History entries and opens a ticket in the team's backlog when one matches a rule. Triagers only open tickets.
- **Runners (5 s) = the devs.** Each takes one ticket and assigns it to themselves so nobody else picks it up, does it, and writes the result on the ticket (`execution_log`, `node_results`). Their own changes are plain SQL, so they add no History entries.
- **Schedules (60 s) = recurring tickets,** like a Jira rule "create a ticket every Monday".
- **Approvals' escalation runner (60 s) = the review.** An overdue approval gets a reminder, goes up to the manager, or is auto-rejected.

One History entry can open tickets in three backlogs at once, because each team's triager reads every entry with its own bookmark. Like one Jira change firing three teams' automation rules.

**Does every action go into `platform_events`? Does opening a page get queued?**
No. What decides it is which code path a write takes, not how long it takes.
- **Reads log nothing.** Opening a page, listing bookings, viewing details: a GET, answered straight away. Nothing is logged or queued.
- **Normal saves log one line.** `POST`, `PATCH`, `DELETE /data/...` go through `crud-service.ts`, which calls `emitEvent()` after the save.
- **Some saves log nothing:** `/data/batch/atomic`, increment, compare-and-swap and `:id/atomic` (`with-lock` does log), plus a runner's own saves.
- **Some plugins log their own:** Forms, DMS, Custom Bases.
- **File uploads** (`/files`) log no event. They write an audit row and queue an OCR job in a separate queue (`ocr_jobs`, checked every 3 s).

Risin Eg., one morning at Subang:
- Receptionist opens the Bookings page: nothing logged.
- Moves Aisha's booking to 4pm: 1 line, `record.updated`.
- Takes Aisha's payment: 0 lines (see the payment point below).

**Logbook vs audit log**
One normal save writes both. `platform_events` is for plugins to react to. `audit_logs` is for people checking who changed what, with the old and new values. The batch route skips both.

**What does "push to open pages" mean?**
"Pages" = browser tabs showing a FrameIO page right now *and* calling `useRealtime()`. That hook opens a Socket.IO line to the API and joins rooms (`tenant:`, `entity:`, `record:`). After an update or delete, the API announces it in those rooms and the tab reloads its data.
- Only update and delete are announced. Create isn't, even though `useRealtimeData` listens for `record:created`.
- Nothing is queued. A tab that wasn't open just loads fresh data next time.

Risin Eg.: two receptionists at Subang both have Bookings open. One moves Aisha's booking. The other's screen doesn't change, because no Risin page calls `useRealtime()`. She has to refresh.

**Why doesn't payment follow the same flow? Norm or bug?**
Taking payment is four changes that must all happen or none: session paid, booking completed, ledger entries, contribution facts. Like a bank transfer: the money leaves one account and lands in the other, or neither.
- `finalizeCheckout()` sends all four in one `/data/batch/atomic` call: one transaction, all or nothing. The session change has a condition (status must still be `draft`), so if two receptionists press Pay at once, only one goes through. For money, that's the norm.
- The batch route writes rows directly: no `emitEvent()`, no push, no audit log, no Policy Studio. That's how FrameIO built the route, not something Risin chose.
- The usual pattern elsewhere does both: it writes the event row inside the same transaction (the "outbox" pattern). So the transaction is normal; logging nothing looks like a gap. The docs don't say if it's on purpose, so it's in [[Questions to Ask]].
- Effect: plugins never see a payment, and the booking completed at checkout sends no `record.updated`.

**Contribution facts: Risin's own logbook for money**
Each payment writes one fact per staff member per item into `commissions-setup.contribution_fact`, e.g. "Ben, November 2026, Aisha's service, RM 120" (`eventType 'sale'`, `sourceEventType 'checkout'`). They go in the same batch as the payment.
- A void deletes nothing. It adds a negative copy (`void_reversal`). Like a bank statement: the refund is a new line, the purchase stays.
- Commissions → Recalculate period adds the facts up into `period_result` rows. It runs in the browser when someone clicks. No timer, no plugin.

So Risin keeps its own trail for money, separate from `platform_events`, with the same rule: add lines, never erase.

**What does Redis actually do?**
Sticky notes on the receptionist's monitor: copies of slow answers, each with an expiry. Lose them and she just walks to the filing cabinet.
- My door list (permissions): 15 min. That's the 15-minute wait from [[04 Who Can Do What - Login, Tokens, Roles, Permissions|section 4]].
- Entity designs: 1 hour.
- Which modules and plugins a tenant has: 15 min.
- Published policies: 60 s.
- The first page of a list (no filters, no search, no policy): 60 s. Saving a record bins that entity's lists (step 1), so the next list is fresh.
- The door clicker: rate limits. 1,000 calls per 15 min per IP, 20 login attempts per 15 min.
- AI tool confirmations and MCP tool health (AI section, later).

Not: a queue, a way for two API copies to share pushes (no Redis adapter), or logins (those are the JWTs).

Risin Eg.: the receptionist opens Bookings. Her door list and the booking design come off sticky notes. She moves Aisha's booking: the bookings list note is binned, so the next person sees 4pm.

**Where do I see it in pgAdmin?**
The logbook, newest first:
`SELECT type, entity_key, record_id, user_id, created_at FROM platform_events WHERE tenant_id = '<tenant id>' ORDER BY created_at DESC LIMIT 20;`
Move a booking and run it again: a new `record.updated` row. Take a payment: nothing new.
The trays: `plugin_data_orchestrator_executions`, `plugin_business_process_instances`, `approval_requests`.
