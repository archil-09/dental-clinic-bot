# 🦷 DentBot — WhatsApp Dental Clinic Assistant
 
A WhatsApp chatbot for dental clinics that answers patient questions from the clinic's own documents (RAG) and handles the full appointment lifecycle — booking, rescheduling, cancelling, status checks, and automated reminders — all inside a normal WhatsApp chat.
 
## Features
 
- **Answers questions from your clinic's knowledge base.** Treatments, pricing, timings, policies, and FAQs are loaded from a Word document and retrieved with a RAG pipeline, so replies are grounded in your content rather than the model's guesses.
- **Conversational appointment booking.** A guided multi-step flow collects name, treatment, date, and time, validating the date and time formats along the way.
- **Reschedule, cancel, and check status.** Patients manage their appointment by phone number, with no login or app needed.
- **Automatic reminders.** A background scheduler sends appointment reminders over WhatsApp.
- **Natural-language intent detection.** Free-form messages such as "I want to book a cleaning" are routed to the right flow; anything else falls through to the RAG assistant.
- **Duplicate-message protection.** Message IDs are recorded so WhatsApp webhook retries never trigger the same action twice.
- **Docker-ready.** Ships with a Dockerfile that serves the app with Gunicorn.
 
## How It Works
 
```
 WhatsApp user
      │  message
      ▼
 Meta WhatsApp Cloud API ──► POST /webhook (Flask)
                                   │
                         duplicate check (message ID)
                                   │
                           process_message()
                  ┌────────────────┼──────────────────┐
                  ▼                ▼                  ▼
          active session?    intent detection     greeting / "yes"
       (booking / reschedule)  (LLM via Groq)
                  │                │
                  │      ┌─────────┼───────────┬───────────┐
                  ▼      ▼         ▼           ▼           ▼
               flow   book    reschedule     cancel     other
              steps    │          │            │           │
                       └── appointment module ─┘           ▼
                                                     RAG: Chroma + Groq
                                   │                       │
                                   ▼                       ▼
                          reply sent via WhatsApp Cloud API
```
 
1. Meta forwards each incoming WhatsApp message to the `/webhook` endpoint.
2. If the user is mid-flow (for example, partway through booking), their message goes straight to that flow.
3. Otherwise the message's intent is detected: `book`, `reschedule`, `cancel`, `status`, or a general question.
4. General questions are answered by the RAG pipeline: the clinic document is chunked and embedded into ChromaDB, relevant chunks are retrieved, and a Groq-hosted LLM writes the reply.
5. A background scheduler checks stored appointments and sends reminders.
 
## Tech Stack
 
| Layer | Technology |
|---|---|
| Web framework | Flask, served by Gunicorn |
| LLM | Groq (`langchain-groq`) |
| Document loading | Docling (`langchain-docling`) |
| Embeddings | Hugging Face (`langchain-huggingface`) |
| Vector store | ChromaDB (`langchain-chroma`) |
| Messaging | WhatsApp Business Cloud API (via `requests`) |
| Reminders | `schedule` |
| Config | `python-dotenv` |
| Container | Docker (Python 3.13-slim) |
 
## Project Structure
 
```
dental-clinic-bot/
├── app.py                # Flask webhook: message routing, booking and reschedule flows
├── main.py               # Auxiliary entry point
├── src/
│   ├── rag.py            # Document loading, retrieval, answer generation, intent detection
│   ├── appointment.py    # Book / reschedule / cancel / lookup, date and time validation
│   ├── whatsapp.py       # Sends messages through the WhatsApp Cloud API
│   └── reminder.py       # Background reminder scheduler
├── data/
│   └── Dental_Clinic_RAG_Documents.docx   # Clinic knowledge base used for RAG
├── appointments/         # Appointment storage and processed message IDs
├── chroma_db/            # Persisted vector store
├── Dockerfile
├── requirements.txt
└── .env                  # Your secrets (not committed)
```
 
## Getting Started
 
### Prerequisites
 
