# Project Summary

## 🎉 AirStory - AI Data Storytelling Portal for Air Quality Analysis

**Status**: ✅ Functional, feature-complete for demo/submission
**Location**: `IMLD Project/`

---

## 📦 What Has Been Built

### ✨ Full-Stack Application

A sophisticated AI-powered air quality storytelling portal featuring:

#### 🔙 Backend Architecture
- **Framework**: Flask with REST API
- **Database**: SQLAlchemy ORM with SQLite (PostgreSQL-ready via `psycopg2`)
- **AI Engine**: Pluggable chat/story providers — Ollama (default, local/free), Claude (Anthropic), Gemini (Google) — selected via `CHAT_PROVIDER`
- **Services**: Data processing, story management, live air quality, chat provider dispatch
- **API Routes**: Data, story, rating, and chat endpoints (see [docs/API.md](./docs/API.md))

#### 🎨 Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Styling**: Tailwind CSS with responsive design
- **Components**: 39 components, including the Story Studio's agentic storytelling visuals, a chat widget, and interactive charts
- **Visualizations**: Recharts, Chart.js, and Plotly, plus a world map via react-simple-maps
- **State Management**: React Context API (`FilterProvider`) + local component state
- **Routing**: React Router with lazy-loaded pages

#### 🤖 AI Story Generation
- Analyzes air quality data
- Generates narratives in multiple story modes (human-written vs. AI-generated) and themes
- Includes insights, trends, health impacts
- Provides actionable interventions (Personal, Household, Policy, Community)
- Supports follow-up chat about any generated story

#### 📊 Features Implemented
✅ Country/City/Pollution type filtering
✅ Interactive data visualization (Analytics page + Story Studio charts)
✅ AI-powered story generation across multiple providers and story modes
✅ Follow-up chat on generated stories
✅ Live/realtime pollution feed with auto-refresh
✅ World AQI map
✅ Per-section feedback links (external forms)
✅ Health impact analysis
✅ Solution/intervention recommendations
✅ Statistical analysis
✅ Sample data generation
✅ CORS-enabled API
✅ Docker Compose setup (frontend + backend + Ollama)

---

## 📂 Project Structure

```
IMLD Project/
│
├── backend/                          # Flask REST API
│   ├── app/
│   │   ├── __init__.py              # App factory
│   │   ├── models/                  # Database models
│   │   │   ├── data_models.py       # AirQualityData model
│   │   │   ├── story_models.py      # DataStory & StoryRating models
│   │   │   └── cache_models.py      # Ollama response cache model
│   │   ├── routes/                  # API endpoints
│   │   │   ├── data_routes.py       # Data endpoints
│   │   │   ├── story_routes.py      # Story endpoints
│   │   │   ├── rating_routes.py     # Rating endpoints (not currently called by the frontend)
│   │   │   └── chat_routes.py       # Chat endpoints
│   │   ├── services/                # Business logic
│   │   │   ├── data_service.py      # Data operations
│   │   │   ├── story_service.py     # Story operations
│   │   │   ├── chat_provider_service.py  # Ollama/Claude/Gemini dispatch
│   │   │   └── live_air_quality_service.py  # Live/world AQI data
│   │   ├── agents/                  # AI components
│   │   │   ├── story_agent.py       # AI story generation
│   │   │   └── claude_agent.py      # Claude-backed narrative generation
│   │   └── utils/                   # Utilities (placeholder)
│   ├── scripts/
│   │   └── warm_ollama_cache.py     # Pre-generates the Ollama response cache seed
│   ├── tests/                       # Pytest suite
│   ├── run.py                       # Application entry point
│   ├── wsgi.py                      # Gunicorn entry point
│   ├── requirements.txt             # Python dependencies
│   ├── Dockerfile
│   └── .env.example                 # Environment template
│
├── frontend/                         # React SPA
│   ├── src/
│   │   ├── components/              # 39 React components
│   │   ├── pages/                   # HomePage, DashboardPage, AnalyticsPage,
│   │   │                            # RealtimePollutionPage, AboutPage
│   │   ├── services/                # API integration (api.ts)
│   │   ├── data/                    # Story modes/themes, feedback links, static data
│   │   ├── hooks/                   # useFilters
│   │   ├── types/                   # TypeScript types
│   │   ├── styles/                  # CSS & styling
│   │   ├── App.tsx                  # Router + lazy-loaded pages
│   │   └── index.tsx                # Entry point
│   ├── public/
│   ├── package.json                 # Dependencies
│   ├── tsconfig.json                # TypeScript config
│   ├── tailwind.config.js           # Tailwind config
│   ├── Dockerfile / nginx.conf
│   └── .env.example                 # Environment template
│
├── data/                             # waqi-airquality-master-dataset.csv
│
├── docs/                             # Documentation
│   ├── ARCHITECTURE.md              # Technical architecture
│   ├── SETUP.md                     # Installation guide
│   └── API.md                       # API documentation
│
├── docker-compose.yml                # Frontend + backend + Ollama
├── README.md                         # Main documentation (comprehensive)
├── QUICKSTART.md                     # Quick start guide
├── FILE_INDEX.md                     # Navigation index
└── .gitignore                        # Git ignore file
```

