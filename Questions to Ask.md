Open questions from studying FrameIO. Tick one off once it's answered, and write the answer under it.

**Severity** = what goes wrong if the answer is "it's a bug". High: someone can see or change data they shouldn't. Medium: something silently doesn't work, or bad data gets in. Low: a leftover or a delay.
**Impact** = how much of FrameIO it touches. High: every project, or how I'd build mine. Medium: one plugin or feature.

## P1: ask first
High severity and high impact first, then medium severity and high impact.
- [ ] **Should Socket.IO check the tenant?** *Severity: High · Impact: High · [[07 What Runs in the Background - Events, Pollers, Job Tables, Redis|Section 7]]*
  It joins whatever `tenantId` the browser sends, without checking the login.
- [ ] **Should the atomic routes and aggregates check policies?** *Severity: High · Impact: High · [[06 How Policies Apply - Write, Publish, Decide, Enforce|Section 6]]*
  Atomic routes skip them, and aggregates can read hidden fields. `/data/batch/atomic` only checks RBAC (`<entity>.update`), so anything saved through it, like a multi-record checkout, skips every policy.
- [ ] **Should plugin rollback and remove-with-cleanup be platform-operator only?** *Severity: High · Impact: High · [[08 How It Upgrades - Core Migrations, Plugin Migrations, Project Upgrade|Section 8]]*
  They drop the plugin's tables for every tenant. The only check is a role literally named `admin` or `super_admin` (case-sensitive), so the seeded `Admin` and `Platform Admin` roles can't call them, but a tenant admin can create a role called `admin` and then can. Removing a plugin, even without cleanup, also unregisters its routes and switches it off for the whole server.
- [ ] **Should the AI data tools go through the crud/query services?** *Severity: High · Impact: High · [[09 How the AI Answers - Conversations, AI Functions, Pgvector Knowledge|Section 9]]*
  `query_data`, `create_record`, `update_record` and `delete_record` write their own SQL, so Policy Studio record rules (own rows only, hidden fields) and knowledge re-indexing are skipped. So a user whose policies limit them to their own records can still read everyone's through Ask AI. Policy Studio can only deny a whole AI tool.
- [ ] **How should my projects take FrameIO's updates?** *Severity: Medium · Impact: High · [[01 How It’s Built - Code Structure|Section 1]]*
  `frameio project upgrade` only brings new files. It puts back the project's own copy of every existing file in `modules/`, `apps/api/src/` and `apps/web/src/`, so FrameIO's fixes to those files never arrive. E.g. Adam's Handlebars security fix (still on a branch) changes `apps/api/src/services/template-engine.ts`, so an upgrade wouldn't deliver it. A GitHub fork brings everything, but each sync can hit conflicts to fix by hand. Which way should projects go, and who keeps them in sync?
- [ ] **Where should a project's default roles and policies go?** *Severity: Medium · Impact: High · [[01 How It’s Built - Code Structure|Section 1]]*
  The SDK lets modules declare orchestration templates (`registerOrchestrationTemplates`), but nothing for roles or policies. New tenants get Admin, Manager and Staff, worked out automatically from the module permissions. Anything else means editing `apps/api` (e.g. `tenant-provisioning.ts`), which `project upgrade` then never updates. Will the SDK get a way to declare them?
- [ ] **How should a CLI project get new core migrations?** *Severity: Medium · Impact: High · [[08 How It Upgrades - Core Migrations, Plugin Migrations, Project Upgrade|Section 8]]*
  `frameio project upgrade` copies the new template over the project, then puts back every file the project already had in `modules/`, `apps/api/src/` and `apps/web/src/`. New files do arrive, but the migration list (`apps/api/src/db/migrations/index.ts` and the part files it imports) is put back to the project's copy, so new core migrations never run.
- [ ] **Is it on purpose that editing a role doesn't clear the 15-minute permission cache?** *Severity: Medium · Impact: High · [[04 Who Can Do What - Login, Tokens, Roles, Permissions|Section 4]]*
  Editing a person clears theirs; editing a role only clears the roles list, so everyone with that role waits up to 15 minutes.
