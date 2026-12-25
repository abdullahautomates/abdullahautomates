# N3OS

A company brain that brings knowledge, action and evaluation into one system. It learns how a company works, runs its procedures, and tests itself before anything about it changes.

I designed it and led development. It was built in July 2026 as a proof of concept on a fictional company's data, and tested with World Wide Waves, a go-to-market agency. The source is private, so this page covers how it works.

<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/n3os-architecture-dark.svg"><img src="../assets/n3os-architecture.svg" width="100%" alt="N3OS architecture"></picture>

**Contents:** [Results](#results) · [Ingestion](#1-ingestion) · [Knowledge](#2-knowledge) · [Email threads](#email-threads-drawn) · [Who sees what](#who-sees-what) · [Action](#3-action) · [Evaluation](#4-evaluation) · [Engineering decisions](#engineering-decisions) · [Security](#security) · [Stack](#stack) · [Scope](#scope)

## Results

All measured on demo data, July 2026. The unit tests were rerun in December 2026.

| Check | Result |
| :--- | :--- |
| Correct answer, 100 questions | 87% (72% on the first full run) |
| Correct source, 100 questions | 84% (73% on the first full run) |
| Event matched to the right procedure, or correctly to none | 15 of 15 |
| Contradiction cases handled | 4 of 4 |
| Cost of a full 14-step procedure run | $0.105 |
| Running cost at 50 people, 8 questions a day | $2.54 per person per month |
| Unit tests | 372 passing |

## 1. Ingestion

Gmail and Slack push new messages in through a signed webhook. Notion and Google Drive sync on demand, and people can upload files, including scanned PDFs with tables. Each document then feeds three things at once: vectors for search, a graph of who and what, and any procedure hidden inside it.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
flowchart TD
    G["Gmail, Slack<br/>signed webhook"] --> N["Normalize into<br/>documents and messages"]
    D["Notion, Google Drive<br/>sync on demand"] --> N
    U["Uploads, PDFs,<br/>scanned tables"] --> N
    N --> C["500-word chunks,<br/>50-word overlap"]
    N --> RT["Reply tree saved<br/>message by message"]
    N --> TR{"Reads like a<br/>procedure?"}
    C --> EM["Embed everything first"]
    EM --> TX["One transaction:<br/>swap old rows for new"]
    TX --> PG[("Postgres + pgvector")]
    RT --> PG
    C --> EX["Extract people, projects,<br/>policies and relations"]
    KN["Names already<br/>in the graph"] --> EX
    EX --> CK["Drop any type that<br/>isn't on the allowed list"]
    CK --> NE[("Neo4j graph")]
    TR -->|no| ST["Stays searchable"]
    TR -->|yes| HS{"Same file<br/>seen before?"}
    HS -->|yes| SK["Skip, no model call"]
    HS -->|no| XS["Extract trigger, steps,<br/>roles and approvers"]
    XS --> VA["Every approval must<br/>point at a real step"]
    VA --> SL[("Skill library")]
    classDef know fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    classDef act fill:#cf4a1d,stroke:#cf4a1d,color:#ffffff
    class PG,NE know
    class SL,XS act
```

Why it's built this way:

- **The graph reuses names.** Extraction sees up to 300 names already in the graph, so "Tom" and "Tom Bradley" end up as one person.
- **Nothing is deleted until its replacement is ready.** Embedding happens before the old rows go, so an outage at the model provider can't empty the knowledge base.
- **A graph failure doesn't lose the document.** It's already saved and searchable by then.
- **Procedures find themselves.** A cheap model reads the first 600 words of each document, and only likely procedures go to the stronger model. An SOP on page 40 of a manual doesn't need a second upload.

## 2. Knowledge

One cheap model call then picks the retrieval path and how wide to search.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
flowchart TD
    Q["Question + conversation"] --> C{"Router: one call,<br/>two decisions"}
    C -->|KNOWLEDGE| K["Vector search"]
    C -->|RELATIONSHIP| R["Resolve the entity,<br/>then vectors + graph"]
    C -->|THREAD| T["Rebuild the conversation"]
    C -->|RECENCY| N["Newest first: plain SQL,<br/>no model guessing"]
    C -->|ACTION| A["Hand over to the<br/>action layer"]
    K --> W{"How hard?"}
    W -->|SIMPLE| S["3 documents + 2 messages"]
    W -->|COMPLEX| X["4 documents + 3 messages"]
    X --> E["Query expansion: search the words<br/>a contradicting record would use<br/>(up to 4 extra chunks)"]
    S --> G["Answer model"]
    E --> G
    R --> G
    T --> G
    N --> O
    G --> O["Answer with sources,<br/>and any record that disagrees"]
    classDef key fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    class C,W,O key
```

### Email threads, drawn

Long email threads are hard to follow: the replies stack up, people answer different messages, and the decision is buried in the middle. In N3OS you type what you remember about the conversation. It finds the thread by person or by meaning, then draws it.

<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/n3os-thread-dark.svg"><img src="../assets/n3os-thread.svg" width="100%" alt="One email thread as a flat inbox and as a reply tree"></picture>

Each person keeps one colour, branches show where the conversation split, and a sentence above the tree says what was decided. A toggle switches back to the plain Gmail layout for comparison. The replies come from saved parent links between messages, so no model guesses who answered whom.

### Who sees what

N3OS is a full web app with a dashboard, a conversation browser, a library of procedures, a team page and an approval inbox. Everyone signs in as themselves, and their level decides what they can see and do.

<picture><source media="(prefers-color-scheme: dark)" srcset="../assets/n3os-access-dark.svg"><img src="../assets/n3os-access.svg" width="100%" alt="What each access level can see and do"></picture>

The dashboard opens on a brief of what happened since you last logged in and what needs your action. The CEO, for example, sees what changed while they were away and which decisions are waiting for them, then can open any item to go deeper. A manager also sees every team, the client accounts it owns, which phase each conversation is in, and any escalations. Those numbers are worked out without a model, so they're instant and the same on every load.

Level is about authority and role is about function. An approval goes to the role the procedure names, such as CFO, and the CEO can always make the final call.

## 3. Action

Each procedure (SOP) found during ingestion is now a skill: a trigger, ordered steps, a role for each step, and who has to approve. When an event comes in, it matches the event to a skill, or to nothing. Most events should match nothing.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
sequenceDiagram
    autonumber
    participant E as Event
    participant M as Trigger matcher
    participant P as Planner
    participant H as Approver
    participant X as Executor
    participant G as Send guard
    participant O as Gmail / Slack / Notion
    E->>M: "A new designer starts Monday"
    M->>M: Compare with every active skill
    Note over M: Unknown or unclear means no match
    M->>P: Onboarding skill, 14 steps
    P->>H: Full plan, every step filled in
    H->>X: Approve
    Note over H,X: The only path to execution
    X->>X: Write each email, brief and notice<br/>from the company's documents
    X->>G: Message + destination
    alt destination is on the allowlist
        G->>O: Send
    else anything else
        G-->>X: Blocked, with the reason on record
    end
```

An action can leave the "proposed" state exactly once:

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
stateDiagram-v2
    [*] --> proposed: event matched a skill
    proposed --> approved: authorized person says yes
    proposed --> rejected: authorized person says no
    approved --> executed: every step produced its output
    approved --> failed: error saved, never retried silently
    executed --> [*]
    rejected --> [*]
    failed --> [*]
```

If two people press Approve at the same moment, both can pass a status check in code. So the database decides: the update only applies while the row still says "proposed", one request wins, and the other is told it lost.

## 4. Evaluation

N3OS writes its own exam from the company's documents and checks each supporting quote word for word against its source. When someone with authority flags a wrong answer, it drafts a fix to its own prompt. That fix has to get past a person and then the exam.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
flowchart LR
    F["Flagged answer"] --> D["System drafts<br/>a prompt edit"]
    D --> V{"Placeholders<br/>intact?"}
    V -->|no| RJ["Rejected"]
    V -->|yes| H{"Human reads<br/>the diff"}
    H -->|no| RJ
    H -->|yes| B["Exam on the<br/>old prompt"]
    B --> AP["Apply edit,<br/>reload modules"]
    AP --> A["Same questions,<br/>new prompt"]
    A --> S{"Did any<br/>score drop?"}
    S -->|yes| RV["Restore the file<br/>byte for byte"]
    S -->|no| KP["Keep it, bump<br/>the version"]
    classDef key fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    class S,RV,KP key
```

I tested this by approving a sabotaged edit on purpose, one that told the system to always reply "I do not know". The score went from 100% to 0% and the file was restored.

By default this check runs a spread-out sample of 10 questions so a person can wait for it. It can also run the full set.

## Engineering decisions

| What went wrong or was tempting | What the data showed | What shipped |
| :--- | :--- | :--- |
| The first exam scored 72% | Chat messages were 81% of everything searchable and pushed the real documents out of the results | Separate search budgets for documents and messages. Answers rose to 87%, the same on two reruns |
| The entity score looked too good | The scorer counted a give-up as a match, because an empty string is "in" every string | Fixed the scorer, which lowered the reported score from 87% to a true 60%, then improved the system to 80% |
| Sending easy questions to a cheaper model cut cost by 40% | 2 of 8 answers were wrong, and wider search didn't fix them | Rejected. Narrower search for easy questions shipped instead: 13% cheaper, no factual changes in 12 test questions |
| A contradicting invoice never showed up | It was written in billing language, so it ranked too low for the question asked | Query expansion with extra slots that never push out the original results |
| Fourteen model calls for fourteen steps | Two to three minutes of waiting, and details drifted between documents | One call writes all the outputs, so names and dates agree |

## Security

- Sending is off until someone names the allowed destinations. A missing setting blocks everything.
- Text from company documents is fenced before it reaches a prompt, because anyone who can upload a file can put words in front of the model.
- Authority comes from the signed session, never from what a request claims about itself.
- Webhooks are checked by signature, endpoints that spend money are rate limited, and decisions go to an audit log.

## Stack

| Layer | Tools |
| :--- | :--- |
| Backend | Python, FastAPI, about 8,000 lines |
| Data | Supabase Postgres, pgvector (3,072 dimensions), Neo4j |
| Models | Claude for reasoning and routing, Gemini for embeddings |
| Frontend | Next.js 16, React 19 |
| Connectors | Gmail, Slack, Notion and Google Drive through Composio |

## Scope

N3OS is a proof of concept. The numbers come from a fictional company's data, events are entered through its own app, and each deployment serves one company.

[Back to profile](../README.md)
