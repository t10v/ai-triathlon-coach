# Setup

These steps assume Ubuntu 24.04 and a normal, non-root user. The original runs on a VM with 4 cores and 4 GB of RAM.

You need a Claude account that can use Claude Code and Remote Control, an Intervals.icu account, and a Garmin Connect account.

## 1. Connect Garmin to Intervals.icu

In Intervals.icu settings, connect Garmin and turn on:

- downloading activities
- downloading wellness data (sleep, HRV, resting heart rate, steps)
- uploading planned workouts

Set your FTP, threshold heart rate and pace zones there too. Every workout target depends on them.

## 2. Install the tools on the VM

```bash
curl -fsSL https://claude.ai/install.sh | bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

`uv` provides `uvx`, which runs the community Intervals.icu connector.

## 3. Create the project

From the root of this repo:

```bash
mkdir -p ~/mycoach
cp -r templates/project/. ~/mycoach/
```

## 4. Connect Intervals.icu

There are two options.

**Official connector.** See <https://www.intervals.icu/connector/>. It is maintained by Intervals.icu and needs a Supporter subscription. Its tool names may differ from the ones here, so update the `mcp__intervals-icu` entry in `.claude/settings.json` to match.

**Community server.** This is what the original setup uses: [`intervals-icu-mcp`](https://github.com/hhopke/intervals-icu-mcp). It works with a free account and an API key. **It is retired and gets no more security fixes**, so weigh that before choosing it.

Create an API key in Intervals.icu under Settings > Developer, then run:

```bash
read -rsp "API key: " ICU_KEY; echo
claude mcp add intervals-icu --scope user \
  --env INTERVALS_ICU_API_KEY="$ICU_KEY" \
  --env INTERVALS_ICU_ATHLETE_ID=i123456 \
  -- uvx intervals-icu-mcp@5.10.0
unset ICU_KEY
```

Reading the key this way keeps it out of your shell history. Claude Code stores it in `~/.claude.json`. Never commit or share that file.

## 5. Sign in and test

```bash
cd ~/mycoach
claude
```

Sign in, trust the folder, and run `/mcp` to check the connection. Then ask: *"Show me my last 7 days of training."*

## 6. Keep it running

From the root of this repo:

```bash
mkdir -p ~/.config/systemd/user
cp templates/systemd/coach.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now coach
sudo loginctl enable-linger "$USER"
```

The last line lets the service run while you are logged out and start again after a reboot. Check it with:

```bash
systemctl --user status coach
```

"Coach" should now appear in the Claude app, so you can message it from your phone.

## 7. Introduce yourself

Send this as your first message:

> You're my endurance coach. Interview me one question at a time about my goal race, weekly hours, fixed commitments, equipment, injury history and time zone. Save what you learn to memory. Then review my last 90 days in Intervals.icu and tell me what you see before planning anything.

The files in `templates/memory/` show the kind of notes this should produce. You don't need to copy them.
