# 📖 Project Navigation & File Index

## 🎯 Where to Start

### 1️⃣ New to the Project?
**Start here**: [QUICKSTART.md](./QUICKSTART.md) (5 min read)
- Get the application running in 5 minutes
- Learn basic usage
- Generate your first story

### 2️⃣ Want Full Details?
**Read here**: [README.md](./README.md) (15 min read)
- Complete project overview
- Features and technology stack
- Comprehensive usage guide
- Troubleshooting

### 3️⃣ Installation Issues?
**Check here**: [docs/SETUP.md](./docs/SETUP.md) (10 min read)
- Step-by-step installation
- Troubleshooting common problems
- Docker setup option
- Virtual environment configuration

### 4️⃣ Understanding Architecture?
**Learn here**: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) (15 min read)
- System overview diagrams
- Component hierarchy
- Data flow explanation
- Design patterns used

### 5️⃣ Building with the API?
**Explore here**: [docs/API.md](./docs/API.md) (20 min read)
- Data, story, rating, and chat API endpoints
- Request/response examples
- Error handling
- Code examples with cURL

### 6️⃣ Project Overview Summary?
**Review here**: [PROJECT_SUMMARY.md](./PROJECT_SUMMARY.md) (10 min read)
- What was built
- Technology stack
- Features overview

---

## 📁 File Structure & Navigation

### Root Level
```
IMLD Project/
├── README.md                 ← START HERE (comprehensive guide)
├── QUICKSTART.md             ← OR START HERE (5-min setup)
├── PROJECT_SUMMARY.md        ← Project overview summary
├── docker-compose.yml        ← Docker Compose (frontend + backend + Ollama)
├── data/                     ← waqi-airquality-master-dataset.csv
├── .gitignore                ← Git configuration
└── FILE_INDEX.md             ← YOU ARE HERE
```

### Backend Directory
```
backend/
├── run.py                           ← START BACKEND SERVER
├── wsgi.py                          ← Gunicorn entry point
├── requirements.txt                 ← Python dependencies
├── .env.example                     ← Copy to .env and configure
├── Dockerfile                       ← Backend container image
├── scripts/
│   └── warm_ollama_cache.py         ← Pre-generates the Ollama response cache seed
├── tests/                           ← Pytest suite
│   ├── test_api.py
│   ├── test_chat_provider_service.py
│   └── test_data_service.py
└── app/
    ├── __init__.py                  ← App factory
    ├── models/                      ← Database models
    │   ├── data_models.py           ← AirQualityData model
    │   ├── story_models.py          ← DataStory, StoryRating models
    │   └── cache_models.py          ← Ollama response cache model
    ├── routes/                      ← REST API endpoints
    │   ├── data_routes.py           ← /api/data/* endpoints
    │   ├── story_routes.py          ← /api/stories/* endpoints
    │   ├── rating_routes.py         ← /api/ratings/* endpoints (not currently called by the frontend)
    │   └── chat_routes.py           ← /api/chat/* endpoints
    ├── services/                    ← Business logic
    │   ├── data_service.py          ← Data processing
    │   ├── story_service.py         ← Story management
    │   ├── chat_provider_service.py ← Dispatches to Ollama/Claude/Gemini
    │   └── live_air_quality_service.py ← Live/world AQI data
    ├── agents/                      ← AI components
    │   ├── story_agent.py           ← Story generation engine
    │   └── claude_agent.py          ← Claude-backed narrative generation
    └── utils/                       ← Utility functions (placeholder)
```

> Note: `backend/venv311/` is the local Python virtual environment. It exists on disk when set up locally per [README.md](./README.md) but is gitignored — a fresh clone will not have it until you create it.

