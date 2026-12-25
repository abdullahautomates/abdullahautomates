# Systems I've built for companies

Pipelines I designed and built for companies between 2025 and 2026. The code is private. Each diagram follows the public write-up on [my portfolio](https://abdullahmustafa.site).

**Contents:** [Axiom Strat Capital](#axiom-strat-capital-a-personal-30-minute-video-for-every-lead) · [ARD Global](#ard-global-hr-over-whatsapp-in-three-languages) · [Fasset](#fasset-the-sales-pipeline-from-form-to-nda) · [crypto.pk](#cryptopk-and-ethereumpk-a-days-content-before-the-team-wakes-up) · [R-Space](#r-space-reporting-that-checks-the-work)

## Axiom Strat Capital: a personal 30-minute video for every lead

The CEO recorded a custom 30-minute sales video for every lead by hand, for a $79,000 product. I cloned his voice and automated the whole video.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
flowchart LR
    F["Intake form"] --> S["Script written<br/>for this lead"]
    S --> V["CEO's cloned voice<br/>(ElevenLabs)"]
    V --> X["FFmpeg stitches custom<br/>and evergreen segments"]
    E["Evergreen segments"] --> X
    X --> R["30-minute video"]
    R --> I["Lead's inbox"]
    classDef key fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    class V,X key
```

15 minutes from form to inbox, 98% less production time, and no camera hours per lead.

[Full write-up](https://abdullahmustafa.site/axiom-case-study.html)

## ARD Global: HR over WhatsApp in three languages

Hundreds of employees ask about policy, request leave and hear about attendance in an app they already have. The agent takes text and voice notes in Urdu, English and Punjabi.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
flowchart TD
    W["WhatsApp text or voice note<br/>Urdu, English, Punjabi"] --> I{"What do they need?"}
    I -->|Policy| P["Search the HR code"]
    P --> PM{"Policy found?"}
    PM -->|yes| PA["Answer in their language"]
    PM -->|no| ES["Escalate to a person"]
    I -->|Leave| B["Check leave balance"]
    B --> MA{"Manager approves<br/>by email"}
    MA --> LN["Employee is told"]
    I -->|Emergency leave| ES
    I -->|Meeting with HR| BK["Book it, send reminders"]
    FP["Fingerprint machines"] --> AT["Attendance sync"]
    AT --> LT{"More than 5<br/>minutes late?"}
    LT -->|yes| NT["WhatsApp notice with<br/>this month's count"]
    classDef key fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    class I,MA,ES key
```

85% less time spent on HR questions, 70% less on leave requests.

[Full write-up](https://abdullahmustafa.site/ard-global-case-study.html)

## Fasset: the sales pipeline from form to NDA

Fasset is a neobank and Pakistan's most recent unicorn. The pipeline researches each lead, builds their pitch deck, reads their replies, scores the call and sends the NDA. A lead who goes cold at any point drops back into follow-up.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
flowchart TD
    F["Form submitted"] --> E["First email"]
    F --> R["Deep web research<br/>on the lead's company"]
    E --> I["Intent classification"]
    R --> I
    I --> D["Custom pitch deck"]
    D --> W{"Reply?"}
    W -->|positive| C["Discovery call link"]
    W -->|negative or none| U["Follow-up sequence"]
    U --> W
    C --> T["Call transcript analysis"]
    T -->|positive| N["NDA through DocuSign"]
    T -->|not yet| CU["Custom follow-up sequence"]
    CRM[("CRM: roles, round-robin assignment,<br/>live activity, human checklists")]
    I -.-> CRM
    W -.-> CRM
    T -.-> CRM
    classDef key fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    class I,W,T key
```

90% less manual sales work and 3x the pipeline capacity.

[Full write-up](https://abdullahmustafa.site/fasset-case-study.html)

## crypto.pk and ethereum.pk: a day's content before the team wakes up

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
flowchart LR
    CR["6 AM cron"] --> SC["Scrape web<br/>and Twitter"]
    SC --> SE["Sentiment and<br/>compilation"]
    SE --> WR["AI draft"]
    WR --> OP["SEO pass: intent, headings,<br/>density, meta, FAQ schema,<br/>links, readability"]
    OP --> TH{"Score high<br/>enough?"}
    TH -->|yes| DB[("Database")]
    DB --> HU{"Person clicks<br/>publish"}
    HU --> LI["Live"]
    classDef key fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    class TH,HU key
```

95% less production time, an average SEO score above 85, and no missed days.

[Full write-up](https://abdullahmustafa.site/crypto-case-study.html)

## R-Space: reporting that checks the work

A coworking space where 25 staff close their tasks with one click. When a photo can prove the task, an AI model looks at it before the task counts as done.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
flowchart LR
    T["Employee marks<br/>task complete"] --> Q{"Can a photo<br/>prove it?"}
    Q -->|yes| P["Photo attached"] --> A{"AI verification"}
    A -->|passes| D["Done, with a note"]
    Q -->|no| D
    D --> L[("Timestamped log")]
    L --> R["Daily report to the CEO"]
    L --> S["Daily, weekly, monthly and<br/>quarterly statistics"]
    classDef key fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    class A,R key
```

The CEO can see what got done whether or not she's in the building.

[Back to profile](../README.md)
