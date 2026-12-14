# 🎓 Student Opportunities Finder — AI Opportunity & Career Discovery Platform

## AI-Powered Scholarship, Internship, Hackathon & Grant Discovery System

An AI-powered student opportunities discovery platform built with FastAPI and Streamlit that matches student profiles, academic backgrounds, and career interests with relevant scholarships, internships, hackathons, fellowships, and research grants.

The system combines:

- High-performance REST API backend developed using Python and FastAPI
- Intelligent opportunity matching, filtering & eligibility reasoning engine
- Interactive student discovery dashboard built with Streamlit

---

# 📌 Project Overview

Students often miss valuable academic and career opportunities due to:

- Fragmented listings scattered across dozens of university portals and job boards
- Time-consuming manual filtering for eligibility criteria, deadlines, and locations
- Generic search results that ignore a student's specific degree, skills, and career goals
- Lack of structured summaries explaining application requirements and key dates

This system centralizes student opportunity discovery by matching user profiles with curated, high-relevance scholarships, internships, and competitions.

The opportunity recommendations are generated using:

- Structured student profile & preference inputs (degree level, field of study, skills, location)
- FastAPI backend filtering and AI matching logic
- Eligibility & deadline extraction pipelines
- Interactive Streamlit opportunity explorer UI

---

# 🎯 Project Objectives

The objectives of this system are:

- Help students discover relevant scholarships, internships, hackathons, and grants
- Match opportunities dynamically based on academic field, skill set, and preferences
- Present clear eligibility requirements, deadlines, and application takeaways
- Eliminate repetitive manual searching across multiple platforms
- Provide a clean, responsive FastAPI + Streamlit web application

---

# 🧠 AI & Backend Architecture

## Core Matching & API Engine

### FastAPI + Intelligent Profile Matching

The system uses a decoupled FastAPI backend and Streamlit frontend architecture because:

- Isolates opportunity search, filtering, and AI matching logic inside the FastAPI service
- Enforces structured request and response models for consistent opportunity cards
- Supports fast multi-criteria filtering (category, location, remote/onsite, deadline)
- Enables easy future integration with live web scrapers and university portals

---

# 🔍 Opportunity Discovery & Matching Pipeline

The platform evaluates and ranks opportunities across structured stages.

## Student Profile & Preference Input

Includes:

- Field of Study / Major (e.g., Data Science, Software Engineering, AI, Business)
- Academic Level (Undergraduate, Graduate, Final Year, Fresh Graduate)
- Technical & Domain Skills
- Opportunity Type (Internship, Scholarship, Hackathon, Fellowship, Grant)
- Preferred Location or Remote Option

---

## Intelligent Matching & Eligibility Breakdown

Opportunities are analyzed and organized into actionable insights:

- Relevance score & match reasoning based on student profile
- Clear eligibility checklist and required documents
- Application deadlines & funding/stipend highlights
- Direct application links and preparation tips

---

## Data Reliability & Input Validation

The backend maintains clean discovery results by:

- Validating student profile filters and query parameters via Pydantic models
- Filtering out expired deadlines and mismatched eligibility criteria
- Separating API data logic from Streamlit UI presentation

---

# 🏗 System Architecture

```text
Student User
 ↓
Streamlit Opportunity Discovery UI (app.py)
 ↓
FastAPI Backend Service (main.py)
 ↓
Profile & Preference Validation
 ↓
AI Matching & Eligibility Filtering Engine
 ↓
Ranked Scholarships, Internships & Hackathons
```

---

# 🖥 User Interface (Streamlit)

The frontend application was developed using:

## Streamlit

The UI allows students to explore tailored academic and career opportunities effortlessly without running backend scripts manually.

Users can:

- Enter their degree, skills, and target opportunity category
- Filter results by location, remote availability, and deadlines
- Inspect detailed opportunity cards with eligibility and match explanations
- Save or export shortlisted opportunities for application tracking

---

# ✨ UI Features

## Student Profile & Filter Panel

The user can provide:

- Academic discipline & study level
- Key skills & interests
- Opportunity category (Scholarships, Internships, Hackathons, Grants)
- Region / Remote preference

---

## Discovery & Matching Process

The application:

1. Receives student profile and search filters in Streamlit
2. Sends structured request to the FastAPI backend
3. Filters and ranks opportunities by profile relevance and eligibility
4. Generates clear summaries and key application requirements
5. Renders structured opportunity cards in the Streamlit dashboard

---

## Output

The application displays:

- Curated list of matching opportunities
- Category badges (Scholarship, Internship, Hackathon, Fellowship)
- Eligibility criteria & deadline highlights
- Match reasoning & action steps

---

# 🛠 Technology Stack

## Programming

- Python

## Backend & API

- FastAPI
- Uvicorn
- Pydantic

## AI & Matching Logic

- LLM / Semantic Profile Matching
- Multi-Criteria Filtering Engine

## Frontend

- Streamlit

## Development Tools

- Visual Studio Code
- Git

---

# 📂 Project Structure

```text
Student-Opportunities-Finder/
│
├── app.py
│     Streamlit student opportunity explorer UI
│
├── main.py
│     FastAPI backend server & matching endpoints
│
├── requirements.txt
│     Project dependencies
│
├── .gitignore
│     Git ignore rules
│
└── README.md
```

*(Note: Upload your `app.py`, `main.py`, and `requirements.txt` files to match your local project folder.)*

---

# ⚙ Installation

## 1. Install dependencies

```bash
pip install -r requirements.txt
```

## 2. Configure environment variables

Set your API keys in a `.env` file if using external LLM or search providers:

```env
OPENAI_API_KEY=your_api_key_here
```

---

# ▶ Run Application

## Step 1: Start the FastAPI backend

```bash
uvicorn main:app --reload
```

## Step 2: Start the Streamlit frontend

```bash
streamlit run app.py
```

The application will open in your browser.

---

# 🔄 System Workflow

```text
Student Profile & Preferences
        ↓
Streamlit Frontend Request
        ↓
FastAPI Validation & Filtering
        ↓
AI Relevance & Eligibility Matching
        ↓
Structured Opportunity Cards
        ↓
Streamlit Dashboard Display
```

---

# 📊 System Evaluation

The platform performance is evaluated using:

## Match Relevance

Verifies that recommended opportunities align with the student's academic background and skills.

---

## Filter Accuracy

Ensures accurate filtering across opportunity types, locations, and eligibility rules.

---

## Response Latency

Measures FastAPI turnaround time from profile submission to opportunity display.

---

# 🌐 Repository Visibility

This is a **Public Repository**.

The source code, FastAPI backend, and Streamlit discovery interface are open for portfolio review and demonstration.

---

# 🚀 Future Improvements

Future upgrades:

- Live web scraping & API feeds from global scholarship and internship portals
- Automated deadline reminder notifications via email
- Resume/CV PDF upload for automatic skill extraction and matching
- AI cover letter & statement-of-purpose drafting assistant
- Cloud deployment with Docker
- Student accounts with saved opportunity trackers

---

# 👨‍💻 Developed By

>>> Public Project >>> FastAPI + Streamlit Application Built ❤️ by <a href="https://github.com/IleeshaUdari"><strong>M.G.Ileesha Udari Sasmitha</strong></a>
````[cite: 11]
