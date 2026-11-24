![[1.svg]]

## The big picture

Think of FrameIO as an Android phone that comes with the OS and apps already on it.

- **FrameIO core = Android itself.** The home screen and settings (`apps/web`), the engine underneath (`apps/api`), and the storage (Postgres, Redis, files).
- **The SDK = the official app rules.** Apps use what it publishes, never Android's insides ([[03 How Parts Talk -  Communication & Naming Conventions|section 3]] says why).
- **Plugins = the maker's own apps.** FrameIO's catalog has 14 (approvals, dms, wiki...). Each is a full app with its own server code and its own storage. Risin brought all 14.
- **Modules = my own lightweight apps.** Risin has 13 (bookings, branches, catalog...). They bring screens only and save into the phone's shared storage, like calendar apps that all write into the phone's built-in calendar.
- **Tenants = user profiles on one shared phone.** Each profile has its own data and picks which apps are switched on.
- **External app = a smartwatch.** Its own device and code, paired by a token, allowed only what it was granted.

## Where I got stuck

**Platform, not a library: who calls whom?**
A library waits for me to call it. A platform calls me. My Android app never opens itself: I list what it has, and Android shows the icon and opens the screen when someone taps it.
Risin Eg.: `modules/bookings/src/index.ts` only lists a page (`"BookingsPage"`) and a nav item ("Booking"). The shell draws the nav item and opens the page. Bookings never calls the shell.

**Module, plugin or external app: what does each own?**
- **Module:** own screens only. Borrows the API (`/api/v1/data/<entityKey>`), the checks and the storage (rows in `data_records`). `createModule` has no way to add backend routes, tables or policies.
- **Plugin:** own screens, own routes, own tables. Borrows only the middleware. E.g. approvals: `POST /api/v1/approvals/requests`, tables `approval_*`.
- **External app:** own repo and server. Calls `/api/v1` or GraphQL with an integration token (set up in the Integration plugin), limited to the permissions it was given.

Risin Eg.: branches started as a plugin with its own tables (`plugin_branches_branches`, `plugin_branches_hours`). Risin later turned it into a module: `modules/branches/scripts/migrate-from-plugin.sql` copies those rows into `data_records` as `branches.branch`. Catalog, staff, staff-attendance, business-settings and commissions-setup made the same move.
Rule of thumb: no-code first → module (one department) → plugin (many departments) → external app.

**Is FrameIO a package Risin installs?**
No. risin-v2 holds a full copy of the Frameio repo: `apps/web`, `apps/api`, `platform/sdk`, all 14 plugins, even the CLI and `AGENTS.md`. Its `package.json` is still named `frameio-platform`.
Like buying a phone with Android already on it: the whole OS sits on my device, and my copy only changes when someone updates it.

**Installed vs switched on**
- Installed: listed in `modules/.registry.ts`. The app is on the phone.
- Switched on: in the tenant's list (`tenants.enabled_modules` + `tenant_modules`). The app is enabled for one profile. New tenants get this from tenant setup; existing ones need a hand-run script, e.g. `modules/staff-commissions/scripts/enable-module.sql`.
- Only switched-on modules show in the nav. Plugins work the same way, with the `plugins` table as the switch. Catch: for a plugin, the switch only hides its menus. Its API still answers, and its AI tools stay in Ask AI. In [[Questions to Ask]].

**Which plugins pull in others?**
Like apps that won't run without Google Play Services: a plugin only works if everything it `dependsOn` is switched on too.
- Wiki → DMS + Custom Bases. DMS → Approvals, Business Process, Data Orchestrator. Data Orchestrator → Custom Bases. So Wiki needs 5 others.
- Payment Gateway → Forms + Integration. Forms → Custom Bases. Integration → OAuth. So 4 others.
- Need nothing: Approvals, Custom Bases, OAuth, Heatmap, Report Builder, Site-Builder, Infra-Viz.

**What did Risin change inside FrameIO's core?**
Like rooting the phone to edit system files. Nine files, all in `apps/api/src` (the pink box on the board):
- Opening-day setup ([[06 How Policies Apply - Write, Publish, Decide, Enforce|section 6]]): `tenant-policies.ts` (new), `tenant-provisioning.ts`, `db/seed.ts`, and `modules/index.ts` (so the seed waits for the entities before adding policies).
- Web Admin role ([[04 Who Can Do What - Login, Tokens, Roles, Permissions|section 4]]): `user-permissions.ts`, `routes/admin/users.ts`, `users-csv-import.ts`.
- Last login time: `auth-tokens.ts`, plus migration 088 added inside FrameIO's own `05-policy-studio.ts`.

**What happens when FrameIO updates?**
`frameio project upgrade` copies a fresh FrameIO over the project, then puts `modules/`, `apps/api/src` and `apps/web/src` back exactly as they were. Like an OS update that skips the system folders completely:
- Risin's edits survive.
- FrameIO's fixes to any existing file in those two `src` folders never arrive, whether Risin touched the file or not. Only brand-new files arrive.
- Real example: FrameIO added `core-workspace-modules.ts` (Calendar and Tasks always on for every tenant) and edited 4 existing files to use it. An upgrade would bring the new file but not the 4 edits, so nothing would call it. Risin's copy has neither.
- Catch: `project upgrade` only runs where there's a `frameio.json`, and risin-v2 has none. So it's a copy of the Frameio repo, not a `frameio createproject` project, and the upgrade command would refuse to run there.
