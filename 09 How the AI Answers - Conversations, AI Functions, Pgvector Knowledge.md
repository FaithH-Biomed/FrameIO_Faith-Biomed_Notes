![[9.svg]]

## The big picture

Think of Ask AI as a phone consultant helping the Subang front desk.

- **The model (OpenAI, Anthropic...) = the consultant on the phone.** Smart, but can't touch anything in the outlet. It only hears what it's told and replies "please look up X" or "please book Y".
- **The API = the receptionist holding the phone.** She writes the briefing (the system prompt), does every lookup the consultant asks for with the *asking staff member's* keycard, reads the answer back, and repeats. Up to 20 rounds per question.
- **AI functions (tools) = the forms she's allowed to fill in for him.** `query_data`, `create_record`, "search the wiki", "send a WhatsApp" (MCP).
- **pgvector knowledge = a box of index cards.** Records are copied onto cards and filed by *meaning*. Before calling, she pulls the ~12 cards closest to the question and staples them to the briefing.
- **Memory = a profile card about the caller.** Clipped to every briefing, only if the caller turned it on.
- **Conversations = the call log.** One per staff member, private.

## Where I got stuck

**Where does each piece live?**
- Settings: one JSON blob, `tenants.settings.ai`: models with encrypted keys, skills, MCP servers, who may use which model. Edited in Admin > AI settings (`admin.settings`).
- Chats: `ai_conversations` + `ai_messages` (tool calls kept in `tool_calls`). One `ai_agent_runs` row per turn, plus an `ai_chat` row in `audit_logs`.
- Memory: `user_preferences.ai`, one row per user.
- A turn paused for confirmation: Redis, 15 min. The plan card: API memory only.
- Knowledge: `ai_knowledge_chunks` (records), plus the wiki and DMS chunk tables.
- MCP servers: outside FrameIO. Only their address and settings sit in `tenants.settings.ai`.

**What's a "round" in the agent loop?**
One round = one call to the model. It either answers, or asks for tools; the API runs them and calls again with the results. Limit 20 (`AI_AGENT_MAX_ITERATIONS`, max 30). At the limit, one last call without tools forces an answer.
Risin Eg.: "Who clocked in late today, and what are their bookings?" could take 3 rounds: `query_data` on attendance, then `query_data` on bookings, then the answer. The model can also ask for both in one round.

**What is an "AI function", and who can add one?**
A tool = name + description + parameters + a handler that runs inside the API. The model only sees the first three.
- Platform: 29, registered when the API starts (`ai-tools.ts`).
- Plugins: `registerAIFunction()`. 11 of the 14 catalog plugins add some (wiki search, DMS search, `forms_create_form`...). The plugin chooses to *offer* them; the tool list doesn't check whether the plugin is switched on for the tenant.
- MCP: tools from outside servers an admin connects, named `mcp__<server>__<tool>`.
- Modules: none. Risin's 13 modules can only set two flags per entity: `aiAllowedActions` (in `.dataTableConfig()`) and `.aiKnowledgeConfig()`. The client vault's Core.md says modules can add abilities; the code says only plugins can.
- `useAI()` in the SDK sends `functions` and `dataAccess`, and the API ignores both. Each call also starts a new chat in the user's history.

To block one, an admin writes a policy on the tool itself ("run_ai" on `query_data`). That blocks the whole tool, for every entity, never per record.

**Does the AI follow the house rules?**
Half. Same keycard, not the house rules ([[06 How Policies Apply - Write, Publish, Decide, Enforce|section 6]]).
- Keycard (RBAC): yes. `query_data` checks the entity's read permission.
- House rules (Policy Studio): no. The data tools write their own SQL instead of going through the crud/query services, so record rules are never asked.
- The AI domain note says every tool call gets "the same permission checks as the UI". Not for policies.

Risin Eg.: once an Admin turns AI on, the Subang receptionist asks "who clocked in late today?". `query_data` on `staff-attendance.record` passes RBAC (she has `.read`) and returns everyone's rows. My Attendance, through `/data`, shows only hers, because the house rule "own attendance records only" adds a filter there. Same if she picks Attendance records as a chat source: the last 20 rows get pasted into the prompt.

