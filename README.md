# VaniCyberKavach (वाणी-साइबरकवच)

An autonomous reverse-honeypot voice agent that intercepts Indian "Digital Arrest" and financial extortion calls, engages scammers using a panicked elderly Hindi decoy persona, and extracts mule payment handles into structured law-enforcement dockets. Built on a Python/Streamlit pipeline powered by Sarvam AI's Indic speech-to-text, conversational LLM, and neural voice synthesis APIs.

---

## Impact & Highlights

- **Active Social-Engineering Inversion:** Replaces passive spam alerts with an adversarial decoy loop (`sarvam-105b-conversations`, `temperature: 0.3`) that stalls callers in colloquial Hindi and extracts mule bank accounts, IFSC codes, and UPI IDs into structured JSON telemetry.
- **Calibrated Indic Voice Pipeline with Fault Tolerance:** Chains `saaras:v1` (`hi-IN`) speech recognition with `bulbul:v3` synthesis (`22.05 kHz` WAV, `pitch: -0.1`, `pace: 0.88`) and a deterministic fallback engine (`generate_heuristic_counter_intel`) so threat scoring and bait generation remain operational even during API latency spikes.
- **Dual-Runtime Architecture & Audit Dockets:** Includes both a Streamlit UI (`app.py`) and a lightweight zero-framework HTTP server (`server.py` on port `8501`) that compiles extracted deception tactics and transcripts into downloadable I4C / 1930-formatted incident dockets with a 64-bit hex evidence hash.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Platform & Runtime** | Python 3.10+, Standard Library `http.server`, `python-dotenv`, `Pillow` |
| **Application & Frontend** | Streamlit (`>=1.35.0`), Custom HTML5 / CSS3 / Vanilla JS (`server.py`), REST over HTTP (`requests`) |
| **Core AI & Speech APIs** | Sarvam AI `saaras:v1` (Indic ASR), `sarvam-105b-conversations` (Threat & Persona LLM), `bulbul:v3` (Neural TTS) |

---

## Architecture

```text
Incoming Call Audio / Transcript
        │
        ▼
[ Sarvam Saaras v1 ASR ]          ──► Hindi / Hinglish transcription (hi-IN)
        │
        ▼
[ Sarvam-105B Reasoning Engine ]  ──► Threat score, deception tactics, mule extraction & decoy reply
        │                             (with deterministic heuristic fallback on timeout)
        ▼
[ Sarvam Bulbul v3 TTS ]          ──► 22.05 kHz expressive elderly voice synthesis (speaker: ratan)
        │
        ▼
[ I4C / 1930 Docket Generator ]   ──► Structured incident report + evidence hash
```

---

## Repository Structure

```text
vani-cyber-kavach/
├── app.py              # Full Streamlit dashboard (mic/upload/scenarios, Saaras, 105B, Bulbul v3, docket export)
├── server.py           # Lightweight stdlib HTTP server (port 8501) with custom cyber-defense UI
├── requirements.txt    # Python dependencies
├── .gitignore          # Standard Python + secrets/IDE ignore rules
└── README.md
```

---

## Quickstart

```bash
# 1. Clone the repository
git clone https://github.com/glADIatorADI/vani-cyber-kavach.git
cd vani-cyber-kavach

# 2. Create a virtual environment and install dependencies
python -m venv venv
.\venv\Scripts\activate        # Windows (use `source venv/bin/activate` on Linux/macOS)
pip install -r requirements.txt

# 3. Configure your Sarvam AI API key (never commit .env)
echo SARVAM_API_KEY=your_sarvam_api_key_here > .env

# 4. Launch either runtime
streamlit run app.py            # Streamlit UI (reads .env or st.secrets)
python server.py                # Lightweight stdlib HTTP server at http://localhost:8501
```
