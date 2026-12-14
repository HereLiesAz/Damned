## Workflow outcomes and events

Before polling GitHub, read what the repo already records.

- **Where to look:** `.github/workflows/README.md` has a table with one outcome badge per workflow (Execution: Central or Local). Each badge URL on `workflows.hereliesaz.workers.dev` returns the latest outcome. Append `&view=run` for the run itself.
- **Logs:** per-run `outcome.json` and `logs.zip` live on the `workflow-outcomes` branch under `runs/<run-id>/<attempt>/`. Fetch the branch and read them before guessing why a run failed. Central hand-off runs are trackers, not execution.
- **Hooking in:** do not poll or sleep. Subscribe to the PR (`subscribe_pr_activity`). CI results, reviews and comments arrive as events. When nothing is left to do, end your turn. An event wakes you.
- **Bots:** summaries and "review unavailable" notices are information, not tasks. Act only on a finding you have verified.
- **Honesty:** if you could not run a check, say so. A pending check is not a passing one.

# Visual Style Guidelines

When generating visual media (images, icons, UI assets), always adhere to the following aesthetic:

- **Palette**: Strictly monochromatic (grayscale or single-tone focus).
- **Composition**: Minimalistic but emotionally charged. Avoid clutter.
- **Lighting**: Dark, dramatic, high-contrast (low-key lighting).
- **Tone**: Powerful irony, poetic justice, and a sense of "humor born of tragedy and utter despair."
- **Connection**: Aim to make the viewer feel like they share an inside joke born of deeply emotional pain shared with the creator.

# Application Context
This application is a Cyber Threat Intelligence (CTI) dashboard with dual modes:
1. **Defensive Mode**: Analyzing malicious payloads and IOCs.
2. **Offensive Mode**: Simulating cyber campaigns and payload delivery.

Visuals should reflect the cold, clinical nature of high-stakes digital warfare tempered by the creator's philosophical despair.
