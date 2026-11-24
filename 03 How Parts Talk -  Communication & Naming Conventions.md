![[3.svg]]

## The big picture

Think of FrameIO as a shopping mall.

- **The shell (apps/web + apps/api) = the mall and its management.** Corridors, the directory board, security, the loading bay.
- **Modules = the shops a project brings in.** Risin brings 13: bookings, customers, catalog, staff...
- **Plugins = the mall chain's standard kiosks.** FrameIO's catalog has 14 (approvals, dms, forms, wiki...). A new project picks which ones it wants. Risin took all 14.
- **The SDK = the tenant handbook and the service counter.** Shops never walk into the management office. They fill in the handbook's forms and use the counter.
- **Names = unit numbers.** Nothing is wired to anything. Every part finds the others by name, so a name has to be spelled the same everywhere it appears.

## Where I got stuck

**register... vs use... (and what "hooks" means)**
- `register...` = filling in my entry for the mall directory on opening day: "I'm bookings, I have a Bookings page, a `bookings.booking` entity and these permissions." It's a description, not data. Runs once, at startup.
- `use...` = daily trading through the counter: reading **and** writing real records (`usePlatformMutation` writes), asking who the user is and which tenant. Runs every time a page renders.
- "Hooks" means only the `use...` functions. That's a React term: they only work inside a component. `register...` are plain builder methods. Even the SDK folders split them: `src/registration/` vs `src/react/`.

**Why go through the SDK if we own the platform anyway?**
Same reason Android apps are built against the Android SDK, not Android's internals. Google rewrites the internals every year and apps keep working, because the SDK's promises stay the same. FrameIO's SDK is that promise: the shell can change without breaking modules or plugins.
External apps (another company's system) skip the SDK. They call `/api/v1/...` directly with an integration token, like a courier using the loading bay without being a shop.

**"One name, every layer"**
`bookings.booking` is the unit number. It shows up on:
- the directory: `registerEntities`
- the keycard list: `bookings.booking.read`, `.create`, `.update`, `.delete`
- the shop sign: `/entities/bookings.booking`
- the delivery address: `/api/v1/data/bookings.booking`
- the sales ledger: `data_records.entity_key`
- the house rules: [[06 How Policies Apply - Write, Publish, Decide, Enforce|Policy Studio]] resource key

Nothing checks that these spellings match, except the database: `entity_key` must exist in `metadata_entities`. Rename it in one place only and deliveries go nowhere (404) or keycards stop working (permission denied). So when I get either error, I should first check the name is spelled the same in every layer.

**The name formats**
- module id: kebab-case, e.g. `staff-commissions`
- entity key: `moduleId.entity`, with the entity half in snake_case, e.g. `bookings.locked_slot`, `system.staff_profile`
- module permissions: `entityKey.action`, e.g. `bookings.booking.read`
- plugin permissions: `pluginId.action`, e.g. `approvals.submit`
- page component: a PascalCase string, e.g. `"BookingsPage"`
- plugin component lookup: `pluginId.ComponentName`, e.g. `approvals.ApprovalInbox`
- nav item and command keys: kebab-case, e.g. `open-bookings`, `view-approvals`
- translations: `area.thing` or `plugin.id.thing`, e.g. `bookings.created`, `plugin.approvals.displayName`
- URLs: `/modules/<moduleId>`, `/plugins/<pluginId>`, `/entities/<entityKey>`

**File names: kebab or Pascal?**
- React components: `PascalCase.tsx`, e.g. `ApprovalInbox.tsx`. For plugins, the file name *is* the lookup name.
- Hooks: `useX.ts`, e.g. `useApprovalRequestDetail.ts`.
- Everything else in FrameIO's core: `kebab-case`, e.g. `tenant-policies.ts`, `route-loader.ts`, `generate-plugin-imports.js`, `grant-role-permissions.sql`.
- Script-written files: `*.generated.ts` and the dot-files (`.registry.ts`, `.frontend-registry.ts`). Never edit by hand.
- Catch: Risin's module helpers use camelCase instead (`bookingsApi.ts`, `lockedSlot.ts`), so the rule isn't followed everywhere.

**Generated lookup files**
The printed directory board. A script walks the mall and prints "name → which file to load", e.g. `'approvals.ApprovalInbox' → () => import('.../ApprovalInbox')`. The shell isn't allowed to import plugins itself, and Vite needs every path written out, so the script writes them for it.
- `module-imports.generated.ts`: `npm run generate:imports`
- `modules/.frontend-registry.ts`: `npm run generate:page-registry`
- `plugin-imports.generated.ts`: `npm run generate:plugin-imports`

The board is **reprinted, not live**. It only updates when someone runs the script (after adding a module, page or plugin), during the web Docker build (not the page registry), at dev container setup, and from the CLI's `createproject` / `project upgrade` (plugin imports only). Not on save, not on `npm run dev`. CI only reprints plugin imports. Open a new shop without reprinting and nobody can find it, even though the shop exists.

**Where the names end up in the database**
- Module on/off is stored twice: `tenants.enabled_modules` (a quick list) and `tenant_modules` (a row with config and on/off dates). Both get written together.
- Plugin on/off: the `plugins` table, one row per tenant per plugin.
- Plugin tables: `plugin_<id>_<name>`, with hyphens turned into underscores, e.g. `plugin_business_process_flows`. Every table shares one `public` schema, so the prefix is what keeps them apart.
- Exception: approvals uses `approval_*`. Its tables also don't get removed along with a tenant. Their rows would block the tenant from being deleted instead.
- Plugins also pass things through the back door: Integration → OAuth is a real foreign key, but DMS, Forms, Wiki, Custom Bases and business-process link to each other by id only. Nothing stops those links pointing at deleted rows.

**What's FrameIO's and what's Risin's?**
- FrameIO's: the SDK, the shell, the registries, the generated files and the 14 plugins. Risin has all of these (its SDK is an older copy, with nothing Risin-only added).
- Risin's: the 13 modules. Its pages don't use `usePlatformData` anywhere. They use `useApiClient` with hand-written `/data/<entityKey>` URLs.
- Risin's modules read each other's data by entity key, e.g. bookings reads `customers.customer`, `catalog.item` and `system.staff_profile`. `branches.branch` is the most shared.
- Around the SDK: `tenant-policies.ts` and `tenant-provisioning.ts` (core API) name Risin's entities and roles directly, and the SQL scripts in `modules/*/scripts` write to the database by hand. Like mall management's rulebook naming specific shops: rename a shop and the rulebook quietly points at nothing.
