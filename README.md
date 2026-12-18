# µLearn SCET · Orientation

**One QR code. Twenty animal teams. A puzzle spread across hundreds of phones.**

Designed for roughly 550 students, the game gives each person a reason to find someone they have never met. No leaderboard, no app install.

```mermaid
flowchart LR
    A[Scan a shared QR] --> B[Find your team]
    B --> C[Recreate a meme]
    C --> D[Match a Manglish question and answer]
    D --> E[Assemble the phone puzzle]
```

## What each person sees

| Screen | During the event |
| --- | --- |
| Participant | Join an animal team, find its physical zone, then pair up to reveal a puzzle tile. |
| Volunteer | Check in assigned students and capture meme recreations for the projector. |
| Projector | Show the photo stream and group progress as answers arrive. |
| Host | Advance phases, manage timing and recover interrupted sessions. |

The React/Vite client and Hono server run as one service. Server-sent events deliver live updates. SQLite stores event state; uploaded media lives on a persistent filesystem.

[Game design](docs/GAME_SPEC.md) · [Technical architecture](docs/TECHNICAL_ARCHITECTURE.md) · [Event-day runbook](docs/OPERATIONS_RUNBOOK.md) · [Acceptance report](docs/ACCEPTANCE_REPORT.md)

## Local development

Node 22.12+ and pnpm 11.9 are required (Node 24 is used by the production image).

```bash
corepack enable
pnpm install
pnpm dev
```

Vite can be run separately on port 5173 with `pnpm dev:client`; it proxies the API
to the server on port 3000.

Useful checks:

```bash
pnpm content:validate
pnpm test
pnpm lint
pnpm build
pnpm simulate:550
```

The safe demo reset deliberately refuses to run unless `DEMO_MODE=1` and
`NODE_ENV` is not `production`.

## Preparing an event

Start with the [content guide](docs/CONTENT_AND_ASSETS.md). Use placeholders for rehearsals and keep original volunteer photos out of the public repository. The [setup guide](docs/event-setup.md) covers content generation, environment settings and deployment. See the [deployment plan](docs/DEPLOYMENT.md) for the underlying assumptions.
