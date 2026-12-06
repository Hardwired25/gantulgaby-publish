# Project Registry

Map Codex and ChatGPT project IDs to one stable vault `project_id`, destination, and hub. Project IDs below come from the app's project list. When a project corresponds to an existing area, reuse that folder and guide. Use the stable vault slug in note metadata and preserve the original platform ID in `source_project_id`. Route by the conversation's primary outcome when it clearly belongs elsewhere; use the project mapping as the default and tiebreaker.

| Vault project | Codex project (app ID) | ChatGPT project (app ID) | `project_id` | Capture folder |
| --- | --- | --- | --- | --- |
| Obsidian | `Obsidian` (`833149a8-17b2-443e-b6a7-feaa7d36c741`) | `Obsidian` (`g-p-a247b9bf03088191a39923e788515ff4`) | `obsidian` | `Inbox/` |
| Career and Academics | `Academics` (`362acc3a-aea1-486d-a57c-b07b060ff70e`) | `Career and Academics` (`g-p-4e359b1a13308191a9c1a7c66708bb1b`) | `career-academics` | `Areas/Career and Academics/Notes/` |
| Business and Work | `Business and Work` (`9f899d4f-c52a-46d8-92f2-a9cfe26eb3d8`) | `Business and Work` (`g-p-6941a40222a08191a46d9f5d44f7b5b1`) | `business-work` | `Areas/Business and Work/Notes/` |
| Health & Fitness | `Gym` (`702f8788-78c2-46e5-a2d0-b0e64a2ddf2d`) | `Health & Fitness` (`g-p-693fd9228df08191a1d3926e696309f1`) | `health-fitness` | `Areas/Health & Fitness/Notes/` |
| Personal Growth & Learning | `Personal Growth & Learning` (`906e9bc8-1d8e-478a-adca-1b77e2aa93ab`) | `Personal Growth & Learning` (`g-p-693d3488881081918e2e7a51f2968eb2`) | `personal-growth-learning` | `Areas/Personal Growth & Learning/Notes/` |
| Finances | `Finance` (`265a3f8c-0105-425c-9aba-68cf7137ce80`) | `Finance` (`g-p-693d5eb028b88191ba3e91e705980c18`) | `finances` | `Areas/Finances/Notes/` |
| Hobbies | `Hobbies` (`e2935af5-6f57-4774-be71-ea10b0c7bee1`) | `travel` (`g-p-69bcef52bce0819196b65adda736a4c5`) | `hobbies` | `Areas/Hobbies/Notes/` |

## Additional ChatGPT projects

| ChatGPT project | App ID | Default destination |
| --- | --- | --- |
| Fieldwork | `g-p-6a7984682c38819194a302798ff81001` | `Areas/Career and Academics/Notes/` |
| ロータリー | `g-p-6af2442928088191a698852d54f16cc2` | `Inbox/` until a dedicated area is chosen |
| Bench press stats (legacy) | `g-68278fb711f881919f635175ace543f9` | `Areas/Health & Fitness/Notes/` |
| Clayden chemistry study (legacy) | `g-3pqrO7KSp` | `Areas/Career and Academics/Notes/` |
| Mozart jazz discussion (legacy) | `g-CPgdui5Ib` | `Areas/Hobbies/Notes/` |
| Unnamed design and communication project | `g-pmuQfob8d` | Route each conversation by its subject; project name is unavailable |
| Unnamed assistant-help project | `g-67ec3b4988f8819184c5454e18f5e84b` | `Inbox/` unless its content belongs to an area |

Other or projectless conversations route by their main outcome and the area guides. Use `Inbox/` only when no area reasonably fits or the mapping is uncertain. Update this table when project IDs change; do not guess a platform ID from the display name.

This registry applies to the project the conversation originates in. Saying “to Obsidian” names the vault as the storage destination; it does not switch the capture to the Obsidian Codex project's Inbox route.

## Live connection check · 2026-12-04

The Codex project list confirms that all seven local Codex projects above use `D:\Obsidian\Gantulgaby`. The ChatGPT projects are cloud projects and have no local vault path. Codex can use the shared files; ChatGPT live search needs the separate MCP connection described in [[System/ChatGPT and Codex Connection]].

The Obsidian project's `Areas/Obsidian` folder was intentionally removed by Ganaa. Route its captures to `Inbox/`; use [[Home]] as the vault hub. The local project bootstrap remains in the vault's `AGENTS.md`.

When adding a project, confirm its exact name, create or reuse its folder and hub, and add the vault bootstrap from [[System/ChatGPT Commands]]. For names with Windows-invalid characters or collisions, record the actual folder explicitly. When renaming a project, move the existing folder, update its registry entry and hub, and retain its ID. If there is no clear registered project, use the area and inbox routing in [[System/Capture Guide]].

