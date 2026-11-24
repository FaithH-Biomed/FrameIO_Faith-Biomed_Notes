![[4.svg]]

## The big picture

Same Risin outlet as section 6, seen from the staff entrance.

- **Login = the front desk.** I say which outlet first, then prove who I am: password, PIN or OAuth.
- **Access JWT = my visitor badge.** Stamped by the front desk with my name, outlet and job titles. I show it at every door. Lasts 7 days.
- **Refresh token = the claim ticket.** When the badge expires, I swap the ticket at the desk for a new badge and a new ticket. Lasts 30 days, works once.
- **`X-Tenant-Id` = which building I'm walking into.** My badge has to be for that building.
- **Permissions and roles = my keycard.** A permission is one door's name, e.g. `bookings.booking.delete`. A role is a job title with a list of doors. My keycard opens my own extra doors plus every door on my job titles' lists.

[[06 How Policies Apply - Write, Publish, Decide, Enforce|Section 6]] picks up inside the room: the keycard gets me into the attendance room, the house rules decide which drawer.

## Where I got stuck

**Does all of this happen in middleware?**
No. Middleware is the guard at the building entrance. It only checks the building and the badge (steps 2 and 3). For data calls, the door locks (step 4 keycard, step 5 house rules) sit inside the service, in `crud-service.ts` and `query-service.ts`.
- Risin Eg.: saving a booking. The route `POST /data/bookings.booking` only runs `requireTenant` and `authenticateUserOrIntegration`. Then `createRecord` calls `checkEntityPermission(..., "create")`.
- Why: REST and GraphQL both end up in the same service, so one lock covers both entrances. A lock in REST's middleware would let GraphQL walk straight past.
- Exception: admin routes do use `requirePermission(...)` as middleware, e.g. `admin.policies`.

**400 vs 401 vs 403**
- **400 = "Which building?"** No `X-Tenant-Id` header.
- **401 = "Who are you?"** Badge missing, fake or expired, or my account was deactivated.
- **403 = "I know who you are, and no."** Badge is for another outlet (only a `*` admin can cross), my keycard lacks the door, or a house rule says no.

Risin Eg.: Ben (Staff) deletes a booking: 403, his keycard has no `bookings.booking.delete`. Ben's badge expires: 401, the browser swaps his claim ticket once and retries.

**Hashing vs encryption: what's actually secret?**
- **Password: hashed (bcrypt).** One way, like blending fruit into a smoothie. You can check a new smoothie matches, but you can't get the fruit back. Not even FrameIO can read my password.
- **Access JWT: signed, not encrypted.** Like a laminated badge with a stamp. Anyone can read it (paste it into jwt.io), but nobody can change it without breaking the stamp (`JWT_SECRET`). So nothing secret ever goes in it.
- **Refresh token: a random string.** The database keeps only its SHA-256 hash (`auth_refresh_sessions`), like a cloakroom keeping a fingerprint of my ticket, not the ticket. A leaked row can't be used as a ticket.

**Why two tokens?**
The badge gets shown at every door, so it's the one most likely to leak. The claim ticket only ever goes to the front desk (`/auth/access-from-refresh`). Each swap retires the old ticket and gives a new one, and it can also switch me to another outlet. The browser keeps both in `localStorage`.
Firing someone takes effect at their next door, not 7 days later. `authenticate` checks `users.is_active` on every call, so a deactivated user gets a 401 straight away.

**Why didn't my role change work yet? (15-min cache)**
My door list = my own extra permissions + every door on my roles' lists. It's worked out once and cached for 15 minutes per person. The badge carries my job titles, not the door list, so a role change never needs a fresh sign-in.
- **Edit a person** (give Ben the Receptionist role): his cache is cleared, so it works on his next call.
- **Edit a role** (add a door to Staff): nobody's cache is cleared, so everyone with that role waits up to 15 minutes.

Like HR rewriting the Staff job description: keycards only pick it up at their next 15-minute sync. Changing one person's job title reprogrammes that card on the spot.

**`*` vs `admin.*`**
Only `*` is a master key. Everything else is matched letter for letter. `admin.*` is just a door literally named "admin.*". The admin routes list it as one of their accepted keys, e.g. `requirePermission("admin.policies", "admin.*", "*")` (any one of the three passes), so it works there and nowhere else. `bookings.*` opens nothing.
Hiding a button isn't locking a door: `hasPermission()` in the UI only takes the sign off the door. The API still checks every call.
