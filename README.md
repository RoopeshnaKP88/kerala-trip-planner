# Kerala Hidden Place Finder

**Explore the unseen.** An AI trip planner for Kerala: upload a photo of a waterfall or viewpoint, or just type its name, and get a full-day plan with a map, weather, nearby places and a chat helper.

![Home Page](backend/docs/home.png)
![Map View](backend/docs/map.png)
![Itinerary Planner](backend/docs/itinerary.png)
![Recommendations](backend/docs/recommendations.png)
![AI Assistant](backend/docs/ai-assistant.png)

## Why this project?

## Why this project?

Kerala has many beautiful waterfalls, hill stations, and hidden viewpoints that people discover through social media. However, finding the exact location, exploring nearby attractions, and preparing a one-day travel plan can be time-consuming.

**Kerala Hidden Place Finder** solves this problem by allowing users to upload a photo or enter a place name and instantly get location details, an interactive map, nearby attractions, weather information, and an AI-generated one-day itinerary.

## Features

- **Find a place two ways:** upload a photo (a vision AI reads it) or type the place name.
- **Map and weather:** a map pin, live weather and nearby cafes, restaurants and attractions.
- **One-day plan:** timed stops from morning to dinner, with drive times between them.
- **Recommended places:** extra places to visit, shown with the plan and on the map.
- **Two AI chatbots on the home page:**
  - *Assistant:* budget estimate, place guide, friendly chat, general questions.
  - *Plan editor:* change the plan by chatting, for example "it is raining, replace the waterfall with a cafe".
- **Save and reopen** routes (PostgreSQL).
- **Safe by design:** the AI only suggests, and the code checks every answer.

## How it works

```
Photo or place name
        |
        v
   FastAPI backend (main.py)
        |
        +--> Photo:  Gemini vision model reads it  --+
        +--> Name:   known places + Gemini details --+--> place + district
                                                      |
                                                      v
                      Map pin (Nominatim) + weather (Open-Meteo)
                      Nearby places (Overpass) in the background
                                                      |
                                                      v
        Agno planner agent picks stops  -->  code validates  -->  OSRM drive times
                                                      |
                                                      v
        One-day plan + recommendations  -->  Redis / memory (live)  -->  PostgreSQL (saved)
                                                      |
                                                      v
                        Chat: Agno plan editor agent and Agno assistant team
```

### The AI parts

| Part | What it does | File |
|---|---|---|
| Vision model (deep learning) | Reads the photo: place, district, confidence | `vlm.py`, `llm.py` |
| Planner agent (Agno) | Chooses lunch, attractions, cafe, dinner and recommendations by option number | `itinerary_ai.py` |
| Plan editor agent (Agno) | Turns a chat message into one safe change | `agent_agno.py`, `agent_core.py`, `agent.py` |
| Assistant team (Agno) | Budget, Friend, Guide and General agents behind a router | `assistant_agno.py` |

### Safety and reliability

- The planner returns **option numbers** from a list of real places, so it cannot invent places or coordinates.
- Every AI answer is validated with **Pydantic** before it is used.
- Budget numbers are calculated by a **Python tool**, not by the AI.
- Backups at every step: retries, a backup Gemini model, three Overpass servers asked at once, a Nominatim backup search, a rule-based plan, and in-memory sessions when Redis is off.
- Uploaded photos are deleted after 24 hours. API keys stay on the server.
- The app warns when a map pin is approximate, and that AI answers can be wrong.

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Streamlit, Leaflet map, custom CSS |
| Backend | Python, FastAPI, Uvicorn, Pydantic, httpx, Pillow |
| AI | Google Gemini API (vision and text), Agno agents |
| Maps and data | OpenStreetMap (Nominatim, Overpass), Open-Meteo, OSRM |
| Storage | PostgreSQL (SQLAlchemy), Redis (optional) |

## Project structure

```
.
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI app and all endpoints
│   │   ├── config.py          # settings from .env
│   │   ├── models.py          # Pydantic data models (TripState, Stop, actions)
│   │   ├── llm.py             # Gemini JSON calls with retries and a backup model
│   │   ├── vlm.py             # photo preprocessing and place recognition
│   │   ├── places.py          # known places and district centres
│   │   ├── geo.py             # geocoding, weather, nearby places, drive times
│   │   ├── itinerary.py       # day template, recommendations, timing
│   │   ├── itinerary_ai.py    # Agno planner agent
│   │   ├── agent_core.py      # validates and applies plan changes
│   │   ├── agent_agno.py      # Agno plan editor agent
│   │   ├── agent.py           # entry point for plan editing
│   │   ├── assistant_agno.py  # Agno assistant team and budget tool
│   │   ├── store.py           # live sessions (Redis or memory)
│   │   └── db.py              # saved routes (PostgreSQL)
│   ├── scripts/
│   │   └── eval_recognition.py  # accuracy test for photo recognition
│   ├── testing_images/        # photos for the accuracy test
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── streamlit_app/
│   ├── app.py                 # the web page (Streamlit)
│   └── requirements.txt
├── docker-compose.yml         # optional PostgreSQL and Redis
└── README.md
```

## Getting started

### Prerequisites

- Python 3.12 or 3.13
- A free **Gemini API key** from https://aistudio.google.com/apikey
- PostgreSQL (only needed for **Save plan**) and Redis (optional)
- An internet connection: the AI, maps and weather are online services

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/kerala-hidden-place-finder.git
cd kerala-hidden-place-finder
```

### 2. Set up and run the backend

Windows (PowerShell):

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

macOS or Linux:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Open `backend/.env` and add your Gemini key, then start the server:

```bash
python -m uvicorn app.main:app --reload --port 8000
```

The backend is ready when you see `Application startup complete.` Check `http://localhost:8000/health`, and try the endpoints at `http://localhost:8000/docs`.

