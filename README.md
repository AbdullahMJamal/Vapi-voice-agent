# AI Voice Agent for Appointment Automation

An end-to-end, autonomous AI voice agent designed to handle customer calls, schedule appointments, and interact with a database in real-time. This project leverages **Vapi** for the conversational AI frontend and **FastAPI (Python)** for the backend infrastructure, offering a robust foundation for building scalable AI automation tools and SaaS products.

## Features

* **Natural Voice Interaction:** Uses Vapi's conversational AI (e.g., GPT-4o and realistic TTS models) to speak with users naturally over the phone.
* **Autonomous Scheduling:** The agent can independently check availability, book slots, and cancel appointments.
* **Database Integration:** Real-time read/write operations using SQLAlchemy and SQLite.
* **Custom Tool Calling:** The AI triggers specific backend API endpoints to perform actions:
  * `Schedule Appointment`
  * `Cancel Appointment`
  * `Check Doctor Availability`
* **Streamlit Testing UI:** Includes a lightweight Streamlit dashboard for testing database operations locally without making live phone calls.

## Architecture

1. **Frontend (Vapi.ai):** Handles the telephony, speech-to-text, LLM processing, and text-to-speech.
2. **Tunnel (Ngrok):** Exposes the local FastAPI server to the internet so Vapi can securely send HTTP requests to the custom tools.
3. **Backend (FastAPI):** Receives tool calls, validates data contracts using Pydantic, and executes the core business logic.
4. **Database (SQLite):** Stores the appointment records (Patient Name, Reason, Start Time, Cancelled Status).

## Prerequisites

* **Python 3.9+**
* **UV** (The lightning-fast Python package manager)
* **Ngrok** account and CLI installed on your machine
* **Vapi.ai** account (The free tier provides trial credits)

## Setup & Installation

**1. Clone the repository and initialize the environment**
```bash
git clone [https://github.com/AbdullahMJamal/ai-voice-agent-fastapi.git](https://github.com/AbdullahMJamal/ai-voice-agent-fastapi.git)
cd ai-voice-agent-fastapi
uv init
```

**2. Install Dependencies**
```bash
uv add fastapi uvicorn sqlalchemy pydantic streamlit
```

**3. Initialize the Database**
Run the database script to generate the `appointments_db.db` file.
```bash
uv run database.py
```

## 💻 Running the Application

This project requires running the backend server, exposing it via Ngrok, and configuring Vapi to talk to it.

**1. Start the FastAPI Backend**
```bash
uv run backend.py
```
*The server will start locally on port 4444 (e.g., `http://127.0.0.1:4444`).*

**2. Expose the Server with Ngrok**
Open a new terminal window and run:
```bash
ngrok http 4444
```
*Copy the generated forwarding URL (e.g., `https://<random-string>.ngrok-free.app`).*

**3. Configure Vapi**
* Log into the Vapi Dashboard.
* Create a new Blank Assistant.
* Add a Custom Tool (API Request) for each endpoint (`/schedule_appointment`, `/cancel_appointment`, `/list_appointments`).
* Paste your Ngrok URL into the tool's Server URL field.
* Define the parameters (Patient Name, Reason, Date) exactly as specified in the Pydantic data contracts inside the backend code.

**4. (Optional) Run the Streamlit Testing UI**
Open a third terminal window to launch the test dashboard:
```bash
uv run streamlit run dummy_frontend.py
```

## 📝 API Endpoints (FastAPI)

* `POST /schedule_appointment`: Accepts patient details and writes a new row to the SQLite database.
* `POST /cancel_appointment`: Finds an existing appointment by patient name and date, updating the `cancelled` boolean to `True`.
* `GET /list_appointments`: Fetches all non-cancelled appointments for a specific date.


```


# Vapi-voice-agent
