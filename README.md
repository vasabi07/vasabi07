# Vasanthan Arutselvan

I build AI agents and measure how well they work. Based in Chennai, looking for a full-time AI engineering role.

**[Portfolio](https://portfolio-vasanthans-projects.vercel.app)** · [LinkedIn](https://www.linkedin.com/in/vasanthan-arutselvan) · [Email](mailto:vasanthan.prof@gmail.com)

## VOXAM: an AI exam platform

I've built it alone since August 2025. [Code](https://github.com/vasabi07/voxam-platform) · [Architecture](https://github.com/vasabi07/voxam-platform/blob/main/docs/ARCHITECTURE.md)

- **[Voice examiner](https://portfolio-vasanthans-projects.vercel.app/work/exam)**: listens to a spoken answer, asks why, and never gives the answer away. Plain code decides when it may move on. About ten lawyers beta tested the law-entrance version. The median wait for a reply went from 4.5 s to 3.2 s in simulated exams.
- **[Document chat](https://portfolio-vasanthans-projects.vercel.app/work/chat)**: answers from a student's own files and links each source. It got 142 of 145 answerable test questions right.
- **[Daily news pipeline](https://portfolio-vasanthans-projects.vercel.app/work/gk)**: turned the day's news into study cards and posted them to Instagram.

The app is paused to save cost. The portfolio has recorded runs.

## Matter agent: legal drafting (in progress)

Reads a lawyer's case files, drafts a reply to a legal notice, and checks each claim against the files before a lawyer sees it. The code is private. [Case study](https://portfolio-vasanthans-projects.vercel.app/work/matter-agent)

## How I work

- I write down each decision with the options I tried: [decision records](https://github.com/vasabi07/voxam-platform/tree/main/docs/decisions)
- I test agents on fixed question sets and simulated students: [evals](https://github.com/vasabi07/voxam-platform/tree/main/python/evals)
- I keep a history of what broke and what fixed it: [how each agent changed](https://github.com/vasabi07/voxam-platform/tree/main/docs/evolution)

**Tools:** Python, TypeScript, LangGraph, FastAPI, LiveKit, Deepgram, Neo4j, Postgres, Redis, Next.js, Docker
