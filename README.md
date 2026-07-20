# ✈️ TripMate AI – Multi-Agent Travel Planner

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-purple?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-AI-green?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge&logo=postgresql)
![License](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)

</p>

---

## 🌍 Overview

**TripMate AI** is an intelligent multi-agent travel planning system that transforms natural language requests into complete travel plans.

Using **LangGraph**, multiple AI agents collaborate to:

- ✈️ Search flights
- 🏨 Recommend hotels
- 🗺️ Generate personalized itineraries
- 💰 Estimate trip budgets
- 🎯 Optimize travel plans

Instead of searching multiple websites manually, users simply describe their trip, and TripMate AI generates an organized travel plan in seconds.

---

# 🚀 Features

- 🤖 Multi-Agent AI Workflow using LangGraph
- ✈️ Live Flight Search
- 🏨 Hotel Recommendations
- 🧠 AI Powered Itinerary Generation
- 💬 Natural Language Planning
- 📅 Day-wise Schedule
- 💰 Budget Estimation
- 🌍 Tourist Attraction Suggestions
- 🚕 Local Transportation Suggestions
- ⚡ FastAPI REST API
- 🎨 Modern Responsive Frontend
- 💾 PostgreSQL Memory Support
- 🔄 Modular Architecture

---

# 🧠 Architecture

```
                User Prompt
                     │
                     ▼
          LangGraph Workflow Router
                     │
       ┌─────────────┼──────────────┐
       ▼             ▼              ▼
 Flight Agent   Hotel Agent   Itinerary Agent
       │             │              │
       └─────────────┴──────────────┘
                     │
                     ▼
           Response Formatter Agent
                     │
                     ▼
          Personalized Travel Plan
```

---

# 📌 Example Prompt

```
Plan a 7-day trip to Switzerland from Delhi under ₹2,00,000.

Include:

• Flights
• Hotels
• Tourist Attractions
• Food Recommendations
• Local Transportation
• Daily Itinerary
```

---

# 🖥 Sample Output

```
Destination:
Switzerland

Duration:
7 Days

Estimated Budget:
₹1,92,000

Flights

Delhi → Zurich
Geneva → Delhi

Hotels

Hotel Montana Zurich

Hotel Cornavin Geneva

Day 1

Arrival
Lake Zurich
Old Town

Day 2

Rhine Falls
Lucerne

...

Travel Tips

Swiss Travel Pass
Carry CHF
Weather: 12-18°C
```

---

# 🏗 Tech Stack

| Category | Technology |
|------------|----------------|
| Language | Python 3.10+ |
| Backend | FastAPI |
| AI Workflow | LangGraph |
| AI Framework | LangChain |
| LLM | Groq |
| Database | PostgreSQL |
| Flight API | AviationStack |
| Search API | Tavily |
| Frontend | HTML, CSS, JavaScript |

---

# 📂 Project Structure

```
TripMateAI
│
├── app.py
├── backend.py
├── requirements.txt
├── .env
│
├── templates
│     └── index.html
│
├── static
│     ├── script.js
│     └── style.css
│
├── tools
│     ├── __init__.py
│     ├── flight_tool.py
│     └── tavily_tool.py
│
└── README.md
```

---

# ⚙ Installation

Clone the repository

```bash
git clone https://github.com/shashanktyagi14/TripMateAi-a-multiagent-travel-tool.git

cd TripMateAi-a-multiagent-travel-tool
```

Create Virtual Environment

Windows

```bash
python -m venv travel

travel\Scripts\activate
```

Linux/macOS

```bash
python3 -m venv travel

source travel/bin/activate
```

Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file.

```env
GROQ_API_KEY=your_groq_api_key

AVIATIONSTACK_API_KEY=your_aviationstack_key

TAVILY_API_KEY=your_tavily_key

DATABASE_URL=postgresql://username:password@host/database

DEFAULT_ORIGIN_IATA=DEL
```

**⚠️ Never commit your real API keys or database URL to GitHub.**

---

# ▶ Running the Project

```bash
python app.py
```

Server

```
http://127.0.0.1:8000
```

---

# 📡 API

## Health Check

```
GET /health
```

Response

```json
{
  "status":"healthy"
}
```

---

## Generate Travel Plan

```
POST /api/travel
```

Request

```json
{
    "message":"Plan a 5-day trip to Bali under ₹70,000"
}
```

---

# 🔄 Workflow

```
User Request
      │
      ▼
LangGraph Router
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
Formatter Agent
      │
      ▼
Travel Plan
```

---

# 📷 Screenshots

## Home Page

_Add your screenshot here_

```
images/home.png
```

## Generated Travel Plan

_Add your screenshot here_

```
images/result.png
```

---

# 🛣 Roadmap

- Google Maps Integration
- Live Weather
- Train & Bus Search
- Currency Converter
- Budget Optimizer
- User Authentication
- Trip History
- PDF Export
- Voice Input
- AI Chat Assistant
- Multi-language Support
- Mobile Responsive UI

---

# 🤝 Contributing

Contributions are welcome.

1. Fork Repository

2. Create Branch

```bash
git checkout -b feature-name
```

3. Commit

```bash
git commit -m "Add Feature"
```

4. Push

```bash
git push origin feature-name
```

5. Create Pull Request

---

# 📜 License

This project is licensed under the MIT License.

---

# 🙏 Acknowledgements

- LangGraph
- LangChain
- Groq
- FastAPI
- PostgreSQL
- Tavily
- AviationStack

---

# ⭐ Show Your Support

If you like this project,

⭐ Star the repository

🍴 Fork it

🐛 Report Issues

💡 Suggest Improvements

---

## 👨‍💻 Author

**Shashank Tyagi**

GitHub: https://github.com/shashanktyagi14

---

<p align="center">
Made with ❤️ using LangGraph, FastAPI & Groq
</p>