- Python 3.10 or newer (the Docker image uses 3.13)
- A [Groq API key](https://console.groq.com/)
- A [Meta developer account](https://developers.facebook.com/) with a WhatsApp Business app set up (phone number ID and access token)
- A public HTTPS URL for the webhook (for local development, a tunnel such as [ngrok](https://ngrok.com/))
 
### 1. Clone and install
 
```bash
git clone https://github.com/archil-09/dental-clinic-bot.git
cd dental-clinic-bot
 
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
 
pip install -r requirements.txt
```
 
### 2. Configure environment variables
 
Create a `.env` file in the project root:
 
```env
# Webhook verification (you choose this value; it must match what you enter in Meta)
VERIFY_TOKEN=your_custom_verify_token
 
# Groq LLM
GROQ_API_KEY=your_groq_api_key
 
# WhatsApp Cloud API
# NOTE: confirm these two names against src/whatsapp.py
WHATSAPP_TOKEN=your_permanent_access_token
PHONE_NUMBER_ID=your_whatsapp_phone_number_id
 
# Optional: port for local runs (defaults to 5000)
PORT=5000
```
 
### 3. Add your clinic's knowledge
 
Edit or replace `data/Dental_Clinic_RAG_Documents.docx` with your clinic's details: services, prices, opening hours, location, policies, and FAQs. The bot loads this file at startup, so restart the app after changing it.
 
### 4. Run locally
 
```bash
python app.py
```
 
Check that the server is up:
 
```bash
curl http://localhost:5000/
# {"status": "DentBot is running! 🦷"}
```
 
### 5. Connect WhatsApp
 
1. Expose your local server, e.g. `ngrok http 5000`.
2. In the Meta developer dashboard, open **WhatsApp → Configuration**.
3. Set the **Callback URL** to `https://<your-public-url>/webhook` and the **Verify token** to the `VERIFY_TOKEN` from your `.env`.
4. Subscribe to the **messages** webhook field.
5. Send a message to your WhatsApp Business number — the bot should reply.
 
## Docker
 
```bash
docker build -t dentbot .
docker run -d --name dentbot -p 8080:8080 --env-file .env dentbot
```
 
The container serves the app with Gunicorn on port `8080` (120-second timeout to allow for model loading and LLM calls). Mount `appointments/` and `chroma_db/` as volumes if you want data to survive container rebuilds:
 
```bash
docker run -d -p 8080:8080 --env-file .env \
  -v $(pwd)/appointments:/app/appointments \
  -v $(pwd)/chroma_db:/app/chroma_db \
  dentbot
```
 
## Usage
 
Patients just message the clinic's WhatsApp number:
 
```
Patient: Hi
Bot:     👋 Hello! Welcome to our dental clinic.
         I can help you:
         📅 Book an appointment
         🔄 Reschedule or cancel
         ❓ Answer questions about treatments
 
Patient: I'd like to book an appointment
Bot:     I'd love to help you book an appointment! 😊
         First, what's your full name?
 
Patient: Riya Sharma
Bot:     Nice to meet you, Riya Sharma! 😊
         What treatment are you looking for?
 
Patient: Teeth whitening
Bot:     Great choice! 🦷  What date would you prefer? (YYYY-MM-DD)
 
Patient: 2026-06-20
Bot:     Perfect! What time works for you? (HH:MM AM/PM)
 
Patient: 10:30 AM
Bot:     ✅ Appointment confirmed ...
```
 
| Patient says | What happens |
|---|---|
| "book", "I need an appointment" | Starts the booking flow |
| "reschedule" | Looks up the existing appointment and asks for a new date and time |
| "cancel" | Cancels the patient's appointment |
| "status", "my appointment" | Shows the current appointment |
| Anything else ("How much is a root canal?") | Answered by the RAG assistant from the clinic document |
 
**Input formats:** dates as `YYYY-MM-DD`, times as `HH:MM AM/PM`.
 
## API Endpoints
 
| Method | Path | Purpose |
|---|---|---|
| `GET` | `/` | Health check |
| `GET` | `/webhook` | WhatsApp webhook verification (checks `hub.verify_token`) |
| `POST` | `/webhook` | Receives incoming WhatsApp messages |
 
## Customization
 
- **Clinic content:** update the `.docx` in `data/`, then restart.
- **Treatments list, greetings, and prompts:** edit the message strings in `app.py` and the prompts in `src/rag.py`.
- **Model:** change the Groq model name in `src/rag.py`.
- **Reminder timing:** adjust the schedule in `src/reminder.py`.
 
## Known Limitations
 
- Conversation state is held in memory, so active booking flows are lost on restart and aren't shared across multiple Gunicorn workers.
- Appointments are stored in local files, not a database, and there is no slot-conflict or clinic-hours validation beyond format checks.
- Only plain text messages are handled; images, voice notes, and other message types are ignored.
 
## Roadmap Ideas
 
- Move appointments and sessions to a database (SQLite/PostgreSQL) or Redis
- Slot availability and double-booking prevention
- Doctor selection and multi-clinic support
- Admin dashboard for viewing and managing appointments
- Multilingual replies
 
## Contributing
 
Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you'd like to change.
 
## License
 
<!-- Add a LICENSE file to the repo and name it here, e.g. MIT. -->
No license specified yet.
 
---
 
*Built by [archil-09](https://github.com/archil-09).*
 