So it's a security gap, not just a design choice: the same rows, a second door that skips a check (OWASP calls it broken access control). Colleagues' clock-ins, absence reasons and payable hours would leak across every outlet, since the AI reads the whole company's rows. Not live yet, because Risin's AI is off until an Admin adds a model. Raise it with Daniell before anyone turns it on. Quick fixes: give attendance an `aiAllowedActions` list without "read" (no list today means reads are allowed), or block `query_data` for Receptionist and Stylist. The real fix is FrameIO's. In [[Questions to Ask]].

**Can the AI change data?**
Reads are on by default. Writes are off unless the entity lists them in `aiAllowedActions` (or the server has `AI_MUTATIONS_DEFAULT_ALLOW=true`).
Risin Eg.: "book Aisha at 4pm" gets a 403. No Risin entity sets `aiAllowedActions`.
When a write is allowed, it logs the event and the audit row (`source: "ai"`) but skips policies and re-indexing.
Only MCP writes pause for "Confirm?". `create_record` never asks. The "AI chat turn" doc says risky writes pause; that's MCP only.
"Paused" isn't chat memory: the half-done turn waits in Redis for 15 min, like a waiter holding your order slip until you say "yes, charge it". Confirm → `POST /ai/chat/confirm-tool` carries on. Decline → the model hears "User declined this action". After 15 min → "Confirmation expired".

**Memory: when is it read, and when is it written?**
- Read in step 3: if memory is on, the whole summary is pasted into the briefing. It's not a search.
- Written in step 7, after the reply, in the background: one hidden call asks "anything lasting about this user?" (last 10 messages), a second merges it into the summary. Skipped if the reply was stopped or a turn is paused.
- Two switches in Preferences > Memory: "Enable memory" and "Learn from chat". With Learn from chat off, the only ways in are the chat's Memory panel ("Add or update", then Send) or editing the summary in Preferences. Saying "remember that" in chat then saves nothing, even if the AI says it will.
- Kept apart by the login: every read and write uses the user ID from the login, never from anything the browser sends. The lock is in the code, not the database, so anyone with database access can read everyone's.

Risin Eg.: the Subang receptionist types "I'm a receptionist at the Subang branch" into Memory > Add or update. From then on every briefing has it. Supervisor A's memory never shows up in Supervisor B's chats.
Quirk: switching memory on from the chat panel also switches Learn from chat back on.

**What are the "SSE events"?**
Like a food delivery app: one open line, and the server pushes "preparing... rider picked up... delivered". FrameIO sends five: `tool` ("Querying data..."), `plan_update`, `tool_confirmation` (the Confirm dialog), `done`, `error`.
Catch: only progress streams. The whole answer arrives at once in `done`, no word-by-word typing. `useAI()` gets plain JSON, so no progress at all.

**Which screens manage all this?**
- Everyone: the Ask AI panel (History, Memory, New chat; Add files, Sources and skills, model picker, Stop) and Preferences > Memory.
- Admins: Admin > AI settings, 7 tabs: General, Models ("Who can use"), Skills, MCP servers, Knowledge base (sources, index by default, Entity reindex), Activity (runs per user), Transparency.
- Missing: no way to delete or rename a chat, though the API has `DELETE /ai/conversations/:id`. No admin view of anyone's memory.

**Does RAG need MCP? Where does MCP live?**
No. RAG reads FrameIO's own filing cabinet (pgvector). MCP is a phone line to *other* offices: servers hosted somewhere else, registered by URL. FrameIO hosts none.
On 23 Nov: nothing MCP-like in our Coolify (its own built-in MCP server is switched off), and no tenant on staging has one set up.