### Frontend Directory
```
frontend/
├── package.json                     ← NPM dependencies & scripts
├── tsconfig.json                    ← TypeScript configuration
├── tailwind.config.js               ← Tailwind CSS setup
├── postcss.config.js                ← PostCSS configuration
├── Dockerfile / nginx.conf          ← Frontend container image + reverse proxy
├── .env.example                     ← Copy to .env and configure
├── public/
│   ├── index.html                   ← HTML template
│   └── *.jpg                        ← Team photos (About page)
└── src/
    ├── index.tsx                    ← React entry point
    ├── App.tsx                      ← Router + lazy-loaded pages
    ├── components/                  ← 39 React components, incl.
    │   ├── FilterComponent.tsx      ← Data filtering UI
    │   ├── ChatWidget.tsx           ← Follow-up chat about a story
    │   ├── Chart.tsx                ← Chart wrapper
    │   ├── OllamaCommentary.tsx / useOllamaText.ts  ← Streaming AI commentary
    │   ├── Agentic*.tsx             ← Agentic storytelling visual effects
    │   └── (bespoke Story Studio visuals — BubbleMatrix, InversionChamber,
    │        RecoveryClock, SourceMixComparator, DeepDiveFlowSection, etc.)
    ├── pages/                       ← 5 routed pages
    │   ├── HomePage.tsx             ← Landing page + world AQI map
    │   ├── DashboardPage.tsx        ← Story Studio (filters, story modes, charts)
    │   ├── AnalyticsPage.tsx        ← Trend/bar/distribution charts
    │   ├── RealtimePollutionPage.tsx← Live pollution feed
    │   └── AboutPage.tsx            ← About the project/team
    ├── services/                    ← API client
    │   └── api.ts                   ← Axios instance & endpoints
    ├── data/                        ← Static/reference data
    │   ├── storyModes.ts / storyThemeData.ts / storyTypes.ts
    │   ├── feedbackLinks.ts         ← External feedback form links per story mode
    │   └── agenticMechanismData.ts
    ├── hooks/                       ← Custom React hooks
    │   └── useFilters.tsx           ← Filter state management
    ├── types/                       ← TypeScript definitions
    │   ├── index.ts
    │   └── react-simple-maps.d.ts   ← Type declarations for the map library
    └── styles/                      ← CSS & styling
        ├── index.css
        └── App.css
```

### Documentation Directory
```
docs/
├── SETUP.md                         ← Installation guide
├── ARCHITECTURE.md                  ← Technical architecture
└── API.md                           ← API reference
```

---

## 🔑 Key Files by Purpose

### To Run the Project
| File | Purpose |
|------|---------|
| [backend/run.py](./backend/run.py) | Start Flask server |
| [frontend/package.json](./frontend/package.json) | Start React dev server |
| [backend/requirements.txt](./backend/requirements.txt) | Install backend deps |
| [docker-compose.yml](./docker-compose.yml) | Run everything (frontend + backend + Ollama) via Docker |

### To Understand the Architecture
| File | Purpose |
|------|---------|
| [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) | System design |
| [backend/app/__init__.py](./backend/app/__init__.py) | App initialization |
| [frontend/src/App.tsx](./frontend/src/App.tsx) | Frontend routing structure |

### To Work with Data
| File | Purpose |
|------|---------|
| [backend/app/models/data_models.py](./backend/app/models/data_models.py) | Data schema |
| [backend/app/services/data_service.py](./backend/app/services/data_service.py) | Data operations |
| [backend/app/routes/data_routes.py](./backend/app/routes/data_routes.py) | Data endpoints |

### To Work with Stories & Chat
| File | Purpose |
|------|---------|
| [backend/app/models/story_models.py](./backend/app/models/story_models.py) | Story schema |
| [backend/app/services/story_service.py](./backend/app/services/story_service.py) | Story operations |
| [backend/app/services/chat_provider_service.py](./backend/app/services/chat_provider_service.py) | Ollama/Claude/Gemini dispatch |
| [backend/app/agents/story_agent.py](./backend/app/agents/story_agent.py) | AI story generation |
| [backend/app/routes/story_routes.py](./backend/app/routes/story_routes.py) | Story endpoints |
| [backend/app/routes/chat_routes.py](./backend/app/routes/chat_routes.py) | Chat endpoints |

