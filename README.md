# AI triathlon coach

A blueprint for running Claude Code as a personal endurance coach. It lives on a small VM, reads your training from Intervals.icu, and puts workouts on your Garmin. You talk to it from your phone.

This repo has setup files, templates and lessons learned. It contains no personal training data.

## How it works

```mermaid
flowchart LR
    Phone["Claude app"] <-->|Remote Control| Coach["Claude Code on a VM"]
    Coach <-->|MCP connector| ICU["Intervals.icu"]
    ICU -->|planned workouts| Garmin["Garmin Connect"]
    Garmin -->|activities, sleep, HRV| ICU
    Garmin <--> Devices["Watch and bike computer"]
```

- **Claude Code** is the coach. A systemd service keeps it running.
- **Intervals.icu** holds the calendar, workouts and fitness data.
- **Garmin** records the training and shows each workout step.
- **Claude's memory** keeps goals, constraints and injury history between chats. It stays on the VM.

There is no custom app or Garmin code. Intervals.icu handles the Garmin sync.

## What you can ask

- "I rested yesterday. Can I have a more exciting ride today?"
- "My calf is sore. Should I still run?"
- "I missed yesterday. Move the run to today."
- "It's freezing. Can I do this on a treadmill?"
- "How did that workout go?"

The coach checks your recent training and recovery, answers, and updates the calendar when the plan changes.

## Get started

1. Follow [docs/setup.md](docs/setup.md).
2. Send the first message at the end of that guide.
3. Read [docs/coaching-playbook.md](docs/coaching-playbook.md) for the rules and common problems.

## What's here

| Path | Purpose |
|---|---|
| `docs/setup.md` | VM, connector and Garmin setup |
| `docs/coaching-playbook.md` | Coaching rules, workout format and lessons learned |
| `templates/project/` | `CLAUDE.md` and permission settings |
| `templates/systemd/` | Service that keeps the coach running |
| `templates/memory/` | Blank examples of the coach's notes |

## Privacy and safety

- Keep your real coach folder and Claude's memory out of public repos. They will hold health and location details.
- Never commit your Intervals.icu API key or `~/.claude.json`.
- The included settings let the coach change your Intervals.icu calendar without asking each time. Remove `mcp__intervals-icu` from the `allow` list if you want to approve each action.
- The `deny` list reduces risk, but it is not a sandbox. Run the coach as its own user without `sudo`, on a VM that holds nothing else important.

This is not medical advice. AI can be wrong, so use your own judgment and see a professional about pain, illness or injury.

This is a personal project, not affiliated with Anthropic, Garmin or Intervals.icu.

## License

MIT. See [LICENSE](LICENSE).
