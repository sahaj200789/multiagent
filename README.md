# AI Multi-Agent Fitness & Nutrition System

An advanced AI-powered multi-agent orchestration system built using LangGraph, LangChain, and Gemini AI for generating personalized fitness and nutrition plans with automated safety auditing.

---

# Project Overview

This project simulates a collaborative AI healthcare and fitness platform where multiple specialized agents work together to generate:

* Personalized workout plans
* Customized nutrition plans
* Safety-reviewed recommendations
* Professional wellness reports

The system uses a graph-based orchestration workflow powered by LangGraph.

---

# Features

## Multi-Agent Architecture

The system contains specialized AI agents:

| Agent                 | Responsibility                     |
| --------------------- | ---------------------------------- |
| Orchestrator Agent    | Controls workflow routing          |
| Fitness Coach Agent   | Generates workout plans            |
| Dietitian Agent       | Creates nutrition plans            |
| Research Critic Agent | Performs medical & safety auditing |
| Aggregator Agent      | Compiles final client report       |

---

## Safety-Aware Planning

The system supports:

* Injury-aware workout modification
* Allergy-aware nutrition planning
* Fatigue-based deload recommendations
* Research-backed safety checks

---

## Retry & Recovery Logic

Built-in resilience includes:

* Gemini API rate-limit handling
* Automatic retries
* Graceful node failure handling
* Fallback reporting

---

## Tool Integration

Custom tools are integrated for:

### Exercise Database Tool

Returns safe exercises based on:

* Injuries
* Equipment
* Movement restrictions

### Health Research Tool

Provides external research notes for:

* Exercise safety
* Injury management
* Allergy compliance

---

# Tech Stack

## Core Technologies

* Python
* LangGraph
* LangChain
* Gemini 1.5 Flash
* Google Generative AI API

---

# Project Structure

```bash id="c8qu5t"
project/
│
├── app.py
├── requirements.txt
├── .env
├── README.md
│
├── agents/
│   ├── orchestrator.py
│   ├── coach.py
│   ├── dietitian.py
│   ├── critic.py
│   └── aggregator.py
│
├── tools/
│   ├── exercise_db.py
│   └── research_tool.py
│
└── workflows/
    └── graph.py
```

---

# Installation

## 1. Clone Repository

```bash id="n4d8tl"
git clone <your-repository-url>
cd project-name
```

---

## 2. Create Virtual Environment

### Windows

```bash id="pmk28i"
python -m venv venv
venv\\Scripts\\activate
```

### Linux / Mac

```bash id="p5c5ec"
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash id="h32bff"
pip install -r requirements.txt
```

---

# Required Packages

```txt id="80s9go"
langgraph
langchain
langchain-google-genai
google-generativeai
typing_extensions
python-dotenv
```

---

# Environment Setup

Create a `.env` file:

```env id="e97mkl"
GEMINI_API_KEY=your_api_key_here
```

Or export manually:

### Linux / Mac

```bash id="45vbrp"
export GEMINI_API_KEY="your-key"
```

### Windows

```powershell id="c5m4h5"
set GEMINI_API_KEY=your-key
```

---

# Running the Application

```bash id="jchizd"
python app.py
```

---

# Workflow Execution

The system executes the following workflow:

```text id="x8ov9h"
Orchestrator
    ↓
Fitness Coach
    ↓
Dietitian
    ↓
Research Critic
    ↓
Aggregator
    ↓
Final Report
```

---

# Example Input State

```python id="8rjlwm"
initial_client_state = {
    "user_profile": {
        "age": 52,
        "goal": "hypertrophy & athletic longevity"
    },
    "current_fatigue": 4,
    "constraints": [
        "acute right shoulder injury"
    ],
    "allergies": [
        "peanut allergy",
        "severe dairy intolerance"
    ]
}
```

---

# Example Output

The system generates:

* Workout recommendations
* Nutrition plans
* Safety analysis
* Professional wellness report

Example sections:

* Strength Training Plan
* Recovery Guidance
* Daily Meal Plan
* Allergy Restrictions
* Coach Notes
* Medical Safety Audit

---

# Key Improvements & Fixes

## Fixed Missing Imports

Added:

* `os`
* `re`
* `time`
* `TypedDict`
* `Literal`

---

## Improved Error Handling

Added:

* Try/except protection
* Graceful fallback outputs
* Retry logic for Gemini API

---

## Fixed LangGraph Routing

Corrected:

* Conditional edge routing
* Retry state handling
* Aggregator flow logic

---

## Added API Rate-Limit Protection

Features:

* Delayed LLM calls
* Exponential backoff
* Retry parsing from API response

---

## Improved System Stability

Added:

* State-safe updates
* Failure recovery
* Tool execution safety

---

# Future Enhancements

Potential future improvements:

* Real exercise database integration
* Wearable device synchronization
* Real-time health monitoring
* Reinforcement learning adaptation
* Vector memory for long-term coaching
* Web dashboard interface
* Mobile app integration

---

# System Architecture

```text id="tt6yrl"
                 ┌─────────────────┐
                 │  Orchestrator   │
                 └────────┬────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
        ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ Fitness     │   │ Dietitian   │   │ Research    │
│ Coach       │   │ Agent       │   │ Critic      │
└──────┬──────┘   └──────┬──────┘   └──────┬──────┘
       │                 │                 │
       └─────────────────┼─────────────────┘
                         ▼
                 ┌─────────────┐
                 │ Aggregator  │
                 └──────┬──────┘
                        ▼
               Final Client Report
```

---

# Use Cases

This system can be adapted for:

* AI fitness coaching
* Sports science platforms
* Rehabilitation planning
* Wellness applications
* Medical exercise systems
* Smart nutrition assistants

---

# Author

Developed using:

* LangGraph
* LangChain
* Gemini AI
* Python

---

# License

This project is for educational and research purposes.

---
