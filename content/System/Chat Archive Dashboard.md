# Chat Archive Dashboard

> [!summary] Historical backfill in progress
> **1,159** accessible chats are inventoried. **13** have been reviewed: **11 captured**, **2 marked no durable material**, and **1 active Codex chat is deferred**. **1,145 remain pending.**

## Coverage

| Source | Inventoried | Captured | No durable material | Active, deferred | Pending | Unavailable or duplicate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| ChatGPT | 1,127 | 9 | 2 | 0 | 1,116 | 0 |
| Codex | 32 | 2 | 0 | 1 | 29 | 0 |
| **Total** | **1,159** | **11** | **2** | **1** | **1,145** | **0** |

The persistent queue is the hidden machine ledger: `System/.chat-archive-ledger.json`. Its `threads` field is an array; count each entry's `status` when refreshing this dashboard.

## The archive loop

1. Enumerate every page of active and archived ChatGPT and Codex history.
2. Read each pending conversation's accessible message pages.
3. Save one concise source record in the right area's `Conversations/` folder when it contains useful material. Start with the useful knowledge, move from general to specific, keep metadata lean, and put AI analysis and Ganaa's stated view later. Add a diagram or image when it makes the idea clearer. Mark a truly empty or one-off chat `no_durable_material` with a reason.
4. Connect reusable ideas to canonical notes in `Notes/`, with links back to their source conversations.
5. Verify the notes and links, then update the queue and these counts.

This is a knowledge archive, not a transcript dump. A title or a request to archive is not enough to mark a chat complete. Full transcripts are kept only when Ganaa asks.

## Current run

- The local automation **Archive and grow Gantulgaby** is active at 09:00 and 21:00 Japan time.
- On 2026-12-05, its prompt was updated to produce knowledge-first notes with lean provenance and useful topic visuals. The next scheduled output has not yet been reviewed.
- It is configured to process up to 25 oldest pending or review conversations each run. At the maximum 50 dispositions per day, the current queue needs about 23 days; runs with fewer completions take longer.
- The earlier scheduled version depended on WSL and failed with `Wsl/E_ACCESSDENIED`. It has been changed to native Windows file writes.
- The native local-write version has **not yet had a successful scheduled run verified**. Treat the automation as configured, not proven, until a scheduled run writes and verifies its notes.
- All seven local Codex projects currently point to this vault. ChatGPT cloud projects do not have live access yet; see [[System/ChatGPT and Codex Connection]].

## Last verified work · 2026-12-04

Nine older study chats were read and captured under Career and Academics → Conversations. Seven reusable knowledge notes were created and linked to their source records. Two thin or contradictory quiz chats were read and marked no-durable with reasons. Two earlier Codex conversation records were reviewed, corrected, and moved into Business and Work → Conversations.

## Commands

- **Capture this to Obsidian** — save durable outcomes and update matching notes.
- **Archive this conversation to Obsidian** — save a concise source record in the current project's mapped area.
- **Bring my previous chats into Obsidian** — continue the whole paginated history backfill, not only the current chat.
- **Find this in my Obsidian** — search the vault and follow useful note connections.

%% Refresh counts from the ledger after each processed batch. Do not infer completion from the latest history page. %%
