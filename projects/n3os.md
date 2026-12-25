# N3OS

A company brain that brings knowledge, action and evaluation into one system. It learns how a company works, runs its procedures, and tests itself before anything about it changes.

I designed it and led development. It was built in July 2026 as a proof of concept on a fictional company's data, and tested with World Wide Waves, a go-to-market agency. The source is private, so this page covers how it works.

![N3OS architecture](../assets/n3os-architecture.svg)

**Contents:** [Results](#results) · [Knowledge](#1-knowledge) · [Action](#2-action) · [Evaluation](#3-evaluation) · [Engineering decisions](#engineering-decisions) · [Security](#security) · [Stack](#stack) · [Scope](#scope)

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

## 1. Knowledge

Gmail and Slack push new messages in through a signed webhook. Notion and Google Drive sync on demand, and people can upload files, including scanned PDFs with tables. Everything lands in two stores: Postgres with pgvector for meaning, and a Neo4j graph for who owns, approves and replaced what.

One cheap model call then picks the retrieval path and how wide to search.

```mermaid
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
    classDef key fill:#241f14,stroke:#c6aa70,color:#f6eedd
    class C,W,O key
```

## 2. Action

N3OS finds procedures (SOPs) in the company's documents and turns each one into a skill: a trigger, ordered steps, a role for each step, and who has to approve. When an event comes in, it matches the event to a skill, or to nothing. Most events should match nothing.

```mermaid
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

## 3. Evaluation

N3OS writes its own exam from the company's documents and checks each supporting quote word for word against its source. When someone with authority flags a wrong answer, it drafts a fix to its own prompt. That fix has to get past a person and then the exam.

```mermaid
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
    classDef key fill:#241f14,stroke:#c6aa70,color:#f6eedd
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
