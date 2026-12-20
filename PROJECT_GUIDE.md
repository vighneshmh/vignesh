# Aavaran — Simple Project Guide

**Aavaran** (*"veil"*) is a privacy-first browser assistant. It lets an AI agent use websites for you (like filling forms or checking pages) **without ever seeing your personal data**.

---

## How It Works (in 4 Steps)

1. **Scans on Your Device**: Three small AI models run directly inside your browser (no data leaves your PC yet) to spot faces, ID cards, names, phone numbers, emails, Aadhaar, PAN, and OTPs.
2. **Hides & Replaces Sensitive Data**:
   - In text, real values are swapped with safe placeholders (for example, `Rahul` → `[NAME_1]`).
   - In screenshots, faces and sensitive boxes are blacked out at the pixel level.
3. **AI Plans the Next Action**: Only the safe, redacted page and placeholders are sent to the AI server, which decides what to click or type (e.g., `type [EMAIL_1]`).
4. **Unmasks Locally**: Your browser replaces `[EMAIL_1]` back with your real email only when typing into the page—so the server never sees your private info.

---

## Project Structure

- `extension/` — Chrome & Firefox browser extension (on-device AI + redaction).
- `server/` — Python FastAPI backend + `/demo/` test pages (bank KYC, inbox, checkout, etc.).
- `eval/` — Automated accuracy, privacy, and speed benchmarks.
- `docs/` — Architecture and API documentation.

---

## Quick Start (Local)

```bash
# 1. Build the browser extension
npm install
npm run fetch-models
npm run build

# 2. Start the Python server
python -m venv .venv
.venv\Scripts\activate      # (Linux/Mac: source .venv/bin/activate)
pip install -r requirements.txt
cp .env.example .env
uvicorn server.app:app --port 8000
```

Then load `dist/` in `chrome://extensions` (**Developer mode → Load unpacked**) and open `http://localhost:8000/demo/`.
