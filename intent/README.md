# Intent AI Demo

Local run (development):

```powershell
& .venv/Scripts/Activate.ps1
python app.py
```

Local run (production-like with Gunicorn):

```powershell
& .venv/Scripts/Activate.ps1
pip install -r requirements.txt
gunicorn -w 4 -b 0.0.0.0:8000 app:app
```

Deploy to Heroku:

```bash
heroku create your-app-name
git push heroku main
heroku config:set OPENAI_API_KEY=sk-...
```

Environment variables:
- `OPENAI_API_KEY` — optional. If set, `/analyze` will attempt to call OpenAI and parse JSON output. If not set, the app uses a deterministic mock response.
- `OPENAI_MODEL` — optional model override (default `gpt-3.5-turbo`).

Notes:
- The project includes a `Procfile` and `Dockerfile` for simple deployments.
- For a hosted demo, set `OPENAI_API_KEY` on the host and you'll get live AI responses.

Heroku One-Click Deploy
------------------------

You can enable a one-click Heroku deploy once this repo is on GitHub by adding the deploy URL to the button below. Replace `YOUR_GITHUB_USER/YOUR_REPO` in the URL with your repository path.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/YOUR_GITHUB_USER/YOUR_REPO)

The included `app.json` contains a minimal manifest used by Heroku's deploy button.
