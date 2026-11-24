![[6.svg]]

## The big picture

Think of a Risin outlet as an office building.

- **RBAC = your keycard.** It decides which rooms you can enter at all, e.g. Staff can open the attendance room.
- **A policy = a house rule on top.** "Inside the attendance room, open only your own drawer." It can only take access away, never give extra.
- **Postgres = the filing cabinet** with the signed rulebook: drafts and every published version.
- **OPA = the guard at the door** with a photocopy of the current rulebook. If he restarts, he forgets it, and the API checks the cabinet copy itself until someone publishes again.

## Where I got stuck

**What does OPA "look like"?**
Nothing to browse, no tables. It holds one generated rulebook file per tenant and answers "allowed or not?". The real copy is in Postgres (`policy_definitions`, `policy_versions`), which is what pgAdmin shows.

**Which file does what? (Risin Eg.)**
New tenant = opening a new outlet.
- `tenant-provisioning.ts` = the opening checklist: tenant, roles, admin user... Last item: "pin up the house rules".
- `tenant-policies.ts` = the 3 house rules themselves.
- `policy-store.ts` = the clerk who files them and publishes.
- `opa-engine.ts` = the courier. Delivers the rulebook to OPA, and later asks OPA "can this person do this?"

After the outlet opens, only `opa-engine.ts` keeps working. The two Risin files never run again for that tenant.

**What's FrameIO's and what's Risin's?**
The whole policy engine is FrameIO's, identical in Risin. Risin only adds the 3 house rules and the 2 places that pin them up (`tenant-provisioning.ts`, `db/seed.ts`).
In Generic, a new tenant has no house rules at all. An admin writes them in Policy Studio.


![[6-note.svg]]
**"None for this action → allowed"**
The guard's first glance: does the rulebook mention this action at all?
- Rulebook only says "no deleting invoices". You *view* a booking: "view" isn't mentioned, so straight through.
- You *delete* a booking: "delete" is mentioned (for invoices), so he checks properly. It's not about bookings, so still allowed, just slower.

Risin's attendance rule mentions view, list, create, update and delete, so the guard checks nearly everyone.

**Draft vs published**
Like a notice board. You edit the draft on your laptop, but the guard only reads the printed notice. Editing an active policy changes nothing until you publish (reprint). Archive = take the notice down.
