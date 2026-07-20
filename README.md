# ✈️ TripMate AI – Multi-Agent Travel Planner with LangGraph

An open-source AI-powered travel planner that transforms a simple natural language prompt into a complete travel plan with **flight recommendations, hotel suggestions, and a personalized day-by-day itinerary**.

Built using **LangGraph**, **LangChain**, **FastAPI**, **Groq LLMs**, and **PostgreSQL**, TripMate AI demonstrates how multiple AI agents can collaborate to solve complex travel planning tasks through an intelligent workflow.

---

## 🌍 Overview

Planning a trip often requires switching between multiple websites to compare flights, search for hotels, research destinations, and organize itineraries.

**TripMate AI** simplifies this process by coordinating specialized AI agents through a **LangGraph workflow**, allowing users to receive a complete travel plan from a single prompt.

Example:

> **User Prompt**
>
> *"Plan a 5-day trip to Bali from Delhi under ₹70,000 including flights, hotels, sightseeing, and local transportation."*

TripMate AI automatically:

- Finds suitable flights
- Recommends hotels
- Generates a day-wise itinerary
- Provides a well-formatted final travel plan

---

# ✨ Features

- 🤖 Multi-Agent workflow powered by **LangGraph**
- ✈️ Flight search using **AviationStack API**
- 🏨 Hotel research using **Tavily Search**
- 🗺️ AI-generated personalized travel itineraries
- 💬 Natural language travel planning
- 🧠 LLM-powered reasoning using **Groq**
- 💾 Conversation state persistence with **PostgreSQL**
- ⚡ FastAPI backend
- 🎨 Clean web interface using HTML, CSS, and JavaScript
- 🔄 Modular and extensible architecture
- 🌐 Open-source and developer-friendly

---

# 🧠 Multi-Agent Architecture

TripMate AI is built around specialized AI agents, each responsible for a specific task.

```
                   User Request
                         │
                         ▼
              ┌────────────────────┐
              │   LangGraph Router │
              └─────────┬──────────┘
                        │
      ┌─────────────────┼─────────────────┐
      ▼                 ▼                 ▼
 Flight Agent      Hotel Agent     Itinerary Agent
      │                 │                 │
      └────────────┬────┴─────────────────┘
                   ▼
            Final Response Agent
                   │
                   ▼
          Complete Travel Plan
```

### Flight Agent

- Searches flights
- Retrieves airline information
- Estimates travel options

### Hotel Agent

- Searches accommodation
- Suggests hotels
- Finds nearby attractions

### Itinerary Agent

- Creates day-wise schedules
- Suggests sightseeing
- Optimizes travel time

### Final Response Agent

- Combines outputs
- Formats the response
- Generates the final travel plan

---

# 🚀 Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python 3.10+ |
| Backend | FastAPI |
| AI Framework | LangGraph |
| LLM Framework | LangChain |
| LLM | Groq |
| Database | PostgreSQL |
| Search API | Tavily |
| Flight API | AviationStack |
| Frontend | HTML, CSS, JavaScript, Jinja2 |

---

# 📁 Project Structure

```
TripMateAI/
│
├── app.py                  # FastAPI application entry point
├── backend.py              # LangGraph workflow
├── requirements.txt
├── .env
│
├── templates/              # HTML templates
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── tools/
│   ├── flight_tool.py
│   ├── hotel_tool.py
│   └── search_tool.py
│
└── README.md
```

---

# ⚙️ Prerequisites

Before running the project, ensure you have:

- Python 3.10+
- PostgreSQL installed and running
- Git
- API keys for:
  - Groq
  - Tavily
  - AviationStack

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
DATABASE_URL=postgresql://username:password@localhost:5432/travel_db

GROQ_API_KEY=your_groq_api_key

AVIATIONSTACK_API_KEY=your_aviationstack_api_key

TAVILY_API_KEY=your_tavily_api_key

DEFAULT_ORIGIN_IATA=DAC
```

---

# 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/TripMateAI.git

cd TripMateAI
```

Create a virtual environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / macOS

```bash
python -m venv venv

source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Application

Start the FastAPI server

```bash
python app.py
```

The application will be available at

```
http://127.0.0.1:8000
```

---

# 📡 API Endpoints

## Health Check

```http
GET /health
```

Response

```json
{
  "status": "healthy"
}
```

---

## Generate Travel Plan

```http
POST /api/travel
```

### Request

```json
{
    "message": "Plan a 3-day trip to Tokyo with a budget of $1200"
}
```

### cURL Example

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
-H "Content-Type: application/json" \
-d '{
  "message":"Plan a 3-day trip to Tokyo with a budget of $1200"
}'
```

---

# 🔄 Workflow

```
User Prompt
      │
      ▼
LangGraph receives request
      │
      ▼
Flight Agent
      │
      ▼
Hotel Agent
      │
      ▼
Itinerary Agent
      │
      ▼
Final Response Agent
      │
      ▼
Personalized Travel Plan
```

---

# 💡 Example Prompt

```
Plan a 7-day trip to Switzerland from Delhi under ₹2,00,000.

Include:

- Flights
- Hotels
- Local transportation
- Tourist attractions
- Food recommendations
- Daily itinerary
```

---

# 📸 Sample Output

```
Destination:
Switzerland

Duration:
7 Days

Estimated Budget:
₹1,92,000

Flights

• Delhi → Zurich
• Return: Geneva → Delhi

Hotel

• Hotel Montana Zurich
• Hotel Cornavin Geneva

Day 1

Arrival in Zurich
Lake Zurich Walk
Old Town

Day 2

Rhine Falls
Lucerne

...

Travel Tips

• Purchase Swiss Travel Pass
• Carry CHF currency
• Weather: 12–18°C
```

---

# 🎯 Future Enhancements

- 🌍 Google Maps integration
- 📍 Live weather forecasts
- 🚕 Cab booking integration
- 🚆 Train and bus recommendations
- 💳 Budget optimization
- 📱 Mobile responsive UI
- 🌐 Multi-language support
- 🔐 User authentication
- ❤️ Save favorite trips
- 📅 Calendar integration
- 🧳 Packing checklist generation

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository

2. Create a feature branch

```bash
git checkout -b feature/your-feature
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push to GitHub

```bash
git push origin feature/your-feature
```

5. Open a Pull Request

---

# 📄 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute this project.

---

# 🙌 Acknowledgements

This project is powered by:

- LangGraph
- LangChain
- Groq
- FastAPI
- PostgreSQL
- Tavily
- AviationStack

---

# ⭐ Support

If you found this project helpful:

- ⭐ Star the repository
- 🍴 Fork it
- 🐞 Report issues
- 💡 Suggest new features

Your support helps improve TripMate AI and encourages further open-source development.