- [ ] **Is it on purpose that plugin routes ignore the tenant's plugin switch?** *Severity: Medium · Impact: High · [[04 Who Can Do What - Login, Tokens, Roles, Permissions|Section 4]]*
  When a tenant turns a plugin off, its menus disappear, but its API still answers (see Answered by the code). Ask AI's tool list ignores the switch too, so the plugin's AI functions stay available.
- [ ] **Should the API check required fields and types?** *Severity: Medium · Impact: High · [[05 How Data Is Shaped - Entities, Udf, Search, Saved Views, Workflows|Section 5]]*
  Right now it only checks that the field names exist.
- [ ] **Is `/data/batch/atomic` meant to skip events, push and the audit log?** *Severity: Medium · Impact: High · [[07 What Runs in the Background - Events, Pollers, Job Tables, Redis|Section 7]]*
  Anything saved through it, like a multi-record checkout, never reaches plugins and leaves no audit row. `with-lock` logs an event; batch, increment, compare-and-swap and `:id/atomic` don't.
- [ ] **Should the prompt say "say you don't know" when nothing is found?** *Severity: Medium · Impact: High · [[09 How the AI Answers - Conversations, AI Functions, Pgvector Knowledge|Section 9]]*
  The "do not invent facts beyond these snippets" line is only added when snippets are found. With none, nothing stops the model answering from general knowledge, e.g. a typical number of leave days instead of the company's own.

## P2: ask when convenient
- [ ] **Are dashboard, workflow and API endpoint policies meant to do anything?** *Severity: Medium · Impact: Medium · [[06 How Policies Apply - Write, Publish, Decide, Enforce|Section 6]]*
  They publish fine, but nothing checks them yet.
- [ ] **Is the Forms `timestamp` bug known?** *Severity: Medium · Impact: Medium · [[07 What Runs in the Background - Events, Pollers, Job Tables, Redis|Section 7]]*
  `form-events.ts` inserts a `timestamp` column that `platform_events` doesn't have, and anonymous submissions send `user_id` "anonymous", which isn't a UUID. So form events likely fail.
- [ ] **How should a project number its own core migrations?** *Severity: Medium · Impact: Medium · [[08 How It Upgrades - Core Migrations, Plugin Migrations, Project Upgrade|Section 8]]*
  Core migrations are one list, and FrameIO's ends at 087. A project that adds its own as 088 would make FrameIO's future 088 be skipped without a warning: the runner drops applied versions before its checksum check, so that check never runs. Should projects use a separate range (e.g. 900+)?
- [ ] **Should embeddings get their own provider setting?** *Severity: Medium · Impact: Medium · [[09 How the AI Answers - Conversations, AI Functions, Pgvector Knowledge|Section 9]]*
  They reuse the default chat model's key and base URL at `/embeddings`, so a tenant whose default chat model is Anthropic (or Azure, whose address pattern differs) gets no knowledge, without an error.
- [ ] **What is `useAI()` meant to do?** *Severity: Medium · Impact: Medium · [[09 How the AI Answers - Conversations, AI Functions, Pgvector Knowledge|Section 9]]*
  It sends `functions` and `dataAccess`, and the API ignores both. Each call also starts a new chat in the user's history.
- [ ] **Should the AI know who is asking?** *Severity: Medium · Impact: Medium · [[09 How the AI Answers - Conversations, AI Functions, Pgvector Knowledge|Section 9]]*
  The system prompt has no name, role or department, so "how many leave days do I have?" can't tell a contract staff member from a permanent one. Only the user's own AI memory can fill that in, and only if they turned it on and said it.
- [ ] **How are deploys triggered: automatically on merge, or manually through Coolify?** *Severity: Low · Impact: High · Running it for real*
  Nothing in the repos deploys, on any branch. The Build workflow only builds and tests on pushes and PRs to `main` and `develop` (there's no `develop` branch). Since 28 Oct, Frameio's Build and Release run on a self-hosted runner labelled `coolify`. The Release workflow runs on `v*` tags and only publishes the CLI. So if it's automatic, it's set up in Coolify itself.