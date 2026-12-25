# ParkLens

Where can I park, with my permit, to get to this class? ParkLens answers with one lot and opens directions.

**[See the code and full architecture →](https://github.com/abdullahautomates/parklens)**

Built by Abdullah Mustafa, Eshal Nadeem and Anushuya Poudel at the University of Southern Mississippi's Hatchathon, November 2026.

## Why we built it

We asked 78 students who drive to campus. 67 of them (86%) called parking a huge problem. An open space only helps if your permit works there and you can still reach class, so counting cars alone wasn't enough.

## How it decides

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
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
    classDef key fill:#1f6b4f,stroke:#1f6b4f,color:#ffffff
    class D,O key
```

## The demo

A car pulls out of a space in the lot in front of Thad Cochran. The open count goes from 1 to 2 with nobody touching anything.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eef1ec","primaryTextColor":"#1c2320","primaryBorderColor":"#9aa59f","secondaryColor":"#e3e8e1","tertiaryColor":"#e3e8e1","lineColor":"#7f8b85","textColor":"#75817a","nodeTextColor":"#1c2320","mainBkg":"#eef1ec","nodeBorder":"#9aa59f","clusterBkg":"#7f8b851f","clusterBorder":"#7f8b8566","titleColor":"#75817a","edgeLabelBackground":"#e3e8e1","actorBkg":"#eef1ec","actorBorder":"#9aa59f","actorTextColor":"#1c2320","actorLineColor":"#7f8b85","signalColor":"#7f8b85","signalTextColor":"#75817a","labelBoxBkgColor":"#eef1ec","labelBoxBorderColor":"#9aa59f","labelTextColor":"#1c2320","loopTextColor":"#75817a","noteBkgColor":"#fbe3d9","noteBorderColor":"#cf4a1d","noteTextColor":"#1c2320","sequenceNumberColor":"#ffffff","transitionColor":"#7f8b85","transitionLabelColor":"#1c2320","stateLabelColor":"#1c2320","stateBkg":"#eef1ec"}}}%%
sequenceDiagram
    participant S as Student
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
