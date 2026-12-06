---
type: conversation
project_id: obsidian
source_project_id: 833149a8-17b2-443e-b6a7-feaa7d36c741
source: codex
conversation_id: 01a248bc-98ed-7973-846c-d62a19aec68d
capture_id: "codex:01a248bc-98ed-7973-846c-d62a19aec68d:kindle-sync-identifiers"
---

Kindle Calibre Sync can identify curated notes with hidden Kindle metadata. The importer now checks **kindle-bookId** first and prefers a same-ID note with the user's regular **title** property. The enabled **kindle-notes-cleanup** CSS snippet hides Kindle-prefixed property rows from the visible Properties block; the YAML stays available to the plugin.

Six existing curated notes were paired with Kindle IDs and titles read from their duplicate notes: [[Clippings/Books/Kindle Highlights/Agustina-Tender Is the Flesh]], [[Clippings/Books/Kindle Highlights/Franz Kafka, Ritchie Robertson The Metamorphosis; Other Stories]], [[Clippings/Books/Kindle Highlights/John-East Of Eden]], [[Clippings/Books/Kindle Highlights/Ngugi-Weep Not, Child]], [[Clippings/Books/Kindle Highlights/The Value of Others-Taraban]], and [[Clippings/Books/Kindle Highlights/君たちはどう生きるか-源三郎]].

No Kindle sync was run. The duplicate notes remain intact, and the importer still appends new highlights at the end of a note, so placement below the My Notes heading remains to be addressed before a safe sync. The saved folder setting currently points to Clippings/Books/Kindle Highlights, which differs from the blank state in the handoff. Reload and verify the plugin before the next sync.
