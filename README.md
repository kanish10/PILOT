# PILOT

**Software Track winner, IEEE UBC Engineering Design Team (EDT) Competition, March 2026.** Built in 8 hours by a team of four.

[Demo (YouTube)](https://youtube.com/shorts/-mTN1HSUxb8) · [More demo footage](https://drive.google.com/drive/folders/1FqgYpMiQj_5vOK4IQp4g-8P_Rgs6xoPw?usp=sharing)

PILOT is a voice-controlled Android agent. You say what you want, like *"order me a pizza from Domino's,"* and PILOT operates the apps already on your phone. It reads the screen through Android's Accessibility API, then taps, types and scrolls until the task is done. A glowing border shows when the AI is working. It works on any app without per-app integrations.

## How it works: six agents

| Agent | Runs on | Job |
|---|---|---|
| 0 · Orchestrator | FastAPI server | State machine for the whole task: plan, act, verify, retry or escalate |
| 1 · Eyes | Phone (`PilotAccessibilityService`) | Turns the screen into a compact UI tree and carries out actions |
| 2 · Planner | Server, Llama 3.3 70B (Groq) | Breaks the spoken request into 3–8 steps |
| 3 · Actor | Server | Picks the next tap, type or scroll from the UI tree. Fast deterministic checks run first, with an LLM fallback |
| 4 · Verifier | Server, Llama 3.1 8B (Groq) | Compares the before and after screens: `success`, `failed`, `unexpected` or `blocked` |
| 5 · Voice & Glow | Phone | Speech recognition, text-to-speech, the glow overlay and status bar |

**The loop:** voice request → plan → for each step: read screen → choose action → execute → verify → advance, retry or ask the user. If Groq is unavailable, the server falls back to a local model through Ollama (`qwen3:8b`). Screenshots can go to Llama 4 Scout when the UI tree isn't enough.

Full design notes: [`claude.md`](claude.md) (architecture) and [`pilot-backend/agents/multi_agent_flow.md`](pilot-backend/agents/multi_agent_flow.md) (agent contracts).

## Stack

- **Android app:** Kotlin, Jetpack Compose, AccessibilityService, overlay window, SpeechRecognizer, TextToSpeech (min SDK 30, target SDK 35)
- **Backend:** Python, FastAPI, Pydantic, httpx, Groq API, Ollama fallback

## API

| Route | Purpose |
|---|---|
| `POST /task/start` | Voice transcription in, plan and confirmation out |
| `POST /task/screen` | Current UI tree in, next action out |
| `POST /task/verify` | Before and after screens in, verdict out |
| `POST /task/user-response` | User's answer when PILOT needs confirmation |
| `POST /task/cancel` | Stop the task |
| `GET /task/{task_id}` | Task state |
| `GET /health` | Health check |

## Run it

**Backend**

```bash
pip install -r requirements.txt
cd pilot-backend
echo "GROQ_API_KEY=your_key" > .env
python main.py            # serves on 0.0.0.0:8000
```

**Android app**

1. Open the project in Android Studio and run it on a device (Android 11+).
2. In the app's Settings screen, set the server URL to your machine's address on the same network.
3. Grant the Accessibility, overlay and microphone permissions when asked.