---

## 🔧 Technology Stack

### Backend (`backend/requirements.txt`)
```
Flask==2.3.3                 # Web framework
Flask-CORS==4.0.0            # CORS support
Flask-SQLAlchemy==3.0.5      # ORM
SQLAlchemy==2.0.20           # Database toolkit
pandas==2.0.3                # Data processing
numpy==1.24.3                # Numerical computing
requests==2.31.0             # HTTP client (used for Ollama)
anthropic==0.7.0             # Claude provider
openai==0.28.0 / langchain==0.0.308  # legacy deps, retained for compatibility
gunicorn==21.2.0              # Production WSGI server
psycopg2-binary==2.9.7        # PostgreSQL driver (production-ready)
pytest / pytest-flask         # Testing
```

### Frontend (`frontend/package.json`)
```
react==18.2.0                # UI library
react-router-dom==6.14.0     # Routing
axios==1.4.0                 # HTTP client
recharts==2.7.2              # Charts
chart.js / react-plotly.js / plotly.js  # Additional charting
react-simple-maps==3.0.0     # World AQI map
framer-motion==10.16.4       # Animation
date-fns==2.30.0             # Date utilities
tailwindcss==3.3.3           # Styling
typescript==5.1.6            # Type safety
lucide-react==0.263.1        # Icons
```

---

## 🚀 Quick Start

### Backend (Terminal 1)
```bash
cd backend
python -m venv venv311
venv311\Scripts\activate          # Windows
source venv311/bin/activate       # macOS/Linux
pip install -r requirements.txt
cp .env.example .env
python run.py
# Runs on http://localhost:5000
```

### Frontend (Terminal 2)
```bash
cd frontend
npm install
npm start
# Opens http://localhost:3001
```

Or use Docker Compose (`docker compose up --build`) — see [README.md](./README.md).

### Test the System
1. Go to Dashboard
2. Click "Add Sample Data"
3. Select filters and a story mode, then generate a story
4. View the generated AI story with charts
5. Ask a follow-up question via the chat widget

---

## 📊 API Overview

### Data APIs
- `GET /api/data/countries` - List all countries
- `GET /api/data/cities` - List cities (optionally by country)
- `GET /api/data/filter` - Get air quality data with filters
- `GET /api/data/statistics` - Statistical analysis
- `GET /api/data/live` / `GET /api/data/world-aqi` - Live and world map data
- `POST /api/data/sample-data` - Generate demo data

### Story APIs
- `POST /api/stories/generate` - Generate AI story
- `GET /api/stories` - List stories
- `GET /api/stories/<id>` - Get specific story
- `GET /api/stories/<id>/visualizations` - Get chart configs
- `POST /api/stories/theme-story` / `POST /api/stories/humanize-story`

