# ChatGPT and Codex Connection

> [!summary] One vault, two different connections
> Gantulgaby is the shared, live knowledge base for the seven local Codex projects. ChatGPT conversation history can be imported into it, but ChatGPT cloud projects cannot search the local vault live until a supported MCP connection is configured.

## How the knowledge moves

```mermaid
flowchart LR
    C[ChatGPT history] -->|paginated import| I[Codex archive flow]
    X[Codex history] --> I
    I --> L[Source record in area Conversations]
    I --> Q[Conversation ledger]
    L -->|provenance links| K[Reusable notes in area Notes]
    K <-->|meaningful wikilinks| K
    K --> A[Area guides]
    A --> M[Knowledge Map]
    P[Seven local Codex projects] <-->|shared vault files| K
    H[ChatGPT cloud projects] -. live retrieval not connected .-> T[Secure MCP Tunnel]
    T -. not configured .-> K
```

Each useful conversation gets a short, traceable source record. Only ideas, decisions, methods, or information useful on their own become canonical notes. Source records link to those notes; canonical notes link back to their sources. This keeps the graph navigable and preserves where an idea came from.

## What is connected now

- **Codex:** The seven local Codex projects listed in [[System/Project Registry]] all use `D:\Obsidian\Gantulgaby`. Their project and area rules point Codex to the vault's shared notes, guides, registry, and templates.
- **ChatGPT history import:** The local Codex archive flow can enumerate ChatGPT history, read conversations, and write useful outcomes into the mapped areas. Its full status is in [[System/Chat Archive Dashboard]].
- **ChatGPT live retrieval:** Not connected. The ChatGPT project list contains cloud projects, which do not share the local vault path. The Obsidian skill can guide note writing but is not itself a live vault database connection.

## The live ChatGPT bridge

The supported route is a small MCP service for the vault connected to ChatGPT through Secure MCP Tunnel. ChatGPT's current custom MCP support depends on plan and workspace permissions; see [OpenAI's connection guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) and [Secure MCP Tunnel guide](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels).

The bridge should start with bounded, read-only tools for searching and reading selected Markdown notes and following their links. It should exclude hidden system data such as the archive ledger and Obsidian settings. Archiving into the vault would need a separate, tightly scoped write action and must still follow [[System/ChatGPT Commands]] and [[System/Capture Guide]]. Some ChatGPT plans only allow read/fetch access, so live retrieval and direct ChatGPT-to-vault archiving may have different availability.

**This bridge is a design target, not an installed connection.** The tunnel, MCP service, and ChatGPT custom connection have not been set up or tested. No ChatGPT cloud project should be described as having live Obsidian access until a search from that project succeeds.

## Use the system

- In Codex: **Find this in my Obsidian**, **Capture this to Obsidian**, or **Archive this conversation to Obsidian**.
- To bring in older chats: **Bring my previous chats into Obsidian**. The job continues the ledger backlog in batches; it does not only save the chat that contains the command.
- To keep material private: say **Off the record** for the scope that should not be saved.
