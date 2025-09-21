# AI Agent Task Planner

An intelligent task planning application that uses AI to break down natural language goals into structured, actionable plans enriched with real-time external data.

![AI Task Planner](https://images.pexels.com/photos/3184465/pexels-photo-3184465.jpeg?auto=compress&cs=tinysrgb&w=1200&h=400&fit=crop)

## 🌟 Features

### Core Functionality
- **Natural Language Processing**: Input goals in plain English
- **AI-Powered Planning**: Breaks down complex goals into actionable steps
- **External Data Enrichment**: Integrates web search and weather APIs
- **Structured Output**: Day-by-day plans with activities, timings, and locations
- **Persistent Storage**: All plans saved to database for future reference
- **Plan History**: Browse and revisit previous plans

### Technical Features
- **Web Search Integration**: Uses SerpAPI for relevant information gathering
- **Weather API**: OpenWeatherMap integration for location-based planning
- **Real-time Generation**: Live plan creation with loading states
- **Responsive Design**: Works perfectly on all devices
- **Modern UI**: Glassmorphism design with smooth animations

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React Frontend │    │  Supabase Edge  │    │  External APIs  │
│                 │    │    Functions    │    │                 │
│ • Plan Input    │◄──►│                 │◄──►│ • SerpAPI       │
│ • Plan Display  │    │ • LLM Logic     │    │ • OpenWeather   │
│ • History View  │    │ • Data Process  │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       
         │                       │                       
         ▼                       ▼                       
┌─────────────────┐    ┌─────────────────┐              
│  Supabase DB    │    │   Plan Storage  │              
│                 │    │                 │              
│ • Plans Table   │◄──►│ • JSON Schema   │              
│ • RLS Security  │    │ • Enriched Data │              
└─────────────────┘    └─────────────────┘              
```

## 🚀 Setup Instructions

### Prerequisites
- Node.js 18+ installed
- Supabase account
- OpenWeatherMap API key (optional, mock data provided)
- SerpAPI key (optional, mock data provided)

### 1. Clone and Install
```bash
git clone <repository-url>
cd ai-agent-planner
npm install
```

### 2. Supabase Setup
1. Create a new Supabase project at [supabase.com](https://supabase.com)
2. Click "Connect to Supabase" in the app's top right corner
3. The database schema will be created automatically

### 3. Environment Variables
Create a `.env` file based on `.env.example`:
```bash
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# Optional - Mock data provided if not set
OPENWEATHER_API_KEY=your_openweather_key
SERPAPI_KEY=your_serp_api_key
```

### 4. Run the Application
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

## 📖 How It Works

### 1. Goal Processing
- User enters a natural language goal
- AI agent analyzes the goal type (travel, study, wellness, etc.)
- Extracts key information like locations, duration, and activities

### 2. External Data Enrichment
- **Web Search**: Finds relevant information about places, activities, and resources
- **Weather API**: Fetches current and forecast data for location-based plans
- **Data Integration**: Combines external data with AI-generated content

### 3. Plan Generation
- Creates structured day-by-day itineraries
- Includes specific timings, locations, and descriptions
- Enriches activities with external information
- Formats output for optimal readability

### 4. Storage & Retrieval
- Plans saved to Supabase with full JSON schema
- History view shows all previous plans
- Click any plan to view full details

## 🎯 Example Goals & Generated Plans

### Example 1: "Plan a 3-day cultural trip to Jaipur with heritage sites and local cuisine"

**Generated Plan:**
- **Day 1**: Arrival & City Palace
  - 09:00 - Hotel check-in and freshen up
  - 11:00 - City Palace visit with guided tour
  - 14:30 - Traditional Rajasthani lunch (dal baati churma)
  - 16:30 - Jantar Mantar astronomical observatory
  - 19:00 - Sunset at Jal Mahal water palace

- **Day 2**: Amber Fort & Local Markets
  - 08:00 - Amber Fort with elephant/jeep ride
  - 13:00 - Lunch with fort views
  - 15:00 - Shopping at Johari Bazaar
  - 18:30 - Nahargarh Fort sunset views
  - 20:30 - Cultural dinner with performances

- **Day 3**: Hawa Mahal & Departure
  - 09:00 - Hawa Mahal photography session
  - 10:30 - Albert Hall Museum heritage tour
  - 13:00 - Farewell lunch with pyaaz kachori
  - 15:00 - Last-minute shopping at Bapu Bazaar
  - 17:30 - Departure

**Enrichments**: Weather forecasts, restaurant recommendations, historical information about monuments.

### Example 2: "Create a 5-step daily study routine for learning Python programming"

**Generated Plan:**
- **07:00** - Morning Theory (30 min): Read Python documentation and concepts
- **09:00** - Coding Practice (45 min): Solve problems on LeetCode/HackerRank
- **14:00** - Project Work (60 min): Personal Python projects or open source
- **19:00** - Video Learning (30 min): YouTube tutorials or online courses
- **21:00** - Review & Notes (15 min): Summarize learning and plan next day

**Enrichments**: Learning resource recommendations, best practice tips, progress tracking advice.

## 🔧 Technical Implementation

### Frontend (React + TypeScript)
- **Components**: Modular architecture with separate components for each view
- **State Management**: React hooks for local state, Supabase for data persistence
- **Styling**: Tailwind CSS with custom design system
- **Icons**: Lucide React for consistent iconography

### Backend (Supabase Edge Functions)
- **Runtime**: Deno environment for serverless functions
- **APIs**: SerpAPI for web search, OpenWeatherMap for weather
- **AI Logic**: Rule-based planning with external data integration
- **Error Handling**: Comprehensive error handling with fallbacks

### Database (Supabase PostgreSQL)
- **Schema**: JSON-based storage for flexible plan structures
- **Security**: Row Level Security (RLS) enabled
- **Performance**: Indexed queries for fast retrieval

### External Integrations
- **SerpAPI**: Web search results for plan enrichment
- **OpenWeatherMap**: Current weather and 5-day forecasts
- **Mock Data**: Fallback data when API keys unavailable

## 🤖 AI Assistance Disclosure

This project was built with assistance from Claude (Anthropic's AI assistant) for:
- Application architecture and component design
- TypeScript type definitions and interfaces
- Supabase integration patterns
- CSS styling and responsive design
- Code organization and best practices

The core planning logic, API integrations, and user experience design were collaboratively developed with AI assistance to ensure production-quality code and modern web development practices.

## 🎥 Demo Features

The application demonstrates:
1. **Goal Input**: Natural language processing
2. **Real-time Generation**: Live plan creation with loading states
3. **Rich Display**: Formatted plans with weather and search data
4. **History Management**: Plan storage and retrieval
5. **Responsive Design**: Mobile-friendly interface
6. **Error Handling**: Graceful fallbacks and user feedback

## 🔮 Future Enhancements

- **User Authentication**: Personal plan management
- **Plan Sharing**: Export and share generated plans  
- **Advanced AI**: Integration with GPT-4 or similar models
- **More APIs**: TripAdvisor, Yelp, transportation APIs
- **Collaborative Planning**: Multi-user plan creation
- **Mobile App**: React Native implementation

## 📄 License

MIT License - feel free to use this project for learning and development purposes.
