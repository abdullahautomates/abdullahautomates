# ParkLens

Where can I park, with my permit, to get to this class? ParkLens answers with one lot and opens directions.

**[See the code and full architecture →](https://github.com/abdullahautomates/parklens)**

Built by Abdullah Mustafa, Eshal Nadeem and Anushuya Poudel at the University of Southern Mississippi's Hatchathon, November 2026.

## Why we built it

We asked 78 students who drive to campus. 67 of them (86%) called parking a huge problem. An open space only helps if your permit works there and you can still reach class, so counting cars alone wasn't enough.

## How it decides

```mermaid
flowchart LR
    subgraph See["What the camera sees"]
        V["Recorded lot footage"] --> M["Vision model"]
        M --> S["Each space:<br/>open or taken"]
        S --> C["Open count,<br/>updated as cars move"]
    end
    subgraph Know["What the student needs"]
        N["Next class"]
        P["Permit"] --> L["Lots this permit allows"]
    end
    A["Typed or spoken question<br/>(voice by ElevenLabs)"] --> D
    C --> D{"Match class,<br/>permit and space"}
    N --> D
    L --> D
    D --> O["One lot"]
    O --> G["Google Maps directions"]
    classDef key fill:#18233e,stroke:#6fe5ab,color:#f2f5ff
    class D,O key
```

## The demo

A car pulls out of a space in the lot in front of Thad Cochran. The open count goes from 1 to 2 with nobody touching anything.

```mermaid
sequenceDiagram
    actor S as Student
    participant P as ParkLens
    participant C as Lot counts
    participant G as Google Maps
    S->>P: "Hey ParkLens, where should I park?"
    P->>P: Find the next class
    P->>P: Keep only lots the permit allows
    P->>C: Which of these has space?
    C-->>P: Open spaces per lot
    P-->>S: One lot
    S->>G: Open directions
```

## The pilot we pitched

One lot at Southern Miss, measured on three things: how accurate the open-space count is, how long students search for parking, and how fresh the camera readings are. The plan is to process footage on the university's own servers.

## Scope

The count for the Thad Cochran lot comes from recorded campus footage and covers seven marked spaces. Counts for the other lots are simulated. Live cameras are the next step.

[Back to profile](../README.md)
