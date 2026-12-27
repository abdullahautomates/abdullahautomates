<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header.svg" width="100%" alt="Abdullah Mustafa. I build AI systems that run real company work."></picture>

<p align="center">
  <a href="https://abdullahmustafa.site"><b>Portfolio</b></a> &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/abdullah-mustafa06/"><b>LinkedIn</b></a> &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:abdullah.mustafa.1106@gmail.com"><b>Email</b></a>
</p>

I've designed and built 20+ AI systems for sales, HR, content and operations teams. I'm studying Entrepreneurship and Computer Science (double major) at Southern Miss. Open to **Summer 2027 internship** in AI engineering, product or solutions. 

<br>

## Projects

Click a tile to jump to the details.

<p><a href="#n3os"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tile-n3os-dark.svg"><img src="assets/tile-n3os.svg" width="50%" alt="N3OS: a company brain. 87% on a 100-question exam, demo data"></picture></a><a href="#two-tower-recommender"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tile-recommender-dark.svg"><img src="assets/tile-recommender.svg" width="50%" alt="Two-tower recommender: 28% better than recommending what's popular"></picture></a><a href="#parklens"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tile-parklens-dark.svg"><img src="assets/tile-parklens.svg" width="50%" alt="ParkLens: a camera counts open spaces, then your class and permit pick one lot"></picture></a><a href="#quietfail"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tile-quietfail-dark.svg"><img src="assets/tile-quietfail.svg" width="50%" alt="quietfail: 298 hidden errors found in my own AI agent logs"></picture></a><a href="#approval-office"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tile-office-dark.svg"><img src="assets/tile-office.svg" width="100%" alt="Approval Office: a 3D office simulated in Python. Average wait falls from 3.2 to 0.05 days with earned trust and a backup"></picture></a><a href="#systems-ive-built-for-companies"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tile-video-dark.svg"><img src="assets/tile-video.svg" width="50%" alt="Cloned-voice video pipeline: a personal 30-minute video in 15 minutes"></picture></a><a href="#systems-ive-built-for-companies"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tile-hr-dark.svg"><img src="assets/tile-hr.svg" width="50%" alt="HR agent on WhatsApp: 85% less time on HR questions"></picture></a></p>

<br><br><br>

## N3OS

An AI company brain that brings knowledge, action and evaluation into one system. It learns how a company works, runs its procedures after a person approves, and tests itself before anything about it changes.

<a href="projects/n3os.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/n3os-architecture-dark.svg"><img src="assets/n3os-architecture.svg" width="100%" alt="N3OS architecture: ingestion, knowledge, action and evaluation"></picture></a>

<br>

**Email threads you can read at a glance.** Describe a conversation in plain words and N3OS finds it, then draws who answered whom, who pushed back and what was decided.

<a href="projects/n3os.md#email-threads-drawn"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/n3os-thread-dark.svg"><img src="assets/n3os-thread.svg" width="100%" alt="A flat inbox of five emails next to the same thread drawn as a coloured reply tree"></picture></a>

<br>

**A different view for each person.** Log in and N3OS tells you what happened since you were last there and what needs your action. What else they see, and what they can approve, depends on their level and role.

<a href="projects/n3os.md#who-sees-what"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/n3os-access-dark.svg"><img src="assets/n3os-access.svg" width="100%" alt="What members, managers, directors and the CEO can each see and do"></picture></a>

To test the exam, I fed N3OS a bad change to its own instructions. Its score fell from 100% to 0% and the change undid itself.

`Python` `FastAPI` `Postgres + pgvector` `Neo4j` `Next.js` `Claude` `Gemini` `372 unit tests`

**[Full architecture and engineering decisions →](projects/n3os.md)**

<br><br><br>

## Two-tower recommender

One network turns a person into 64 numbers, a second does the same for a video, and the closest matches are recommended. It beats popularity by 28% and is level with a strong counting baseline.

<a href="https://github.com/abdullahautomates/kuairec-two-tower"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/recommender-results-dark.svg"><img src="assets/recommender-results.svg" width="100%" alt="recall@10 by method: random 0.233, popularity 0.248, similar users 0.316, two-tower with mixed training and logQ 0.317"></picture></a>

