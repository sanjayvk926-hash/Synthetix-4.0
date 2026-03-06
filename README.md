# DocuBot — Document Q&A

A local RAG-powered document assistant built with Flask + Anthropic Claude.
Upload `.txt` or `.md` files and ask questions — answers come strictly from your documents.

---

## Project Structure

```
DOCBOT_FINAL/
├── app.py
├── requirements.txt
├── README.md
├── .env                  ← you create this (see below)
├── venv/                 ← auto-created
└── templates/
    └── index.html
```

---

## Setup (Windows PowerShell)

### 1. Create virtual environment
```powershell
python -m venv venv
```

### 2. Activate it
```powershell
venv\Scripts\Activate.ps1
```
> If you get a scripts disabled error, run this first then repeat step 2:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

### 3. Install dependencies
```powershell
pip install -r requirements.txt
```

### 4. Create your .env file
```powershell
Set-Content -Path .env -Value "ANTHROPIC_API_KEY=sk-ant-your-real-key-here" -Encoding UTF8
```
> Get your API key from https://console.anthropic.com → API Keys
> It must start with `sk-ant-`

### 5. Run the app
```powershell
python app.py
```

### 6. Open in browser
```
http://127.0.0.1:5000
```

---

## Every Time You Reopen PowerShell

You must activate the venv again before running anything:
```powershell
venv\Scripts\Activate.ps1
python app.py
```
You'll know it's active when you see `(venv)` at the start of your prompt.

---

## Common Errors & Fixes

| Error | Fix |
|---|---|
| `source not recognized` | Use `venv\Scripts\Activate.ps1` instead |
| `No module named 'anthropic'` | Run `pip install -r requirements.txt` inside venv |
| `TemplateNotFound: index.html` | Make sure `index.html` is inside a `templates/` folder |
| `UnicodeDecodeError` on .env | Recreate .env using `Set-Content` with `-Encoding UTF8` |
| `Could not resolve authentication` | Your API key is missing or wrong in `.env` |
| `app.py is not recognized` | Use `python app.py` not just `app.py` |

---

## Usage

1. Upload `.txt` or `.md` files using the sidebar
2. Ask questions in the chat input
3. Answers are sourced strictly from your uploaded documents
4. Use the Export button to download the chat as a `.txt` file
5. Use the Search button to search within the conversation

---

## Requirements

- Python 3.10+
- Anthropic API key (paid account)
- Internet connection (for Claude API calls)