![[9-note.svg]]
**What is pgvector, in plain words?**
Each card gets 1536 numbers that describe its meaning. Two texts about the same thing get numbers pointing the same way. Cosine = how close the directions are.
Risin Eg.: "Which bookings are still waiting?" points close to the cards that say "Status: pending", even without sharing a word. A keyword search (the existing `search_vector`) runs alongside it.
After that, each hit is re-checked like opening the record, so house rules *do* apply here. The `recall_knowledge` tool skips that re-check.
Catch: "Aisha's next booking?" can't find *her* booking. The card says "Customer: c1", not her name ([[05 How Data Is Shaped - Entities, Udf, Search, Saved Views, Workflows|section 5]]), so neither search knows it's hers.

**RAG words I kept mixing up**
Same card box, two jobs: filing (step 8) and finding (step 3).
- **Chunk** = one index card cut from a record or page. Records: 900 characters, max 33 cards. Wiki/DMS: up to 4,000, cut at paragraphs.
- **Overlap** = the panorama trick: the last 120 characters of a record's card repeat on the next, so a sentence on the cut survives.
- **Embedding** = the card's pin on a meaning map. "Annual leave" and "paid holidays" land close together.
- **Embedding model** = the pin machine (`text-embedding-3-small`). Separate from the chat model, never writes answers.
- **Dimensions (1536)** = how many numbers per pin. A paper map has 2.
- **Vector / pgvector** = the pin's numbers / the Postgres add-on that stores them and finds near ones.
- **Cosine** = how close two pins point. **HNSW** = signposts in the filing room, so a search doesn't walk every aisle.
- **Top-k** = grab the k nearest cards (8 for records).
- **Keyword search (FTS)** = Ctrl+F on the records' own `search_vector`, 5 hits. Catches exact codes. Records only.
- **RRF** = two judges' rankings combined by position, because their scores aren't comparable. Then one card per record, 12 max.
- **Re-check** = the guard checks your badge again for each record before it's used.
- **Augment** = staple the cards to the briefing, under "Retrieved knowledge".
- **Hallucination** = a confident made-up answer. Likelier when no cards come back: the "don't invent facts" line is only added when there are cards.

**Embedding model vs chat model?**
- The chat model reads and writes (the consultant). The embedding model only turns text into a position (the postcode machine). Neither can do the other's job.
- They never talk: pins stay in Postgres, and the chat model only gets the cards' *text*. So any pair works. Anthropic's own docs pair Claude with Voyage.
- The pairings that matter: the same embedding model for filing and finding, and 1536 numbers to fit the columns. Change it → re-index everything. Swap the chat model → nothing to redo.
- Training: a chat model is graded on its words, an embedding model on distances (pull matching pairs together, push the rest apart). That's why a pin means nothing on its own.

**Why does an Anthropic tenant get no knowledge?**
Anthropic makes no embedding models. And FrameIO has no separate embeddings setting: it borrows the *default* chat model's address and key and calls `<baseUrl>/embeddings`. Default = the preferred model, else the first, so a tenant with both OpenAI and Claude still gets nothing if Claude is the default. Azure likely fails too (its address pattern is different).
When the question can't be pinned, the whole knowledge step stops: records, wiki, DMS, even the keyword search that didn't need pins. No error for the user.
So it's OpenAI-*format*, not OpenAI-only. An Ollama with qwen3-embedding (trimmed to 1536) should work, but chat would have to move to that Ollama too, and `AI_EMBEDDING_MODEL` is one name for the whole server (not set in our Coolify, so it's `text-embedding-3-small`). The proper fix, embeddings with their own provider, key, model and size, has to come from FrameIO. In [[Questions to Ask]].

**How do one record's cards stay together?**
Not through their pins. Each card is stored with its record ID, and the merge keeps only the best card per record. Wiki and DMS cards aren't grouped.

**Two leave pages: which one wins?**
Say HR has "Employees - Contract" (no paid leave) and "Employees - Permanent" (14 days). "How many leave days do I have?" pulls both, because both *are* about leave. The model can't pick: the briefing has no name, role or employment type. Not a bug, a limitation. Only the user's own memory could fill it in. In [[Questions to Ask]].

**Indexed mid-chat: does the next message see it?**
Yes. Step 3 runs on every message with a fresh search, and old cards aren't kept. Three catches: the filing must have finished (seconds), the search uses only the latest message ("any update?" matches little), and the model still sees its own older answers.
