![[2.svg]]

## The big picture

Think of a FrameIO project as a counter-service restaurant. `docker-compose.yml` is the floor plan.

- **web (3000) = the front door.** It hands me the menu once (the React app). After that I order at the kitchen counter myself.
- **api (3001) = the kitchen.** The only room that touches the storeroom, the whiteboard and the guard.
- **postgres = the storeroom.** Everything that matters is kept here.
- **redis = the whiteboard by the kitchen hatch.** Quick notes (cache), tally marks (rate limits). Fine to wipe.
- **opa = the guard from [[06 How Policies Apply - Write, Publish, Decide, Enforce|section 6]].** He only holds a photocopy of the rulebook in his head.
- **The compose network = the staff corridor.** Rooms find each other by name (`postgres`, `redis`, `opa`). Only two doors face the street: web and api.

Every project made with `frameio createproject` gets the same 5 rooms. Only what's cooked inside web and api differs.

## Where I got stuck

**What survives a restart?**
Storerooms (volumes) survive; the rooms themselves can be rebuilt.
- `postgres_data`: the database
- `redis_data`: the whiteboard (it's saved to disk too)
- `api_uploads`: uploaded files (`/data/uploads`)
- OPA has **no** volume. Restart it and the rulebook photocopy is gone until someone publishes again ([[06 How Policies Apply - Write, Publish, Decide, Enforce|section 6]]).

`docker compose down` keeps the volumes. `docker compose down -v` deletes them too: that's demolishing the storeroom.

**Opening routine (start order)**
postgres and redis healthy → api starts → api healthy → web starts. The api doesn't wait for OPA.
When the api starts, it runs migrations, then seeds the default tenant and admin if `RUN_SEED=true` (it is, in `docker-compose.yml`), then starts the server. That's where `admin@example.com` / `admin123` comes from.
While the web image is being built, it runs the codegen from [[03 How Parts Talk -  Communication & Naming Conventions|section 3]] (everything except the page registry), then serves the app with Vite's dev server.

**Outside the stack**
OnlyOffice (editing documents) and FSS3 (S3 file storage) are deployed separately. The api sends uploads to FSS3 for tenants set to S3; everyone else's go to the `api_uploads` volume.
