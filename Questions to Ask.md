Open questions from studying FrameIO. Tick one off once it's answered, and write the answer under it.

## [[01 How It’s Built - Code Structure|Section 1]]: how it's built
- [ ] **How does Risin take FrameIO's updates?** `frameio project upgrade` won't run in risin-v2: there's no `frameio.json`, because it's a copy of the Frameio repo. It's already drifting: Risin's `realtime-hooks.ts` and `polling-hooks.ts` are older than FrameIO's, `core-workspace-modules.ts` doesn't exist in Risin, and Risin's `PlatformProvider.tsx` doesn't have FrameIO's fix that logs you out when a refresh fails. Ask Daniell or Hamidi.
- [ ] **Will modules be able to declare default policies through the SDK?** They can already declare orchestration templates (`registerOrchestrationTemplates`), but the SDK has nothing for policies. Or is `apps/api` meant to be the place for project-specific policies? Risin's `tenant-policies.ts` names module entities directly, e.g. `bookings.locked_slot`.
- [ ] **Why did Risin put its default roles and policies in `apps/api`?** Its 6 roles and their permission lists are written by hand in `tenant-provisioning.ts`, naming module keys like `bookings.booking.read`, and its 3 policies are in `tenant-policies.ts`. My guess on the board: `createModule` can't add backend code or policies, and the SDK hasn't caught up with Policy Studio. Ask Daniell, or Hamidi.

## [[04 Who Can Do What - Login, Tokens, Roles, Permissions|Section 4]]: who can do what
- [ ] **Is it on purpose that editing a role doesn't clear the 15-minute permission cache?** Editing a person clears theirs; editing a role only clears the roles list, so everyone with that role waits up to 15 minutes. Risin's SQL grant scripts (`modules/*/scripts`, run by hand) change roles directly, so they wait too.
- [ ] **Do plugin routes check that the plugin is switched on for the tenant?** The route loader only checks login and tenant. Is the per-tenant switch checked somewhere else?

## [[05 How Data Is Shaped - Entities, Udf, Search, Saved Views, Workflows|Section 5]]: entities
- [ ] **How do new workflows get into `metadata_workflows`?** `defineWorkflow` was removed; only `task.status` is seeded.
- [ ] **Should the API check required fields and types?** Right now it only checks that the field names exist.

## [[06 How Policies Apply - Write, Publish, Decide, Enforce|Section 6]]: policies
- [ ] **What happens to Risin's default policies if OPA is down when a tenant is created?** Publishing fails, and `ensureDefaultTenantPolicies()` only logs it, so the 3 policies stay as drafts, which aren't enforced. Until someone publishes them, RBAC alone lets Staff and Receptionists edit anyone's attendance. Running it again would publish them, but only tenant setup and `db/seed.ts` call it. Ask Hamidi.
- [ ] **Should the atomic routes and aggregates check policies?** Atomic routes skip them, and aggregates can read hidden fields. Risin's checkout runs through `/data/batch/atomic`, which only checks RBAC (`<entity>.update`), so no policy applies to payments.
- [ ] **Are dashboard, workflow and API endpoint policies meant to do anything?** They publish fine, but nothing checks them yet.

## [[07 What Runs in the Background - Events, Pollers, Job Tables, Redis|Section 7]]: background work
- [ ] **Is `/data/batch/atomic` meant to skip events, push and the audit log?** Risin's checkout uses it, so plugins never see a payment. `with-lock` logs an event; batch, increment, compare-and-swap and `:id/atomic` don't.
- [ ] **Should Socket.IO check the tenant?** It joins whatever `tenantId` the browser sends, without checking the login.
- [ ] **Is the Forms `timestamp` bug known?** `form-events.ts` inserts a `timestamp` column that `platform_events` doesn't have, and anonymous submissions send `user_id` "anonymous", which isn't a UUID. So form events likely fail.

