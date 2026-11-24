![[5.svg]]

## The big picture

Think of FrameIO's data as a spreadsheet.

- **Entity = a sheet's column headers.** `bookings.booking` has customerId, branchId, bookingDate, bookingTime, status... Each column also has a type: date, select, reference.
- **Record = one row.** Aisha's booking at Subang, 21 Nov 3pm, pending.
- **The module designs the headers; FrameIO does the rest.** Risin's bookings module only writes `defineEntity("bookings.booking")`. Saving, checking, storing, searching and status changes all belong to FrameIO.
- **The twist: it's one giant sheet.** There's no bookings table. Every row of every entity sits in `data_records`, with an `entity_key` column saying which "sheet" the row belongs to.

## Where I got stuck

**What's FrameIO's and what's Risin's?**
Risin owns the designs and the pages: 28 entity definitions across 12 of its 13 modules, plus pages like BookingsPage. None of its modules have routes or tables of their own. Every save and every list goes through FrameIO's `/api/v1/data/...`.
Risin's additions inside FrameIO's part are the opening-day setup from section 6 (roles and house rules). The checks in flow 3 use them.

**The 6 flows, with Risin**
1. **Define:** HQ updates the master template. Risin's code changes, the API restarts, and the headers are copied into `metadata_entities`. A new column only exists after a restart.
2. **Custom fields (UDF):** one outlet adds its own column, e.g. "How did you hear about us?" on customers, but only if HQ allowed it (`allowUdf`). Risin allows it nowhere, so a new booking field means a code change.
3. **Save:** the front desk books Aisha. Keycard (RBAC), then "are these real columns?", then house rules (Policy Studio), then the row is added, then the logbook and announcements.
4. **Find:** the manager filters "pending" and searches "birthday". Search means "contains", on text-type columns only.
5. **Saved view:** like a saved search on Shopee. It keeps the filters, sort and columns, not the results or the search text. Only I can see mine.
6. **Status (workflow):** like parcel tracking: fixed stages, only allowed moves. Only `task.status` exists, added by a migration; nothing else can add one. Risin's booking status is just a column the Bookings page changes, like a status written on a whiteboard. Nothing stops someone writing a different one (a `PATCH` can change it directly).


![[5-note.svg]]
**Entity or record?**
Entity = the design (the headers, like a class). Record = the data (a row, like an instance).
Quick test: if a someone or a when is attached ("Aisha's booking on Friday"), it's a record. If it's the kind of thing ("bookings"), it's an entity.
More Risin pairs:
- `customers.customer` → Aisha Tan's profile (a contact card)
- `branches.branch` → the Subang outlet (a shop on a store locator)
- a staff shift → Ben, Saturday, PJ (a line on the duty roster)
- `bookings.locked_slot` → Ben blocking Friday afternoon (a "reserved" sign)

**So where's the bookings table in pgAdmin?**
There isn't one. pgAdmin shows `metadata_entities` (1 row: the headers of bookings.booking) and `data_records` (all the rows). To see "the bookings table":
`SELECT data FROM data_records WHERE entity_key = 'bookings.booking';`
Exception: plugins do get real tables, e.g. `plugin_wiki_pages`.

**Field types vs JSON**
Inside `data`, everything is plain JSON: text, numbers, true/false, lists, objects. A date is just the string `"2026-11-21"`. The type is like formatting a spreadsheet column as "Date": it decides the input box, the sorting, and what search looks at.
Catch: the API only checks that the column names exist, not types or required fields. The form in the browser does that.

**Why does a booking say c1, not Aisha?**
A reference column works like a VLOOKUP: the booking keeps Aisha's ID, and her name lives in her `customers.customer` row. So the API's search on bookings won't find "Aisha", because `customerId` isn't a text column.