### To Understand the UI
| File | Purpose |
|------|---------|
| [frontend/src/pages/HomePage.tsx](./frontend/src/pages/HomePage.tsx) | Home page |
| [frontend/src/pages/DashboardPage.tsx](./frontend/src/pages/DashboardPage.tsx) | Story Studio dashboard |
| [frontend/src/pages/AnalyticsPage.tsx](./frontend/src/pages/AnalyticsPage.tsx) | Analytics dashboard |
| [frontend/src/pages/RealtimePollutionPage.tsx](./frontend/src/pages/RealtimePollutionPage.tsx) | Live pollution feed |
| [frontend/src/pages/AboutPage.tsx](./frontend/src/pages/AboutPage.tsx) | About page |
| [frontend/src/components/FilterComponent.tsx](./frontend/src/components/FilterComponent.tsx) | Filter UI |
| [frontend/src/components/ChatWidget.tsx](./frontend/src/components/ChatWidget.tsx) | Chat UI |

### Configuration Files
| File | Purpose |
|------|---------|
| [backend/.env.example](./backend/.env.example) | Backend config template |
| [frontend/.env.example](./frontend/.env.example) | Frontend config template |
| [frontend/tailwind.config.js](./frontend/tailwind.config.js) | Tailwind CSS config |
| [frontend/tsconfig.json](./frontend/tsconfig.json) | TypeScript config |

---

## 🚀 Common Tasks

### Task: Start the Application
1. Read: [QUICKSTART.md](./QUICKSTART.md)
2. Backend: `cd backend && python run.py`
3. Frontend: `cd frontend && npm start`
4. Open: http://localhost:3001

### Task: Add Features
1. Backend endpoint: Edit [backend/app/routes/](./backend/app/routes/)
2. Backend service: Edit [backend/app/services/](./backend/app/services/)
3. Frontend component: Edit [frontend/src/components/](./frontend/src/components/)
4. Frontend page: Edit [frontend/src/pages/](./frontend/src/pages/)

### Task: Modify Database Schema
1. Edit: [backend/app/models/](./backend/app/models/)
2. Delete: `backend/air_quality_portal.db`
3. Restart: `python run.py` (recreates DB)

### Task: Use the API
1. Read: [docs/API.md](./docs/API.md)
2. Backend running: `http://localhost:5000`
3. Test endpoint: `curl http://localhost:5000/api/data/countries`

### Task: Understand Data Flow
1. Read: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)
2. Data path: Models → Service → Routes → Frontend
3. Story path: Raw Data → Analysis → AI Provider → Narrative → Display

### Task: Deploy to Production
1. Read: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) (Scalability section)
2. Set up: PostgreSQL, environment variables
3. Build: `npm run build` (frontend)
4. Deploy: Use Gunicorn, Nginx, Docker (see [docker-compose.yml](./docker-compose.yml))

---

## 📊 API Endpoints Quick Reference

### Data Endpoints
```
GET    /api/data/countries
GET    /api/data/cities?country=India
GET    /api/data/filter?country=India&city=Delhi&days=30
GET    /api/data/statistics?country=India&pollution_type=pm25
GET    /api/data/live
GET    /api/data/world-aqi
POST   /api/data/sample-data
```

### Story Endpoints
```
POST   /api/stories/generate
GET    /api/stories
GET    /api/stories/1
GET    /api/stories/1/visualizations
POST   /api/stories/theme-story
POST   /api/stories/humanize-story
```

### Rating Endpoints
```
POST   /api/ratings/story/1
GET    /api/ratings/story/1
```

### Chat Endpoints
```
POST   /api/chat/ask
GET    /api/chat/history/1
GET    /api/chat/suggestions/1
```

See [docs/API.md](./docs/API.md) for complete details.

---

## 🐛 Troubleshooting by File