### 3. Set up and run the web page

Open a **second terminal**:

```bash
cd streamlit_app
python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1      macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m streamlit run app.py
```

Open `http://localhost:8501`.

### Optional: PostgreSQL and Redis with Docker

```bash
docker compose up -d
```

Without them the app still works. Saved plans need PostgreSQL, and without Redis the live plan is kept in memory and is lost when the backend restarts.

## Environment variables (`backend/.env`)

Never commit this file.

| Variable | Meaning | Example |
|---|---|---|
| `GEMINI_API_KEY` | Your Gemini API key | `your_key_here` |
| `GEMINI_MODEL` | Main Gemini model | `gemini-3.1-flash-lite` |
| `GEMINI_FALLBACK_MODEL` | Backup model if the main one is busy or retired | `gemini-flash-latest` |
| `VLM_PROVIDER` | Keep as `gemini` | `gemini` |
| `USE_AI_ITINERARY` | `false` uses a simple rule-based plan without AI | `true` |
| `DATABASE_URL` | PostgreSQL address | `postgresql+psycopg://postgres:password@localhost:5432/trip_planner` |
| `REDIS_URL` | Redis address (optional) | `redis://localhost:6379/0` |
| `FRONTEND_ORIGIN` | Address of the web page | `http://localhost:8501` |
| `CONFIDENCE_THRESHOLD` | Below this, the app asks the user for the place name | `0.6` |

Model names change over time. If you get a 404 error, set `GEMINI_MODEL=gemini-flash-latest`.

## Using the app

1. Open the **Upload photo** tab and click **Find this place**, or open **Type place name** and enter `Place name, District`.
2. If the AI is unsure about a photo, type the place name and district as a hint.
3. Click **Create my 1-day plan**. The plan appears right away, and the map shows numbered stops and recommended places.
4. Use the chat on the home page: **Ask the assistant** or **Edit my plan**.
5. Click **Save plan**. Saved plans are under **Profile > My Saved Routes**.

## API endpoints

| Method and path | What it does |
|---|---|
| `GET /health` | Check that the server is running |
| `POST /discover` | Find a place from a photo |
| `POST /discover/clarify` | Retry a photo with a typed hint |
| `POST /discover/by-name` | Find a place from a typed name |
| `POST /itinerary` | Create the one-day plan |
| `GET /itineraries` | List saved routes |
| `GET /itinerary/{id}` | Open a plan |
| `POST /itinerary/{id}/save` | Save a plan to PostgreSQL |
| `POST /chat` | Edit the plan by chat (Agno plan editor) |
| `POST /assistant` | Budget, guide, friendly chat and general questions (Agno team) |
| `GET /debug/agno` | Check that Agno and Gemini work |

## Outside services

| Service | Used for | Key needed |
|---|---|---|
| Google Gemini API | Photo reading, planning and chat | Yes |
| Nominatim (OpenStreetMap) | Place name to map coordinates | No |
| Overpass API (OpenStreetMap) | Nearby cafes, restaurants and attractions | No |
| Open-Meteo | Live weather | No |
| OSRM | Driving distance and time | No |
| OpenStreetMap tiles and Leaflet | The map on the web page | No |

Nominatim allows about one request per second, and the code respects this. The free public map servers can be slow, so the nearby search runs in the background.

## Accuracy test

Put photos in `backend/testing_images/` and name them like `athirappilly_01.jpg`. Then run, from the `backend` folder:

```bash
python -m scripts.eval_recognition
```

It prints PASS or FAIL for each photo and the overall accuracy.

## Troubleshooting

| Problem | What to do |
|---|---|
| `502 Vision model failed` | Read the text after it. Usually Gemini is busy (wait a minute), the quota is used up (429), or the key or model name in `.env` is wrong |
| Page says it cannot reach the backend | Start the backend on port 8000 |
| `Session not found` in chat | The backend was restarted. Create the plan again, or reopen it from Saved Routes |
| `Redis not reachable, using in-memory sessions` | Normal without Redis |
| Search is slow | The free map servers are busy. Try again after a minute |
| Streamlit exits right after starting on an old computer | Some newer `pyarrow` builds need CPU features old processors lack. Use Python 3.12 with `numpy==1.26.4`, `pyarrow==14.0.2` and `pandas==2.2.3` |

## Limitations

- AI answers can be wrong, especially for very small hidden places. The app asks for a hint and shows an approximate-pin warning.
- Recommended places come from OpenStreetMap, which is thin in some remote areas, so a place may get fewer stops.
- Budget rates are estimates and not live prices. Check entry fees, timings and safety locally before you travel.
- The live plan is kept in memory when Redis is off, and is lost on restart.

## Roadmap

- Paste the link of a hidden-place video from social media (Instagram, YouTube) and find the place
- Multi-day trips and sharing a plan with friends
- Hotel and homestay booking links
- Malayalam and other languages
- Voice search and offline maps
- User reviews and ratings for hidden places
- Add a recommended place to the plan from the chat
- Deploy online (Render for the backend, Supabase for PostgreSQL, Streamlit Community Cloud for the page)

## Security

- Keep `.env` out of Git (it is listed in `.gitignore`). Never share your API key.
- If a key or password was ever shown in a screenshot or committed, create a new one.

## Acknowledgements

Map data © OpenStreetMap contributors. Weather by Open-Meteo. Routes by OSRM. AI by Google Gemini. Agents built with Agno.

## Author

**Roopeshna K P**: final project, Kerala Hidden Place Finder.
