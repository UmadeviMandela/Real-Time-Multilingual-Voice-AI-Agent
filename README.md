# Healthcare Voice Agent - Patient Intake System

A real-time voice-controlled patient intake system built with FastAPI, Next.js, and Google Gemini AI. Enables hands-free appointment booking and patient data collection through natural speech.

<div align="center">
  <img src="Demo/Voice Agent Demo.gif" alt="Healthcare Voice Agent Demo" width="800">
  <p><em>Voice-controlled patient intake form in action</em></p>
</div>

## Core Features

- **Voice-driven form filling** - Natural language patient data entry
- **Real-time processing** - Sub-500ms response times
- **Smart email formatting** - Auto-converts "at" to @, "dot" to .
- **Healthcare-specific fields** - Patient name, contact info, emergency contacts, doctor messages
- **WebSocket communication** - Full-duplex real-time updates
- **Modern UI** - Glass morphism design with animations

## Tech Stack

**Backend:** Python, FastAPI, Pipecat AI, Google Gemini  
**Frontend:** Next.js, React, TypeScript, Tailwind CSS  
**Infrastructure:** Docker, WebSocket

## Quick Setup

### Prerequisites
- Node.js 18+
- Python 3.11+
- Google Gemini API key
- Chrome/Edge browser (for Web Speech API)

### Installation

1. **Clone repository**
```bash
git clone <your-repo>
cd Ultra-Low-Latency-AI-Voice-Agent
```

2. **Set environment variables**
```bash
# Create .env file in project root
echo "GEMINI_API_KEY=your_api_key_here" > .env
```

3. **Run with Docker**
```bash
docker-compose up
```

Access at: http://localhost:3000

### Manual Setup

**Backend:**
```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

## Voice Commands

### Start Appointment
```
"I want to book a doctor's appointment"
"Open patient form"
```

### Patient Information
```
"My name is Michael Lee"
"Patient name Sarah Khan"
```

### Email (Auto-formatted)
```
"Email is john at gmail dot com" → john@gmail.com
"Patient email michael at rate clinic dot com" → michael@clinic.com
```

### Contact Details
```
"Phone number is 555-1234"
"Emergency contact is 555-9876"
```

### Medical Notes
```
"Message for doctor: mild chest pain"
"Tell doctor I need prescription refill"
```

### Submit
```
"Submit patient details"
"Confirm appointment"
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/ws` | WebSocket | Real-time voice communication |
| `/health` | GET | Health check |
| `/form/status` | GET | Current form state |
| `/form/reset` | POST | Clear form data |

## Architecture

```
Voice Input → Web Speech API → WebSocket → FastAPI Backend
                                              ↓
                                    Form Manager (validation)
                                              ↓
                                    Google Gemini AI (NLP)
                                              ↓
                                    WebSocket Response
                                              ↓
                                    Next.js Frontend (UI update)
```

## Email Auto-Formatting

Voice input is automatically cleaned:

| Input | Output |
|-------|--------|
| "at" / "at the rate" / "at rate" | @ |
| "dot" | . |
| "dot com" | .com |
| Spaces | Removed |
| Mixed case | Lowercased |

**Example:**  
`"test AT rate EMAIL DOT com"` → `test@email.com`

## Project Structure

```
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI app
│   │   ├── simple_voice_agent.py # Voice handler
│   │   ├── form_tools.py        # Form manager & validation
│   │   └── config.py            # Environment config
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── VoiceAgent.tsx   # Main interface
│   │   │   ├── FormComponent.tsx # Form display
│   │   │   └── AudioVisualizer.tsx # Waveform
│   │   └── pages/
│   │       └── index.tsx
│   └── package.json
└── docker-compose.yml
```

## Configuration

**Environment Variables (.env):**
```bash
GEMINI_API_KEY=your_key_here
HOST=0.0.0.0
PORT=8000
MAX_LATENCY_MS=500
AUDIO_SAMPLE_RATE=16000
```

## Testing

**Health Check:**
```bash
curl http://localhost:8000/health
```

**Form Status:**
```bash
curl http://localhost:8000/form/status
```

**Voice Test:**
1. Open http://localhost:3000
2. Click "Connect"
3. Say: "I want to book an appointment"
4. Fill fields with voice commands
5. Say: "Submit patient details"

## Deployment

**Production Docker:**
```bash
docker-compose up -d
```

**Scale Services:**
```bash
docker-compose up --scale backend=3 --scale frontend=2 -d
```

## Development

**Install dependencies:**
```bash
# Backend
cd backend && pip install -r requirements.txt

# Frontend
cd frontend && npm install
```

**Run tests:**
```bash
# Backend
pytest backend/app/test_main.py

# Frontend
npm test
```

## Performance

- Voice-to-voice latency: <100ms
- Form field update: <200ms
- WebSocket connection: <500ms setup
- Audio processing: 16kHz streaming

## Security Considerations

- API keys via environment variables
- CORS configured for production
- No persistent data storage (implement as needed)
- Input sanitization on all voice commands
- HTTPS/WSS required for production

## Browser Requirements

- Chrome 25+ or Edge 79+ (Web Speech API)
- Microphone permissions required
- WebSocket support

## Roadmap

- [ ] Multi-language support
- [ ] Voice biometrics for patient ID
- [ ] EHR/EMR system integration
- [ ] HIPAA-compliant storage
- [ ] Insurance information capture
- [ ] Prescription management
- [ ] Appointment scheduling

## Troubleshooting

**Microphone not working:**
- Check browser permissions
- Use Chrome or Edge
- Verify device microphone

**Connection failed:**
- Verify backend is running on port 8000
- Check GEMINI_API_KEY in .env
- Ensure WebSocket isn't blocked by firewall

**Voice not recognized:**
- Speak clearly and naturally
- Wait for "Listening..." indicator
- Check microphone levels
- Try Chrome/Edge if using other browser

## License

MIT

## Credits

Built with Google Gemini, Pipecat AI, FastAPI, and Next.js
