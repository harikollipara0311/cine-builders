# 🎬 CineAI — AI-Powered Film Production Studio

An AI-powered web application that helps filmmakers generate screenplays, character profiles, production plans, and sound design documents from simple ideas.

## Features

- **Screenplay Generation** — Professional-format scripts from concept
- **Character Development** — Rich character profiles with backstories, arcs, and quirks
- **Production Planning** — Full pre-production plans with crew, locations, budget, and timeline
- **Sound Design** — Score, foley, music cues, and technical specifications
- **Export Support** — Download as TXT, JSON, or FDX formats

## Tech Stack

- **Backend**: Python, Flask
- **AI**: Google Gemini (gemini-1.5-flash)
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)

## Setup

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Set Your API Key

Get a Gemini API key from [Google AI Studio](https://aistudio.google.com).

**Option A — Environment Variable (recommended):**
```bash
export GEMINI_API_KEY="your-api-key-here"
```

**Option B — Edit app.py:**
```python
GEMINI_API_KEY = "your-api-key-here"
```

### 3. Run the Application

```bash
python app.py
```

Visit: `http://localhost:5000`

## Usage

1. Enter your film concept/idea in the text area
2. Configure genre, tone, budget level, and other settings
3. Click the tab for what you want to generate:
   - **Screenplay** — AI-written script excerpt
   - **Characters** — Full cast of characters
   - **Production Plan** — Pre-production roadmap
   - **Sound Design** — Audio blueprint
4. Export your results in your preferred format

## Project Structure

```
cineai/
├── app.py              # Flask backend with API routes
├── requirements.txt    # Python dependencies
├── templates/
│   └── index.html      # Full frontend (HTML/CSS/JS)
└── README.md
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Main UI |
| `/api/generate-screenplay` | POST | Generate screenplay |
| `/api/generate-characters` | POST | Generate character profiles |
| `/api/generate-production-plan` | POST | Generate production plan |
| `/api/generate-sound-design` | POST | Generate sound design document |

## Hackathon Notes

Built for the AI-Powered Filmmaking Hackathon. Technologies used: Flask, Python, HTML, CSS, JavaScript, Google Gemini AI.
