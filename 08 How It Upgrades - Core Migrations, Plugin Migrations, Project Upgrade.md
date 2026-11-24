![[8.svg]]

## The big picture

Same Risin outlet, being renovated while it stays open.

- **Code = the blueprint.** Git keeps every version of it.
- **Database = the building,** with furniture inside (the data). It has to change to match the new blueprint without the furniture being thrown out.
- **Core migrations = the renovation log.** Numbered jobs 001 to 087 (Risin adds 088). Every morning before opening (container start), the contractor does each job that isn't ticked off in `migration_history` yet. One contractor at a time (the advisory lock).
- **Plugin migrations = each shop's own fit-out list.** oauth has jobs 1.0.0, 1.0.1 and so on. All outlets share one counter (one `plugin_oauth_providers` table), but each outlet ticks its own list, so the same job runs once per outlet.
- **Upgrading = getting the new blueprint.** CLI projects run `frameio project upgrade`. Risin syncs its GitHub fork.

## Where I got stuck

**What's a migration, and why not just one SQL file?**
A migration is one numbered change to the database, plus a tick once it's done (`migration_history`; eg. in Django, `django_migrations`).
A `schema.sql` is the blueprint of the finished house: great for building from empty, useless for a house with furniture in it. My laptop, Daniell's, staging and Risin's live server are each at a different point, and the log tells each one which jobs it still needs.
Risin Eg.: `migrate-from-plugin.sql` is the "just a SQL file" way. Nobody can tell which Risin databases have run it.

**Can't a tool just compare the schema file with the database?**
It can, for simple additions like Risin's `last_login_at`. It can't guess intent:
- Rename a column → looks like "drop + add", so the data goes.
- Move data (staff attendance → `data_records`) → not a schema change at all.
- New required column → someone has to decide what the old rows get.

Those steps get written by hand, and then each database needs its tick list again.

**Is a migration a code update?**
No, it only changes the database. But the migration file lives in git, next to the code that needs it. Recipe book (git) with a note "buy saffron" (the migration): git tracks the note, but each kitchen (database) still has to do the shopping and tick its own list.
Risin Eg.: `auth-tokens.ts` writes `users.last_login_at`, and 088 adds that column. On deploy, the container runs migrations first and only then starts the API. The other way round, the code would write to a column that doesn't exist yet.

**Risin just forked. Did it still need migrations?**
Yes. A fork copies the blueprint, not the building. A new Risin database starts empty and runs 001 to 088. Syncing brings jobs for existing databases too: after the next sync, oauth's 1.0.3 creates `plugin_oauth_directory_sync` in Risin's database at the next API start.

**What runs when?**
1. Container starts → `npm run migrate` → core jobs. One fails = the API never starts.
2. API starts → every plugin's jobs, for every tenant. One fails = only a warning.
3. New tenant → its enabled plugins' jobs, for that tenant only.

`npm run db:migrate` by hand = step 1 only.

**CLI upgrade or fork?**
- **CLI = a builder who skips every room you've touched, without telling you.** It keeps your copy of every existing file in `modules/`, `apps/api/src/` and `apps/web/src/`, so FrameIO's fixes to those files never arrive. New files do, but the list that loads migrations (`migrations/index.ts`) is one of the kept files, so new core migrations never run.
- **Fork = a builder who stops at those rooms.** Git merges both sides and stops to ask where they overlap. More work, but nothing disappears quietly.

Risin Eg.: Risin edited `tenant-provisioning.ts` to pin up its house rules ([[06 How Policies Apply - Write, Publish, Decide, Enforce|section 6]]). FrameIO also changed that file in the 12 commits Risin hadn't synced on 20 Nov. CLI: Risin keeps its copy and silently loses FrameIO's change. Fork: both changes, plus a conflict to fix if they overlap.
So today the fork is safer. Its cost grows with every FrameIO file Risin edits, so those edits should stay few and small.

**Why can Risin's 088 clash, but plugin versions can't?**
Core migrations are one shared list. Each plugin has its own (oauth 1.0.0, 1.0.1…), like Django apps: `auth` has its 0001, 0002…, my app has its own. Risin's 088 is Risin's number in Frameio's list, so if Frameio ships its own 088, Risin's database sees "088 done" and skips it, without a warning: the runner drops ticked jobs before its checksum check, so that check never runs. Two contractors writing "job 88" in the same log. In [[Questions to Ask]].

**So what's the best plan, with things as they are?**
In renovation terms: keep the builder who stops and asks, touch as few of the architect's rooms as possible, and log every job.
- **Stay on the fork.** Its problems show up as conflicts. The CLI's skips happen silently.
- **Touch FrameIO's files as little as possible.** Put Risin's code in its own files and modules, the way the house rules sit in `tenant-policies.ts`. Fewer touched files = fewer conflicts each sync.
- **Sync often.** 12 commits behind was already too much to merge automatically. Small syncs mean small conflicts.
- **Change the database with new migrations, never by editing old ones.** An edited migration that has already run is ignored, and nothing warns you.
- **If it has to be a hand-run script** (like `migrate-from-plugin.sql`), write down which databases have run it, because nothing else will.
- **Number Risin's own core migrations so they can't clash** (e.g. 900+). Waiting on Daniell.

The real fix is on FrameIO's side: hooks so projects can add things like default policies without editing FrameIO's files, and a migration list per project, like Django apps. Then upgrading stops being risky either way. All open points are in [[Questions to Ask]].

**Where do I see it in pgAdmin?**
The renovation log, newest first (Risin: 088 on top):
`SELECT version, name, applied_at FROM migration_history ORDER BY version DESC LIMIT 5;`
Each outlet's fit-out ticks:
`SELECT plugin_id, version, status FROM plugin_migration_history WHERE tenant_id = '<tenant id>' ORDER BY plugin_id, version;`
