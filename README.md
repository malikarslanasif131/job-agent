# Job-Hunting Agent

An AI agent that **finds a remote job opening, drafts an application and tracks it**.
It is a model, three tools and a loop, written in plain Python with no agent framework.

It never sends anything. You read the draft, fix it, and decide.

## How it works

1. The model reads your profile from `profile.md`.
2. It searches [Himalayas](https://himalayas.app) for remote jobs open to people in Pakistan.
3. It picks the best match and writes a short letter (under 150 words).
4. It saves the draft, adds a row to the tracker, and tells you why the job fits and what is missing.

The loop in `agent.py` asks the model what to do next, runs the requested tool, and hands the result back. It stops when the model gives a final answer, or after 8 steps.

| Tool | What it does |
|---|---|
| `read_profile` | Reads `profile.md`. |
| `search_jobs` | Searches Himalayas by keyword and returns up to 6 jobs. |
| `save_application` | Saves a draft letter and adds it to the tracker. Does not send it. |

## Requirements

- Python 3.10 or newer
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [Git](https://git-scm.com/downloads)
- A free API key from [OpenRouter](https://openrouter.ai/keys) or [Groq](https://console.groq.com/keys)

## Setup

```bash
git clone https://github.com/malikarslanasif131/job-agent.git
cd job-agent
cp .env.example .env     # Windows PowerShell: copy .env.example .env
uv sync                  # installs everything from uv.lock
```

Open `.env` and set your key:

| Variable | Meaning |
|---|---|
| `API_KEY` | Your OpenRouter or Groq key |
| `BASE_URL` | The provider's API address |
| `MODEL` | The model to use. It must support tool calling. |

`.env.example` uses OpenRouter by default and includes backup models and the Groq settings.

Then edit `profile.md` with your own skills, projects, experience and the job you want.

## Usage

```bash
uv run agent.py                                      # find one matching job and draft a letter
uv run agent.py "Find a junior FastAPI job for me"   # ask your own question
```

## Output

```
applications/
├── <company>-<job-title>.md   # the draft letter
└── tracker.csv                # date, company, job, url, status
```

New rows have the status `draft`. Update it yourself after you apply.

## Project structure

| File | What it is |
|---|---|
| `agent.py` | The agent loop and its rules. **Read this first.** |
| `tools.py` | The three tools and their descriptions. |
| `profile.md` | Your skills and the job you want. |
| `.env.example` | Template for your settings. |
| `pyproject.toml`, `uv.lock` | Dependencies: `openai`, `python-dotenv`, `requests`. |

## Customize

- **Another country:** change `"PK"` in `tools.py`, and update the Pakistan wording in the tool descriptions there.
- **Writing style or job preferences:** edit `RULES` in `agent.py`.
- **More steps:** change `max_steps` in `run_agent`.

## Limitations

- It searches one job source only.
- The model sees only a short excerpt of each job, so read the full post before applying.
- A second draft for the same company and title overwrites the first letter and adds another tracker row.
- If the model sends badly formed tool arguments, the run stops with an error. Run it again or try another model.
- Free API keys have daily limits. One run uses around 5 requests.

## Privacy

- Never put your key in the code and never commit `.env`.
- `.env` and `applications/` are listed in `.gitignore`.
- If your repo is public, keep your phone number, email and address out of `profile.md`.
- Your profile is sent to the model provider you choose.

## Credits

Built from a course template; the idea came from a student in the course. Job data comes from [himalayas.app](https://himalayas.app).