## [[08 How It Upgrades - Core Migrations, Plugin Migrations, Project Upgrade|Section 8]]: upgrades
- [ ] **Is syncing the GitHub fork how Risin should take FrameIO's updates?** Follow-up to the section 1 question: risin-v2 is a GitHub fork of Frameio (137 commits ahead, 12 behind on 20 Nov), and GitHub can't merge it automatically. Who fixes the conflicts, and how often?
- [ ] **How should a CLI project get new core migrations?** `frameio project upgrade` keeps every existing file in `modules/`, `apps/api/src/` and `apps/web/src/`. Core migrations live in `apps/api/src/db/migrations`, so new ones never arrive.
- [ ] **Should projects number their own core migrations separately (e.g. 900+)?** Risin's `088 add_users_last_login_at` sits in Frameio's list, so a future Frameio 088 would be skipped as already applied.
- [ ] **Should plugin rollback and remove-with-cleanup be platform-operator only?** They only need a tenant's admin role, but they drop the plugin's tables for every tenant.
- [ ] **Which Risin databases have run the `migrate-from-plugin.sql` scripts?** Nothing records it, and the old plugin tables (e.g. `plugin_staff_attendance_records`) stay. Ask Hamidi.
- [ ] **Are module data migrations planned or a leftover?** `ModuleMigrations` and `MigrationService` exist, but nothing registers or runs them, and no migration creates `module_migrations`.

## [[09 How the AI Answers - Conversations, AI Functions, Pgvector Knowledge|Section 9]]: the AI
- [ ] **Should the AI data tools go through the crud/query services?** `query_data`, `create_record`, `update_record` and `delete_record` write their own SQL, so Policy Studio record rules and knowledge re-indexing are skipped. In Risin, once AI is on, a receptionist asking Ask AI sees every staff member's attendance.
- [ ] **Should embeddings get their own provider setting?** They reuse the default chat model's key and base URL at `/embeddings`, so a tenant whose default chat model is Anthropic (or Azure, whose address pattern differs) gets no knowledge, without an error.
- [ ] **Should a plugin's AI functions be hidden when the plugin is off for the tenant?** The tool list ignores the per-tenant plugin switch (same gap as the plugin routes question in section 4).
- [ ] **What is `useAI()` meant to do?** It sends `functions` and `dataAccess`, and the API ignores both. Each call also starts a new chat in the user's history.
- [ ] **Should admins be able to set `mutationsDefaultAllow`?** `ai-tools.ts` reads it from the tenant settings, but `PUT /ai/config` doesn't accept it, so only the `AI_MUTATIONS_DEFAULT_ALLOW` env var or per-entity `aiAllowedActions` can open AI writes.
- [ ] **Is Ask AI meant for Risin staff?** If yes, should the salon entities set `aiAllowedActions` (for example read-only), and should Risin's policies cover the AI tools too? Ask Daniell or Hamidi.
- [ ] **Should the AI know who is asking?** The system prompt has no name, role or department, so "how many leave days do I have?" can't tell a contract staff member from a permanent one. Only the user's own AI memory can fill that in, and only if they turned it on and said it.
- [ ] **Should wiki and DMS search use keywords too?** Records get vector + keyword search (merged with RRF); wiki and DMS pages get vector search only, so exact codes and names can be missed.
- [ ] **Should the prompt say "say you don't know" when nothing is found?** The "do not invent facts beyond these snippets" line is only added when snippets are found. With none, nothing stops the model answering from general knowledge, e.g. a typical number of leave days instead of the company's own.

## Running it for real
- [ ] **How are deploys triggered: automatically on merge, or manually through Coolify?** Nothing in the repos deploys. The Build workflow only builds and tests on pushes and PRs to `main` and `develop` (Risin's also runs SonarQube). The Release workflow runs on `v*` tags and only publishes the CLI. So if it's automatic, it's set up in Coolify itself.

## Answered by the code
- [x] **Is `create_monthly_partition()` a leftover?** Yes. An early migration file (`02-performance-and-partitioning.ts`) made `data_records` a partitioned table and added the function. Migration 079 (`departition_data_records`) turned it back into a plain table, but no migration drops the function, so it's still in the database, unused.