<div align="center">
  <img src="assets/header.svg" width="100%" alt="Abdullah Mustafa. I build AI systems that run real company work. Agents, knowledge graphs, evaluation, automation." />
  <p>
    <a href="https://abdullahmustafa.site">Portfolio</a> &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/abdullah-mustafa06/">LinkedIn</a> &nbsp;·&nbsp;
    <a href="mailto:abdullah.mustafa.1106@gmail.com">Email</a>
  </p>
</div>

I've designed and built 20+ AI systems for sales, HR, content and operations teams: agents that work inside WhatsApp, video pipelines that run on a cloned voice, and a company brain that has to pass an exam before it can change itself. I study Entrepreneurship and Computer Science (double major) at the University of Southern Mississippi.

Looking for a Summer 2027 internship in AI engineering, product or solutions. Available May 15 to August 24, 2027.

## N3OS: a company brain

N3OS brings knowledge, action and evaluation into one system. It learns how a company works, runs its procedures after a person approves, and tests itself before anything about it changes.

<a href="projects/n3os.md"><img src="assets/n3os-architecture.svg" width="100%" alt="N3OS architecture in three connected layers: knowledge, action and evaluation" /></a>

| Measured on demo data | Result |
| :--- | :--- |
| Correct answers, 100-question exam | 87%, up from 72% on the first run |
| Events matched to the right procedure, or to none | 15 of 15 |
| Onboarding procedure, run end to end | 14 steps, 2 human approvals, about $0.11 in model calls |
| Unit tests | 372 passing |

To test the exam, I fed N3OS a bad change to its own instructions. Its score fell from 100% to 0% and the change undid itself.

`Python` `FastAPI` `Postgres + pgvector` `Neo4j` `Next.js` `Claude` `Gemini`

**[Architecture, diagrams and engineering decisions](projects/n3os.md)**

## Two-tower video recommender

A retrieval model in plain PyTorch, trained on 12.5M watch records from a short-video app. One network turns a person into 64 numbers, a second does the same for a video, and the closest matches are recommended.

<a href="https://github.com/abdullahautomates/kuairec-two-tower"><img src="assets/recommender-results.svg" width="100%" alt="recall@10 by method: random 0.233, popularity 0.248, similar users 0.316, two-tower with mixed training and logQ 0.317" /></a>

It beats popularity by 28% and is level with a strong counting baseline. An early version scored 0.887 and I threw it out: its label was rewarding short videos, and a rule with no learning at all scored 0.897.

`PyTorch` `pandas` `NumPy` `logQ correction` `hard negatives`

**[Code, experiments and results](https://github.com/abdullahautomates/kuairec-two-tower)**

## ParkLens

Computer vision counts the open spaces in a campus lot, then ParkLens matches a student's class and permit to one lot and opens directions. Three of us built it at Southern Miss's Hatchathon after asking 78 student drivers about parking (67 called it a huge problem). It runs on recorded campus footage, and you can ask it where to park by voice.

`Python` `Computer vision` `ElevenLabs` `Google Maps`

**[How it decides](projects/parklens.md)**

## AI agent monitor

A Rust program that reads the session logs AI coding agents leave behind. It replays a session as a timeline, groups failures by tool and cause, finds repeated work, and flags claims the log doesn't support, such as "tests pass" when no test ran.

`Rust` `CLI`

## Systems I've built for companies

| System | What I built | Result |
| :--- | :--- | :--- |
| Axiom Strat Capital, video | The CEO's cloned voice, a script written for each lead, and a rendered 30-minute sales video | 15 minutes per video, 98% less production time |
| ARD Global, HR | A WhatsApp agent for policy, leave and attendance in English, Urdu and Punjabi, by text or voice note | 85% less time on HR questions |
| Fasset, sales | Lead research, custom pitch decks, reply and call analysis, NDAs and follow-ups in one pipeline | 90% less manual sales work, 3x pipeline capacity |
| crypto.pk, content | A 6 AM pipeline that researches, writes and checks a day of articles for one-click publishing | 95% less production time |

**[Pipeline diagrams for each one](projects/production-systems.md)**

## Stack

| | |
| :--- | :--- |
| Languages | Python, SQL, Rust |
| AI | Claude, Gemini, OpenAI API, RAG, knowledge graphs, evals, ElevenLabs |
| Data | Postgres, pgvector, Neo4j, Supabase, PyTorch, pandas |
| Automation | n8n, Make, Zapier, WhatsApp Business API, Slack, Airtable, GoHighLevel, FFmpeg |

From Lahore, now in Hattiesburg, Mississippi. I speak English, Urdu and Punjabi.
