# 🛡️ ScamShield AI

> An AI-powered honeypot that lures scammers, extracts fraud intelligence, and fights back — powered by FastAPI & LLMs.

![Python](https://img.shields.io/badge/Python-3.9+-blue?style=flat-square&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green?style=flat-square&logo=fastapi)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-orange?style=flat-square&logo=openai)
![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)

---

## 🚀 What is ScamShield AI?

**ScamShield AI** is an intelligent honeypot system that automatically detects scam attempts, deploys AI-driven personas to engage fraudsters, and extracts actionable intelligence — all in real time.

Instead of simply blocking scammers, ScamShield **lures them in**, keeps them engaged, and silently collects critical fraud data like UPI IDs, phone numbers, phishing links, and bank account numbers.

---

## ✨ Features

- 🔍 **Real-time Scam Detection** — Hybrid AI detection engine analyzes every incoming message
- 🎭 **Dynamic AI Personas** — Deploys victim or neutral personas to keep scammers engaged
- 🧠 **Intelligence Extraction** — Automatically extracts UPI IDs, phone numbers, phishing links & bank accounts
- 📡 **Automated Callbacks** — Sends extracted intelligence reports via GUVI callback integration
- ⏱️ **Idle Timeout Handling** — Finalizes sessions even when scammers go silent
- 🔐 **API Key Authentication** — Secured endpoints with `x-api-key` header validation

---

## 🏗️ Architecture

```
Incoming Message
      │
      ▼
┌─────────────────┐
│  Scam Detection  │  ← Hybrid AI (LLM + keyword analysis)
└────────┬────────┘
         │
    Is Scam?
    ┌─────┴──────┐
   Yes           No
    │             │
    ▼             ▼
Victim        Neutral      ← AI Persona Selection
Persona       Persona
    │             │
    └──────┬──────┘
           │
           ▼
   ┌───────────────┐
   │  Intelligence  │  ← Extract UPI, Phone, Links, Bank Accounts
   │  Extraction    │
   └───────┬───────┘
           │
           ▼
   ┌───────────────┐
   │ GUVI Callback  │  ← Report intelligence to platform
   └───────────────┘
```

---

## 📁 Project Structure

```
ScamShield-AI/
│
├── app/
│   ├── main.py                      # FastAPI entry point
│   ├── schemas.py                   # Pydantic models & data schemas
│   │
│   ├── api/
│   │   └── honeypot_handler.py      # Main controller & route logic
│   │
│   ├── agents/
│   │   ├── scam_detector_agent.py   # Scam classification agent
│   │   ├── persona_agent.py         # Victim/neutral persona agent
│   │   └── extraction_agent.py      # Intelligence extraction agent
│   │
│   ├── tools/
│   │   ├── detection_tools.py       # Hybrid scam detection tools
│   │   └── extraction_tools.py      # UPI/phone/link extraction tools
│   │
│   ├── memory/
│   │   └── session_store.py         # Session state & conversation history
│   │
│   ├── callbacks/
│   │   └── guvi_callback.py         # GUVI platform callback integration
│   │
│   └── utils/
│       ├── constants.py             # App-wide constants & config
│       └── helpers.py               # Shared utility functions
│
├── demo_conversation.py             # Demo scam conversation script
├── demo_non_scam.py                 # Demo non-scam conversation script
├── requirements.txt                 # Python dependencies
├── test_api_key.py                  # API key test script
└── .env                             # Environment variables (not committed)
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/Sradha2474/ScamShield-AI.git
cd ScamShield-AI
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure environment variables
Create a `.env` file in the root directory:
```env
OPENAI_API_KEY=your_openai_api_key_here
HONEYPOT_API_KEY=your_secret_api_key_here
SCAM_IDLE_TIMEOUT_S=90
NON_SCAM_MAX_MESSAGES=3
SCAM_MAX_MESSAGES=20
SCAM_TARGET_SCAMMER_TURNS=10
INTEL_MIN_CATEGORIES=2
SCAM_MIN_SCAMMER_TURNS=4
```

### 4. Run the server
```bash
uvicorn app.main:app --reload
```

The API will be available at `http://localhost:8000`

---

## 📡 API Usage

### Health Check
```http
GET /
```
**Response:**
```json
{ "status": "ok", "message": "honeypot-agent-active" }
```

---

### Send Message to Honeypot
```http
POST /honeypot
Headers: x-api-key: your_secret_api_key
```

**Request Body:**
```json
{
  "sessionId": "session_123",
  "message": {
    "sender": "scammer",
    "text": "Your account has been blocked. Send OTP to verify.",
    "timestamp": 1700000000
  },
  "conversationHistory": [],
  "metadata": {}
}
```

**Response:**
```json
{
  "status": "success",
  "reply": "Oh no! What do I need to do?",
  "sessionId": "session_123",
  "is_scam": true,
  "scam_type": "phishing",
  "confidence": 0.95,
  "persona": "victim_elderly",
  "intelligence": {
    "phoneNumbers": ["+91XXXXXXXXXX"],
    "upiIds": ["scammer@upi"],
    "phishingLinks": ["http://fake-bank.com"],
    "bankAccounts": [],
    "suspiciousKeywords": ["otp", "account blocked", "verify"]
  },
  "agent_active": true
}
```

---

## 🧪 Running Demo Scripts

Test a simulated scam conversation:
```bash
python demo_conversation.py
```

Test a non-scam conversation:
```bash
python demo_non_scam.py
```

---

## 🔧 Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | — | Your OpenAI API key |
| `HONEYPOT_API_KEY` | — | Secret key for API authentication |
| `SCAM_IDLE_TIMEOUT_S` | `90` | Seconds before idle scam session is closed |
| `NON_SCAM_MAX_MESSAGES` | `3` | Max messages before confirming non-scam |
| `SCAM_MAX_MESSAGES` | `20` | Hard cap on total messages per scam session |
| `SCAM_TARGET_SCAMMER_TURNS` | `10` | Target scammer turns before termination |
| `INTEL_MIN_CATEGORIES` | `2` | Minimum intel categories before ending session |
| `SCAM_MIN_SCAMMER_TURNS` | `4` | Minimum scammer turns before termination |

---

## 🛠️ Built With

- [FastAPI](https://fastapi.tiangolo.com/) — High-performance Python web framework
- [OpenAI GPT-4](https://openai.com/) — LLM for detection, persona, and extraction
- [LangChain](https://www.langchain.com/) — Agent and chain orchestration
- [Pydantic](https://docs.pydantic.dev/) — Data validation and serialization
- [Python-dotenv](https://pypi.org/project/python-dotenv/) — Environment variable management

---

## 📊 How Intelligence Extraction Works

When a scam is detected, ScamShield AI automatically extracts:

| Category | Examples |
|----------|---------|
| 📞 Phone Numbers | `+91XXXXXXXXXX` |
| 💸 UPI IDs | `fraudster@okicici` |
| 🔗 Phishing Links | `http://fake-bank-login.com` |
| 🏦 Bank Accounts | Account numbers shared by scammer |
| ⚠️ Suspicious Keywords | `otp`, `urgent`, `verify`, `send money` |

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## ⭐ Show Your Support

If you found this project helpful, please consider giving it a ⭐ on GitHub!

---

<p align="center">Made with ❤️ to fight fraud</p>