### Backend Won't Start
1. Check: [backend/run.py](./backend/run.py) port (default 5000)
2. Fix: [backend/.env](./backend/.env) configuration
3. See: [docs/SETUP.md](./docs/SETUP.md#troubleshooting-installation)

### Frontend Won't Load
1. Check: [frontend/.env](./frontend/.env) API URL
2. Verify: [frontend/src/services/api.ts](./frontend/src/services/api.ts) endpoints
3. See: [docs/SETUP.md](./docs/SETUP.md#troubleshooting-installation)

### Database Issues
1. Delete: `backend/air_quality_portal.db`
2. Check: [backend/app/models/](./backend/app/models/) schemas
3. Restart: `python run.py`

### API Not Responding
1. Check: Backend running on `http://localhost:5000`
2. Check: [frontend/.env](./frontend/.env) `REACT_APP_API_URL`
3. Check: [backend/app/__init__.py](./backend/app/__init__.py) CORS config

### Ollama / AI Story Generation Not Responding
1. See the Troubleshooting section in [README.md](./README.md#troubleshooting)

---

## 📚 Documentation Map

```
Quick Overview
    ↓
    ├→ QUICKSTART.md (5 min)
    │
Detailed Learning
    ├→ README.md (comprehensive)
    │   ├→ Feature List
    │   ├→ Technology Stack
    │   ├→ Architecture
    │   └→ Usage Guide
    │
Technical Deep Dive
    ├→ docs/ARCHITECTURE.md
    │   ├→ System Design
    │   ├→ Component Structure
    │   └→ Data Flow
    │
Setup & Deployment
    ├→ docs/SETUP.md
    │   ├→ Installation Steps
    │   ├→ Troubleshooting
    │   └→ Docker Setup
    │
API Integration
    └→ docs/API.md
        ├→ Endpoint Reference
        ├→ Request/Response
        └→ Code Examples
```

---

## 🎯 Learning Path

### Beginner
1. [QUICKSTART.md](./QUICKSTART.md) - Get it running
2. [README.md](./README.md) - Understand features

### Intermediate
1. [docs/SETUP.md](./docs/SETUP.md) - Deep installation
2. [docs/API.md](./docs/API.md) - API usage

### Advanced
1. [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) - System design
2. Source code review in order:
   - Models: [backend/app/models/](./backend/app/models/)
   - Services: [backend/app/services/](./backend/app/services/)
   - Routes: [backend/app/routes/](./backend/app/routes/)
   - Components: [frontend/src/components/](./frontend/src/components/)

---

## 🔗 Related Resources

### Inside Project
- Configuration: [backend/.env.example](./backend/.env.example), [frontend/.env.example](./frontend/.env.example)
- Type Definitions: [frontend/src/types/index.ts](./frontend/src/types/index.ts)
- Styling: [frontend/src/styles/](./frontend/src/styles/)

### External Resources
- Flask: https://flask.palletsprojects.com/
- React: https://react.dev/
- Tailwind CSS: https://tailwindcss.com/
- SQLAlchemy: https://www.sqlalchemy.org/
- Ollama: https://ollama.com/

---

## ✨ File Statistics

| Component | Files |
|-----------|-------|
| Backend Models | 3 |
| Backend Routes | 4 |
| Backend Services | 4 |
| Backend Agents | 2 |
| Backend Tests | 4 |
| Frontend Components (incl. tests) | 39 |
| Frontend Pages | 5 |
| Frontend Data modules | 5 |
| Frontend Services | 1 |
| Frontend Hooks | 1 |
| Documentation | 7 |

*(Counts reflect tracked files as of this update — use `git ls-files <dir> | wc -l` to re-check.)*

---

## 🎉 Quick Links

| Need | Link |
|------|------|
| 🚀 Get Started | [QUICKSTART.md](./QUICKSTART.md) |
| 📖 Full Guide | [README.md](./README.md) |
| 🛠 Setup Help | [docs/SETUP.md](./docs/SETUP.md) |
| 🏗 Architecture | [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) |
| 🔌 API Docs | [docs/API.md](./docs/API.md) |
| ✅ Summary | [PROJECT_SUMMARY.md](./PROJECT_SUMMARY.md) |

---

## 📞 Support

1. **Quick questions** → Check [docs/SETUP.md](./docs/SETUP.md) FAQ
2. **API issues** → See [docs/API.md](./docs/API.md)
3. **Architecture questions** → Read [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)
4. **General help** → Review [README.md](./README.md)

---

*Happy exploring! 🌍📊✨*
