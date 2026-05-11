# marcuss-portafolio

Marcus's personal portfolio — built end-to-end by a LangGraph-orchestrated agent pipeline.

See issues for the build-out plan.

---

## Stack

- Next.js (App Router, TypeScript)
- Tailwind CSS
- Built incrementally by a LangGraph-orchestrated Claude agent pipeline (see issue #1 epic)

## Development

```bash
npm install
npm run dev
```

Open <http://localhost:3000>.

## CI

`.github/workflows/ci.yml` runs build + lint + typecheck on every PR and push to main. **There are no agent-trigger workflows in this repo** — the LangGraph orchestrator (running in `marcuss/war-room` → `apps/langgraph-pipeline`) reacts to GitHub webhook events and dispatches the developer + reviewer agents directly.
