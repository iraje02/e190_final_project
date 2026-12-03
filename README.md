# CheckFirst

CheckFirst is a phone-friendly web page that helps older adults check whether a text or email is a scam, and practice spotting scams safely. You don't give it access to your inbox or phone. You just paste in the message.

**Live site:** https://e190finalproject-production.up.railway.app
**Project site:** https://iraje02.github.io/checkfirst-site

Built for ENGR 190BO (Fall 2026) at Harvey Mudd College by Ishita Raje. Class taught by Prof Brake and Prof Tsai.

## What it does

- **Is this a scam?** Paste a message and tap **Check this message**. CheckFirst gives one of three answers: **Likely scam**, **Be careful**, or **No warning signs found**. It also gives 2–3 reasons in plain words and one safe next step. It never says a message is "safe."
- **Practice.** Read a practice message and answer "Scam" or "Not a scam." CheckFirst then shows the warning signs you caught or missed. A round is 5 messages, drawn from a bank of 48 that I wrote (26 scams, 22 real). They cover common elder-fraud types and use made-up brands and phone numbers.
- **No accounts.** The first time someone visits, the server makes a short random device code and the phone saves it. Their last check and practice progress go with that code.
- **Privacy.** The text of a checked message is never stored. Only the time, the warning level, a short topic (like "Text about a package") and token counts are saved.
- **Easy to read.** Large text, high contrast, and a text-size slider, all designed for phone width first. A "How do I copy a message?" drop-down walks you through copying a text message or an email.

## How a check works

1. The server finds every link in the message.
2. It follows each link to see where it really goes. It only asks for headers, and it allows at most 5 redirects and 5 seconds per link. It never visits private or local addresses.
3. It sends both the written link and where the link ends up to **Google Safe Browsing**. If either one is flagged, the answer is always **Likely scam**.
4. It sends the message and the link results to an LLM (Claude Haiku 4.5, through Glassroom with the OpenAI SDK). The model returns the level, the reasons, and the next step.
5. If the link check or the model fails, the page says so in plain words. A failed link check never counts as clean.

[CONTRACT.md](CONTRACT.md) has the full rules for what the app must and must not do.

## Stack

- **Backend:** FastAPI and SQLModel, all in `src/main.py`
- **Frontend:** plain HTML, CSS and JavaScript in `src/web/` (no framework, no build step), served by the same app
- **Database:** SQLite locally (`checkfirst.db`), Postgres on Railway (from `DATABASE_URL`). Tables are made with `create_all`.
- **Deployment:** the `Dockerfile` at the repo root, running on Railway with Railway's Postgres
- **APIs:** Google Safe Browsing (link checks) and an LLM through Glassroom

## Running it locally

You need Python 3.12 and two API keys.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Put the keys in your environment, never in code or git. `.env` is already in `.gitignore`:

```bash
export GLASSROOM_API_KEY=...        # LLM access through Glassroom
export SAFE_BROWSING_API_KEY=...    # Google Safe Browsing
# DATABASE_URL is optional; without it the app uses sqlite:///checkfirst.db
```

Start the server and open http://localhost:8000:

```bash
uvicorn src.main:app --port 8000
```

Or with Docker:

```bash
docker build -t checkfirst .
docker run -p 8000:8000 -e GLASSROOM_API_KEY -e SAFE_BROWSING_API_KEY checkfirst
```

## API

| Route | What it does |
|---|---|
| `GET /` | The web page |
| `GET /health` | Health check (`{"ok": true}`) |
| `POST /api/devices` | Make a new device code |
| `POST /api/check` | Check a pasted message (`{"message": ..., "code": ...}`) |
| `GET /api/checks/last?code=` | The device's last check, for the home screen |
| `GET /api/practice/next?exclude=` | A practice message not already seen this round |
| `POST /api/practice/answer` | Mark a practice answer and explain the signs |
| `GET /api/progress?code=` | Practice progress and the most-missed warning sign |

## Testing scam detection

The `tests/` folder holds the test sets:

- `tests/checkfirst_test_set.csv` has 40 messages (17 scams, 15 real, 8 ads): messages from the Mendeley SMS Phishing Dataset (Mishra & Soni, 2022), plus real messages from my mom and me. Ads are scored on their own.
- `tests/practice_crosscheck.csv` has 13 practice messages where CheckFirst's answer might disagree with the practice answer key.

To run them, start the server (`uvicorn src.main:app --port 8000`), then ask Claude Code to **"use the scam-tester subagent"**. Ask for the **practice cross-check** to run the second set. Each message is checked 3 times. Reports go to `tests/results/`.

The tester reports three numbers:
- **Dangerous misses:** scams answered "No warning signs found"
- **False alarms:** real messages or ads answered "Likely scam"
- **Unneeded worry:** real messages answered "Be careful"

The Glassroom key has a $1 limit per 5 hours, shared with the live site. A full run uses about a quarter of that. A 503 from `/api/check` usually means the limit was hit, not a bug. See [CLAUDE.md](CLAUDE.md) for the smaller set to use while iterating.

## Built with Claude Code

- [CLAUDE.md](CLAUDE.md): the stack, rules, and mistakes to avoid that Claude Code follows
- [.claude/agents/scam-tester.md](.claude/agents/scam-tester.md): the subagent that runs the test sets. It only measures and is never allowed to edit code to improve its score.
- [.claude/skills/reflect/](.claude/skills/reflect/): the `/reflect` skill that drafts process log entries from what I say plus the git history

## Repo layout

```
src/
  main.py                 API, database models, link following, LLM prompt
  practice_examples.json  the 48 practice messages and their answer key
  tlds.txt                top-level domains, used to find links
  web/                    index.html, style.css, app.js, favicon.svg
tests/                    test sets and scam-tester reports
process/                  screenshots for the process log
docs/                     design reference
CONTRACT.md               what the app does
PROCESS.md                design process log
Dockerfile                Railway deployment
```

## Process

[PROCESS.md](PROCESS.md) is the design process log. It covers empathizing with my grandparents and mom, feedback from Professor Dodds and my pod, a Thanksgiving test with two older adults and two caregivers, and every change that came from those.

## Stretch goals

- Forward an email to a CheckFirst address (Mailgun inbound). This is on hold because the older adults I tested with don't use email.
- "Help with my phone": step-by-step tech help
- Screenshot upload