### Chat APIs
- `POST /api/chat/ask` - Ask a follow-up question about a story
- `GET /api/chat/history/<story_id>` / `GET /api/chat/suggestions/<story_id>`

### Rating APIs (backend only — not currently called by the frontend)
- `POST /api/ratings/story/<id>` - Submit rating
- `GET /api/ratings/story/<id>` - Get all ratings

---

## 📚 Documentation

### For Quick Start
→ Read: **QUICKSTART.md** (5-minute setup)

### For Complete Guide
→ Read: **README.md** (comprehensive documentation)

### For Installation
→ Read: **docs/SETUP.md** (detailed steps)

### For Architecture
→ Read: **docs/ARCHITECTURE.md** (technical details)

### For API Usage
→ Read: **docs/API.md** (all endpoints)

---

## 🎯 Key Features Explained

### 1. AI Story Generation
- Analyzes air quality data over a configurable time window
- Generates narratives with:
  - Current situation analysis
  - Trend identification
  - Health impact information
  - Statistical summary
  - Actionable interventions
- Supports multiple story modes/themes and a human-written vs. AI-generated toggle

### 2. Interactive Filtering
- By **Country**: Select from available countries
- By **City**: Choose specific cities (when country selected)
- By **Pollution Type**: PM2.5, PM10, O3, NO2, SO2, CO, AQI
- By **Time Period**: 7, 14, 30, 60, or 90 days

### 3. Rich Visualizations
- **Trend Chart**: Shows pollution levels over time (line chart)
- **Distribution Chart**: AQI category breakdown (bar chart)
- **World AQI Map**: Interactive map on the Home page
- **Analytics Page**: Dedicated trend/bar/distribution dashboards
- **Statistics**: Min, max, average values

### 4. Conversational Follow-Up
- ChatWidget lets users ask follow-up questions about a generated story
- Backed by the same configurable AI provider (Ollama/Claude/Gemini)

### 5. Feedback Collection
- Per-section and end-of-story feedback links (external Google Forms, one per story mode) defined in `frontend/src/data/feedbackLinks.ts`
- An in-app 1–5 star rating system exists on the backend (`/api/ratings/*`, `StoryRating` model) but is not currently wired into the frontend UI

### 6. Health & Solutions
- Pollution-type specific health impacts
- Tailored recommendations
- Actionable interventions across Personal, Household, Policy, and Community categories

---

## 🔌 Database Models

### AirQualityData
- Location: country, city, lat/long
- Measurements: pm25, pm10, o3, no2, so2, co, aqi
- Timestamp and category

### DataStory
- Title and content
- Filters applied
- Key insights and recommendations
- Statistics and visualizations
- Timestamps

### StoryRating
- Rating (1-5)
- Detailed feedback scores
- User comment
- Email (optional)
- Timestamp
- (Model exists and the API works; no current frontend UI submits to it — see Feedback Collection above)

---

## 🎨 User Interface

### Pages
1. **Home Page** — project overview, world AQI map, city highlights
2. **Dashboard (Story Studio)** — filter panel, story modes/themes, agentic storytelling visuals, charts, chat widget, feedback links
3. **Analytics** — trend/bar/distribution charts
4. **Realtime** — live pollution feed with auto-refresh
5. **About** — project/team information

### Notable Components
- FilterComponent: Dropdown selections
- ChatWidget: Follow-up Q&A on a story
- Chart: Interactive chart wrapper
- Agentic* components: haze/fog visuals, typing effects for the AI storytelling experience
- Navigation: React Router with lazy-loaded routes

---

## 🔐 Security Features

- CORS protection with configurable origins
- Environment variables for sensitive data
- SQLAlchemy ORM prevents SQL injection
- Input validation on backend
- Secure cookie handling

---

## 📈 Performance Optimizations

- Database indexing on frequently queried columns
- API pagination support (limit/offset)
- Lazy loading of visualizations
- Route-level code splitting (`React.lazy`) for all pages
- Ollama response caching (`backend/app/data/ollama_cache_seed.json`, `scripts/warm_ollama_cache.py`)
- Efficient data aggregation in services

