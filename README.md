# Mini ChatGPT

A persistent FastAPI chatbot with multiple chat rooms and a browser UI.

## What it does

- Runs a local web server using FastAPI
- Serves a browser chat UI at `/`
- Supports multiple named chat rooms
- Persists all conversation history in `chatbot.db`
- Uses OpenAI `gpt-4o-mini` by default
- Loads `OPENAI_API_KEY` from environment or `.env`

## Setup

1. Install dependencies:

```powershell
cd d:\murtaza\chatbot
python -m pip install -r requirements.txt
```

2. Create a `.env` file or set the environment variable:

```powershell
# Create a .env file in d:\murtaza\chatbot
notepad .env
```

Add this line to `.env`:

```text
OPENAI_API_KEY=sk-REPLACE_WITH_YOUR_OPENAI_KEY
```

Alternatively, set it in PowerShell:

```powershell
$env:OPENAI_API_KEY = "sk-..."
```

3. Run the app:

```powershell
python chatbot.py
```

4. Open your browser:

```
http://127.0.0.1:8000/
```

## Features

- Create new chat rooms from the sidebar
- Keep chat history across reloads
- Refresh each room manually
- Chat with the assistant in any room

## API endpoints

- `GET /rooms` — list all rooms
- `POST /rooms` — create a new room
- `GET /rooms/{room_id}/messages` — get room conversation history
- `POST /rooms/{room_id}/message` — send a message and receive assistant reply

### Example: create a new room

```http
POST /rooms
Content-Type: application/json

{ "name": "My Project" }
```

### Example: send a message to a room

```http
POST /rooms/<room_id>/message
Content-Type: application/json

{
  "content": "Hello!",
  "model": "gpt-4o-mini",
  "temperature": 0.7,
  "max_tokens": 512
}
```

## Notes

- If `OPENAI_API_KEY` is missing, the app will not start.
- The database file `chatbot.db` is created automatically.
- Use `uvicorn chatbot:app --reload` to run with auto-reload if desired.
