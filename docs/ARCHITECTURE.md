# Project Architecture Guide

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend (React)                         │
│  - Pages: Home, Dashboard, Analytics, Realtime, About           │
│  - Components: Filter, ChatWidget, storytelling visuals, Charts │
│  - State Management: Context API                              │
│  - API Client: Axios                                          │
│  - Styling: Tailwind CSS                                      │
└──────────────────────┬──────────────────────────────────────────┘
                       │ HTTP (REST API)
                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Backend (Flask/Python)                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Routes Layer                                             │  │
│  │ - /api/data - Air quality data endpoints               │  │
│  │ - /api/stories - Story generation & retrieval          │  │
│  │ - /api/ratings - Story rating endpoints (backend only, │  │
│  │   not currently wired into the frontend UI)            │  │
│  │ - /api/chat - Follow-up chat about a generated story   │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                           │                                      │
│  ┌────────────────────────▼─────────────────────────────────┐  │
│  │ Services Layer                                           │  │
│  │ - DataService: Data processing & queries               │  │
│  │ - StoryService: Story creation & management            │  │
│  │ - ChatProviderService: Routes to Ollama/Claude/Gemini   │  │
│  │ - LiveAirQualityService: Live/world AQI data            │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                           │                                      │
│  ┌────────────────────────▼─────────────────────────────────┐  │
│  │ AI Agent Layer                                           │  │
│  │ - StoryAgent: Generates narratives from data           │  │
│  │ - ClaudeAgent: Claude-backed narrative generation        │  │
│  └────────────────────────┬─────────────────────────────────┘  │
│                           │                                      │
│  ┌────────────────────────▼─────────────────────────────────┐  │
│  │ Models Layer (SQLAlchemy ORM)                           │  │
│  │ - AirQualityData                                         │  │
│  │ - DataStory                                              │  │
│  │ - StoryRating                                            │  │
│  └────────────────────────┬─────────────────────────────────┘  │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ▼
            ┌──────────────────────────┐
            │ SQLite Database          │
            │ (air_quality_portal.db)  │
            └──────────────────────────┘
```

## Component Hierarchy

```
App (routes: /, /dashboard, /analytics, /realtime, /about)
├── HomePage
│   └── World AQI map (react-simple-maps) + city highlights
│
├── DashboardPage (the "Story Studio")
│   ├── FilterComponent
│   │   └── Country/City/Type selection
│   │
│   ├── Story modes (human-written vs AI-generated) & story themes
│   ├── Agentic storytelling sections (haze/fog visuals, typing effects, etc.)
│   ├── ChatWidget — follow-up Q&A about the generated story
│   ├── Per-section feedback links (external form, see data/feedbackLinks.ts)
│   └── Charts
│       ├── Trend chart (Recharts)
│       └── Distribution chart
│
├── AnalyticsPage
│   └── Trend charts, bar charts, distribution graphs
│
├── RealtimePollutionPage
│   └── Live pollution feed with auto-refresh
│
└── AboutPage
    └── Project/team information
```

> Note: `StoryDisplay` and `RatingModal` (a generic story-card + 5-star rating UI) exist in git history but are not rendered anywhere in the current app — they were superseded by the bespoke Story Studio UI in `DashboardPage` and the external feedback-link flow above.

## Data Flow

### Story Generation Flow
1. User selects filters (country, city, pollution type, days) and a story mode/theme
2. Frontend sends POST request to `/api/stories/generate` (or `theme-story`/`humanize-story`)
3. Backend DataService fetches matching AirQualityData
4. ChatProviderService dispatches to the configured AI provider (Ollama by default, or Claude/Gemini) and the StoryAgent/ClaudeAgent analyzes data and generates narrative
5. Story saved to database
6. Story returned to frontend with formatting
7. Frontend displays the story with visualizations, and the ChatWidget allows follow-up questions via `/api/chat/ask`

### Feedback Flow
1. At the end of each story section/mode, a feedback link (external Google Form, defined in `frontend/src/data/feedbackLinks.ts`) is surfaced to the user
2. Submissions are collected outside the app (Google Forms), not persisted to the app's database

> The backend still exposes `/api/ratings/*` (in-app 1–5 star rating + `StoryRating` model), but no current frontend UI calls it — the project moved to the external feedback-link flow above.

## Key Design Patterns

### Backend
- **Service Layer Pattern**: Business logic separated from routes
- **Repository Pattern**: Data access through models
- **Agent Pattern**: AI logic isolated in dedicated classes
- **Factory Pattern**: App creation through create_app()

### Frontend
- **Context API**: Global state management for filters
- **Custom Hooks**: useFilters hook for state access
- **Component Composition**: Reusable, focused components
- **API Client**: Centralized axios instance

## Data Transformations

### AirQualityData → StatisticsAggregation
```
Raw Data Points → Aggregation → Statistics
  (pm25, pm10, etc.)      (filtering, grouping)     (min, max, avg)
```

### AirQualityData → Story Generation
```
Data Points → Analysis → Insights → Narrative → Story Object
   (raw)    (statistics)  (trends)   (generation)
```

## File Organization Philosophy

- **Separation of Concerns**: Each file has single responsibility
- **Scalability**: Easy to add new pollution types or metrics
- **Maintainability**: Clear structure and naming conventions
- **Testability**: Independent components for unit testing

## Environment & Configuration

### Backend Configuration
- Loaded from .env file via python-dotenv
- Database URL configurable
- CORS origins configurable
- Secret key for session management

### Frontend Configuration
- API URL from environment variable
- Tailwind CSS via CDN and config
- TypeScript strict mode enabled
- React Router configured with basename

## Performance Considerations

- **Database Indexing**: Country, city, measurement_date indexed
- **Pagination**: Stories listing supports limit/offset
- **Lazy Loading**: Charts rendered only when data available
- **Memoization**: React components use proper key prop

## Security Considerations

- **CORS Protection**: Configurable allowed origins
- **Input Validation**: Backend validates all inputs
- **SQL Injection Prevention**: SQLAlchemy ORM used
- **Environment Secrets**: Sensitive data in .env files

## Scalability Paths

1. **Database**: Switch from SQLite to PostgreSQL
2. **Caching**: Add Redis for frequently accessed data
3. **API**: Add API rate limiting and authentication
4. **Frontend**: Route-level code splitting is already implemented with `React.lazy` in `App.tsx`
5. **AI**: Multiple providers already supported (Ollama default, Claude, Gemini) via `ChatProviderService`
6. **Analytics**: Add tracking for user behavior

## Testing Strategy

### Backend Testing
- Unit tests for services
- Integration tests for routes
- Mock data for testing

### Frontend Testing
- Component testing with React Testing Library
- Integration testing with API mocks
- E2E testing with Cypress

## Deployment Guide

See the Docker section in the root [README.md](../README.md) and [docker-compose.yml](../docker-compose.yml) for deployment instructions.
