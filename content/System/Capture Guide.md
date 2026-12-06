# Capture and Knowledge Guide

Gantulgaby is a connected knowledge base, not a pile of chat summaries. Keep each conversation traceable, distill lasting ideas into notes that stand on their own, and connect related ideas with useful links.

## The shape of the knowledge base

- **Conversation records** in each area's `Conversations/` folder preserve what a useful chat established, where it came from, and what it connects to.
- **Knowledge notes** explain one reusable idea, decision, method, fact set, or course concept.
- **Area guides** collect related notes; a note can appear in more than one area view through `related_areas`.
- **Connections** are wikilinks that explain how an idea supports, affects, or differs from another. Link with a reason; do not add filler links.
- [[System/Knowledge Map]] is a small hand-curated map of durable clusters, not a second list of every note.

For each useful conversation, create one concise source record in its primary area's `Conversations/`. Keep evergreen knowledge, decisions, and reference notes in `Notes/`. Create or update a knowledge note only for something useful on its own. Link the source record to those notes and each knowledge note back to the source. An archive must say something useful on its first screen; it must not say only “Ganaa asked to archive this chat.”

## Choose a destination

Choose automatically from the conversation's main outcome and context. Use the exact Codex or ChatGPT project ID in [[System/Project Registry]] for its default area. If the main outcome clearly belongs elsewhere, choose that area and record related areas. For mixed outcomes, create separate notes only when each can be found and updated independently. Use Inbox when no area reasonably fits. Read the destination area's `AGENTS.md` and guide before writing.

“To Obsidian” means save in Gantulgaby; it never switches to the Obsidian project. “In this project” keeps the current source-project mapping. The Obsidian project itself maps to Inbox unless another destination is explicit.

## Capture and archive

- Keep confirmed decisions and rationale, reusable findings with provenance, dated figures with units, durable user preferences, and agreed next actions.
- Skip throwaway drafts, repeated status turns, and trivial one-off tasks unless they hold information Ganaa will need again.
- For a history backfill, review all paginated ChatGPT and Codex history, including archived chats. Do not infer coverage from the newest page. Record every thread in the persistent ledger as captured, no durable material, unavailable, duplicate, or pending.
- Read all available message pages. Mark partial retrieval honestly; never substitute the current request for the requested history.
- Keep transcripts out by default. Include one only when Ganaa asks.
- Search for matching source IDs and concepts before creating. Merge into canonical notes when appropriate; keep IDs stable and preserve manual edits.
- Respect “off the record.” Redact credentials and sensitive identifiers. Do not capture sensitive personal information without permission.

## Make notes easy to grasp

- Use a specific, human title. Open with the answer, result, or general idea a reader came for—not a recap of the chat.
- Put reusable knowledge before conversation history. Explain the idea in plain language, then add the details, examples, evidence, and caveats needed to use it correctly.
- Keep the first screen focused on the takeaway and the few details that change what it means. Use the template as a scaffold, then remove empty headings, repeated points, and unused metadata.
- Put AI analysis and Ganaa's own view in clearly labeled sections after the general knowledge. Include Ganaa's view only when he stated it; never turn an AI suggestion into his preference or decision.
- Add a useful visual when it makes a relationship, process, comparison, or structure easier to understand. Use a clear Mermaid diagram or chart when that is the best fit; use a generated or sourced image when a real illustration will teach the idea better. Keep it accurate, place it beside the explanation, and add descriptive alt text. Skip decorative images and visuals that add no information.
- Prefer short paragraphs and a few meaningful headings. Avoid redundant sections and decorative label stacks.

## Properties and names

Name dated captures `YYYY-MM-DD - Specific title.md` in Japan time. Keep a knowledge note's filename stable when updating it. Use meaningful Japanese or English.

For AI-written captures, use only properties that help identify the note or preserve its provenance. Conversation records normally need these six fields:

| Property | Purpose |
| --- | --- |
| `type` | `conversation`, `decision`, `reference`, `plan`, `meeting`, `concept`, or `data` |
| `project_id` | Stable vault slug from the registry |
| `source_project_id` | Exact Codex or ChatGPT app project ID |
| `source` | `codex` or `chatgpt` |
| `conversation_id` | Stable thread or conversation ID |
| `capture_id` | `<source>:<conversation-id>:<topic>` |

The folder shows the primary area; a dated conversation filename also carries its date. Use `project_id` and `source_project_id` only when the source maps to a registered project. Omit `status`, `area_id`, `created`, `updated`, and `tags` by default; add a tag or `related_areas` only when it solves a real retrieval need. For a standalone knowledge note, prefer a short `type` plus a link to its source conversation instead of copying the conversation's metadata. Keep source records in `Conversations/`; put standalone reusable notes in `Notes/`.

## Retrieval and connection

Before answering from Ganaa's history, search the likely area and open its guide. Follow only links that add context. Cite retrieved notes with `[[Note title]]` links. When a note spans areas, link the exact associated note, not only the area hub.

Explain each new connection in a few words, such as “sets the spending limit for this hobby.” Add a cluster to [[System/Knowledge Map]] when several durable notes form a useful path. Keep the graph sparse enough to navigate: clear hubs plus strong links beat generic crosslinks.

## Automation and coverage

The scheduled archiver must inventory ChatGPT and Codex history in history mode, follow all page cursors, include active and archived listings, and persist its queue in `System/.chat-archive-ledger.json`. It must process older pending threads rather than only new or most-recent chats. Each discovered source ID needs a clear disposition. If a run cannot finish, leave the rest pending and resume on the next run. Conversation source records belong in area `Conversations/` folders; evergreen notes belong in `Notes/`.

The automation is configured for two daily runs. Its move to local writes has not been verified by a successful scheduled run; report it as configured, not proven, until a real run saves and verifies an archive.

ChatGPT history can be imported from the local conversation list. ChatGPT cloud projects cannot search a local vault in real time unless a supported source connection is available. Connected Codex projects can search the live vault.
