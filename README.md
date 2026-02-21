## Git Commit Mood Tracker

A small Visual Studio Code extension that analyzes recent Git commit
messages and classifies them as Positive / Neutral / Negative. The
analysis is performed by a bundled Python script and results are shown
in a VS Code webview.

---

## Features

- Analyze the last 50 commit messages from the open workspace
- Sentiment analysis via `vaderSentiment` (Python)
- Visual summary (percentage bars) and detailed commit list

---

## Prerequisites

Ensure the following are available on your machine:

- `git` (in PATH)
- `python3` or `python` (Python 3.x)
- `node` and `npm` (for extension build)
- Visual Studio Code

Install the Python dependency used by the analyzer:

```bash
pip install vaderSentiment
```

---

## Install & Run (Development)

1. Install Node dev deps:

```bash
npm install
```

2. Compile TypeScript:

```bash
npm run compile
```

3. Open the project in VS Code and press F5 to run the extension in a
	 new Extension Development Host window.

4. In the Extension Development Host, open a Git repository folder and
	 run the command: "Git Commit Mood Tracker: Analyze Commits" from the
	 Command Palette.

---

## How it works

- `src/extension.ts` collects the last 50 commit messages via `git`
- It spawns the `python/mood_analyzer.py` script and passes the commit
	messages on stdin as JSON
- The Python script uses `vaderSentiment` to classify each message and
	returns a JSON object containing a `summary` and `commits` array
- `media/webviewContent.html` renders the results

---

## Troubleshooting

- "Git log returned no commits": open a folder that is a Git repo
- "Failed to execute git": ensure `git` is installed and available
- "Python script returned no data" / parsing errors: ensure
	`vaderSentiment` is installed and that the Python executable is on
	PATH (`python3` or `python` depending on platform)

Example quick checks:

```bash
git --version
python3 --version || python --version
pip show vaderSentiment
```

---

## Contributing

Contributions are welcome. Open an issue or PR with suggested changes.

---

## License

Add your license information here.