---

## 🚀 Deployment

### Can be deployed to:
- **Local**: Manual setup or Docker Compose
- **Cloud**: Any Docker-compatible host (Heroku, AWS, Azure, GCP)
- **Production**: PostgreSQL ready, Gunicorn configured, Nginx reverse proxy in the frontend container

### Prerequisites for production:
- PostgreSQL database
- SSL/TLS certificates
- Environment variable configuration
- Reverse proxy (Nginx/Apache)
- Process manager (Gunicorn)

---

## 🧪 Testing

### Automated tests
- Backend: `backend/tests/` (Pytest) — API, data service, chat provider service
- Frontend: `frontend/src/**/*.test.tsx` (Jest + React Testing Library) — FilterComponent, StoryDisplay*, useFilters

*(\*`StoryDisplay.tsx` and its test currently exist but the component is not rendered anywhere in the live app — see [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).)*

### Ready for:
- Broader integration testing
- E2E testing (Cypress)

---

## 📝 Configuration

### Backend (`backend/.env`)
```
FLASK_ENV=development
FLASK_DEBUG=True
SECRET_KEY=your-secret-key
DATABASE_URL=sqlite:///air_quality_portal.db
CHAT_PROVIDER=ollama                 # or claude / gemini
OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2:3b
CORS_ORIGINS=http://localhost:3000,http://localhost:3001,http://localhost:5000
```

### Frontend (`frontend/.env`)
```
REACT_APP_API_URL=http://localhost:5000/api
```

---

## 🎓 Learning Outcomes

This project demonstrates:
- Full-stack web application development
- Flask backend architecture with pluggable AI providers
- React frontend with TypeScript
- Database design and ORM usage
- REST API design
- AI/LLM integration (local + cloud providers)
- Data visualization
- Responsive UI design
- Component-based architecture
- State management patterns

---

## 🔮 Future Enhancement Opportunities

- [ ] Re-wire the in-app rating UI to the existing `/api/ratings/*` backend (or remove the unused backend/model if the external feedback-link flow stays permanent)
- [ ] Advanced ML prediction models
- [ ] User authentication and accounts
- [ ] Story history and favorites
- [ ] Email alerts for pollution spikes
- [ ] Mobile app version
- [ ] Multi-language support
- [ ] PDF report export
- [ ] Social sharing features
- [ ] Community comparisons
- [ ] Admin dashboard
- [ ] Advanced analytics

---

## ✅ Status Checklist

- ✅ Backend API structure complete
- ✅ Database models defined
- ✅ Frontend components built (Home, Dashboard/Story Studio, Analytics, Realtime, About)
- ✅ AI story generation engine (multi-provider)
- ✅ Conversational follow-up chat
- ✅ Visualization system
- ✅ Feedback collection (external links)
- ⚠️ In-app star rating system implemented on the backend but not wired into the UI
- ✅ Documentation up to date
- ✅ Sample data generation
- ✅ Error handling
- ✅ CORS configuration
- ✅ Environment configuration
- ✅ Type safety (TypeScript)
- ✅ Responsive design
- ✅ Docker Compose setup

---

## 🎉 Summary

The application:
1. ✨ Generates compelling AI narratives from air quality data, across multiple providers and story modes
2. 💬 Supports follow-up conversation about any generated story
3. 📊 Visualizes complex pollution patterns interactively (Story Studio + dedicated Analytics page)
4. 🎯 Provides actionable insights and interventions
5. 🌍 Supports global air quality analysis, including a live world map and realtime feed

---

## 📞 Getting Help

1. **Quick Issues?** → Check QUICKSTART.md
2. **Setup Problems?** → Read docs/SETUP.md
3. **API Questions?** → Review docs/API.md
4. **Architecture?** → Study docs/ARCHITECTURE.md
5. **Full Guide?** → Complete README.md

---

*AirStory - Transforming Air Quality Data into Compelling Narratives*