An early version scored 0.887 and I threw it out: its label was rewarding short videos, and a rule with no learning at all scored 0.897.

`PyTorch` `pandas` `NumPy` `logQ correction` `hard negatives`

**[Code, experiments and results →](https://github.com/abdullahautomates/kuairec-two-tower)**

<br><br><br>

## ParkLens

A vision model watches a campus lot and decides, frame by frame, which spaces are open. ParkLens then matches a student's class and permit to one lot and opens directions. You can also ask it by voice.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/parklens-timeline-dark.svg"><img src="assets/parklens-timeline.svg" width="100%" alt="Timeline of seven parking spaces over 34 seconds. At 7 seconds a space opens and the count goes from 1 to 2."></picture>

Three of us built it at Southern Miss's Hatchathon. It runs on recorded campus footage.

`Python` `YOLO` `OpenCV` `Flask` `ElevenLabs` `Google Maps`

**[Code, architecture and how it decides →](https://github.com/abdullahautomates/parklens)**

<br><br><br>

## quietfail

AI coding agents run commands that fail, get told they worked, and carry on. quietfail catches what they miss: it scanned 787 MB of my own agent logs in about a second and found 298 hidden errors. It also replays sessions, spots repeated steps, and flags claims the log doesn't support, such as "tests pass" when no test ran.

<a href="https://github.com/abdullahautomates/quietfail"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/quietfail-results-dark.svg"><img src="assets/quietfail-results.svg" width="100%" alt="7,701 commands reported as fine, 302 flagged, 298 real errors, 23 clearly mattered. 20 of those 23 came from one zsh habit."></picture></a>

Of the 23 failures that clearly mattered, 20 had one cause: a `*` that matched no file made zsh cancel the whole search, so the agent decided there was nothing to find. One pair of quotes often fixes it.

`Rust` `rayon` `clap` `regex` `5x faster than Python` `21 tests`

**[Code, results and how it was checked →](https://github.com/abdullahautomates/quietfail)**

<br><br><br>

## Approval Office

One manager can review 10 requests a day, the team sends 9, and the pile still grows. I simulated an office of 24 people to find out why and tried different approval rules on it. A full working year plays back in 3D.

<a href="https://github.com/abdullahautomates/approval-office"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/office-results-dark.svg"><img src="assets/office-results.svg" width="100%" alt="Average wait and mistakes missed per year for five approval rules. Earned trust plus a backup: 0.05 days and 0.5 mistakes"></picture></a>

Each type of request, such as meals or software, starts with the manager and gets an instant yes once its record is clean. It loses it again if the record gets worse.

`Python` `Mesa` `Three.js` `36 tests`

**[Code, results and where it breaks →](https://github.com/abdullahautomates/approval-office)**

<br><br><br>

## Systems I've built for companies

| System | What I built | Result |
| :--- | :--- | :--- |
| Axiom Strat Capital, video | The CEO's cloned voice, a script written for each lead, and a rendered 30-minute sales video | 15 minutes per video, 98% less production time |
| ARD Global, HR | A WhatsApp agent for policy, leave and attendance in English, Urdu and Punjabi, by text or voice note | 85% less time on HR questions |
| Fasset, sales | Lead research, custom pitch decks, reply and call analysis, NDAs and follow-ups in one pipeline | 90% less manual sales work, 3x pipeline capacity |
| crypto.pk, content | A 6 AM pipeline that researches, writes and checks a day of articles for one-click publishing | 95% less production time |

**[Pipeline diagrams for each one →](projects/production-systems.md)**

<br><br><br>

## Stack

| | |
| :--- | :--- |
| Languages | Python, SQL, Rust |
| AI | Claude, Gemini, OpenAI API, RAG, knowledge graphs, evals, ElevenLabs |
| Data | Postgres, pgvector, Neo4j, Supabase, PyTorch, pandas |
| Automation | n8n, Make, Zapier, WhatsApp Business API, Slack, Airtable, GoHighLevel, FFmpeg |

From Lahore, now in Hattiesburg, Mississippi. I speak English, Urdu and Punjabi.
