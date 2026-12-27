# Orin

**Orin listens to a club meeting and tells each person only the part they need to act on.**

Orin was built in 5 hours at the [Push to Prod Hackathon](https://push-to-prod.devfolio.co/overview) (April 2026) for SPSU, the Singapore Polytechnic Students' Union.

[![Slide deck](https://img.shields.io/badge/Slide%20deck-Canva-6C63FF?style=for-the-badge)](https://canva.link/kjmck7pmxtncip5)
[![Demo](https://img.shields.io/badge/Demo-Vercel-000000?style=for-the-badge&logo=vercel)](https://pushtoprodjava.vercel.app)

---

## The idea in one minute

Picture a school club planning a camp. Everyone sits in one meeting. Afterwards, everyone gets the same long page of notes.

But each person cares about different things:

| Who | What they want to know |
|---|---|
| **Secretary** | What must go in the official minutes, and who owns each job |
| **Organising Committee (OC)** | What to do this week, and what is stuck |
| **Chair / Vice-Chair (CC / VCC)** | What is urgent, and where they should step in |
| **Executive Committee (EXCO)** | Big risks across all events, and who has too much on their plate |

So people skim, miss things, and the secretary spends hours turning messy notes into minutes.

**Orin fixes this.** You give it the meeting. It writes four different short reports, one for each role, plus a first draft of the minutes.

---

## How it works

```mermaid
flowchart LR
    A["🎙️ Record live<br/>or upload audio"] --> T["Turn speech<br/>into text"]
    B["📄 Upload a PDF<br/>or paste notes"] --> X["Pull the text<br/>out"]
    T --> N["Meeting notes<br/>(plain text)"]
    X --> N
    N --> E["Find the jobs:<br/>who, what, by when,<br/>how urgent"]
    E --> P{{"5 AI helpers<br/>work at the same time"}}
    P --> S["Secretary report"]
    P --> O["OC report"]
    P --> C["CC / VCC report"]
    P --> X2["EXCO report"]
    P --> R["Risks + minutes draft"]
    S & O & C & X2 & R --> D[("Saved to<br/>the database")]
    D --> UI["Dashboard"]
```

In plain words:

1. **You give Orin the meeting.** Record it in the browser, upload an audio file, upload a PDF, or paste typed notes.
2. **Orin turns it into text.** Audio goes through a speech-to-text model. PDFs are read by an AI model.
3. **Orin finds the jobs.** One AI step reads the notes and makes a list of tasks. Each task has an owner, a deadline, an urgency score from 1 to 5, and a flag for "this is blocking something".
4. **Five helpers write at the same time.** Four write the role reports. The fifth spots risks and drafts the minutes. Running them side by side makes the wait much shorter than running them one after another.
5. **Everything is saved** so the team can come back to it.
6. **You can ask questions.** Type "What is blocking the Leadership Summit?" and Orin answers using the saved tasks.

---

## What Orin can spot

Orin flags four kinds of trouble so nobody has to dig for them:

| Warning | What it means |
|---|---|
| **Overloaded person** | One person owns urgent jobs in two or more events |
| **Unowned blocker** | Something is holding things up and nobody owns it |
| **Deadline risk** | An urgent job is due in 3 days or less and has not started |
| **Unresolved task** | An urgent job is still waiting with no update |

---

## What one meeting turns into

```mermaid
flowchart TD
    M["One meeting"] --> L["Task list<br/>(owner, deadline, urgency 1–5)"]
    M --> B["4 role reports"]
    M --> MD["Minutes draft<br/>(SPSU template)"]
    M --> W["Risk warnings"]
    L --> Q["Ask questions<br/>in plain English"]
```

---

## Under the hood

The app is one Next.js project. The pages and the server code live together.

```mermaid
flowchart TB
    subgraph Browser
        UI["Dashboard and event pages<br/>(React, Tailwind, shadcn/ui)"]
    end
    subgraph Server["Next.js API routes"]
        TR["/api/transcribe"]
        PT["/api/process-text"]
        MI["/api/minutes"]
        QU["/api/query"]
        EV["/api/events, /api/tasks"]
    end
    subgraph AI
        G["Groq Whisper<br/>(speech to text)"]
        CL["Claude Sonnet<br/>(reading and writing)"]
    end
    DB[("Supabase<br/>Postgres")]
    AU["Clerk<br/>(sign-in)"]

    UI --> TR --> G
    UI --> PT --> CL
    UI --> MI --> CL
    UI --> QU --> CL
    UI --> EV
    PT --> DB
    QU --> DB
    EV --> DB
    UI -.-> AU
```

A few choices worth knowing:

- **AI keys stay on the server.** The browser never talks to the AI models directly.
- **AI answers are checked before they are saved.** The task list and risk list must match a fixed shape (checked with [Zod](https://zod.dev)). If the AI returns something odd, it is rejected instead of breaking the database.
- **The five report helpers run in parallel** with `Promise.all`, after the task list is ready.

### Tech used

| Part | Tool |
|---|---|
| Website | Next.js 16, React 19, Tailwind CSS v4, shadcn/ui |
| Sign-in | Clerk |
| Database | Supabase (Postgres) |
| Speech to text | Groq, `whisper-large-v3-turbo` |
| Reading and writing | Anthropic Claude, `claude-sonnet-4-6` |
| Hosting | Vercel |

---

## Run it yourself

You need Node.js 20 or newer, and free accounts on Clerk, Supabase, Anthropic and Groq.

**1. Install**

```bash
npm install
```

**2. Add your keys**

Copy `.env.example` to `.env.local`, then fill in each value. Where to find them:

- [Clerk dashboard](https://dashboard.clerk.com): API Keys
- [Supabase dashboard](https://supabase.com/dashboard): Project Settings, then API Keys
- [Anthropic console](https://console.anthropic.com)
- [Groq console](https://console.groq.com)

**3. Set up the database**

In the Supabase SQL editor, run the files in `supabase/migrations/` in this order:

1. `initialsetup.sql` (tables, plus 3 sample SPSU events)
2. `003_events_update_policy.sql`
3. `004_indexes_and_seed_fix.sql`

**4. Start**

```bash
npm run dev
```

Open http://localhost:3000, sign in, and go to the dashboard.

### Try it with sample meetings

`data/demo/` has made-up SPSU meeting notes you can paste in, and `queries.txt` has questions to ask.

| File | What it shows |
|---|---|
| `notes-orientation-camp.txt` | A campsite booking that blocks the transport plan |
| `notes-freshmen-social.txt` | A venue not confirmed, and one person stretched across events |
| `notes-leadership-summit.txt` | An outside speaker who might drop out |

---

## Folder map

```
app/
  dashboard/              Overview of all events
  dashboard/events/[id]/  One event: tasks, reports, upload, questions
  api/                    Server routes (transcribe, process, minutes, query, events, tasks)
components/               UI pieces (recorder, upload, task table, report tabs, risk banner)
lib/
  claude.ts               All the Claude steps
  groq.ts                 Speech to text
  derive-risks.ts         Risk rules that run without AI
  types.ts                Shared data shapes
supabase/migrations/      Database setup
data/demo/                Sample meetings and questions
docs/                     Product notes, pitch deck, SPSU minutes templates
```

---

## Honest limits

This was built in one afternoon for a demo, so some things are simple on purpose:

- **One shared organisation.** Every event belongs to one demo group. There is no split between different clubs yet.
- **Not hardened for real users.** Server routes use an admin database key and only light checks. Every route needs a proper sign-in check before real use.
- **No automated tests.** The AI prompts were checked by hand on the sample meetings.
- **Speed depends on the AI services.** Long recordings take longer.

---

## Team

Built at Push to Prod 2026 by [@pufferfish3e](https://github.com/pufferfish3e), [@rudybrrr](https://github.com/rudybrrr) and [@Brayven-g](https://github.com/Brayven-g).
