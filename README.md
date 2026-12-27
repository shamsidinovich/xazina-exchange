# XAZINA — Demo project scaffold

Telegram-first digital asset service prototype for Uzbekistan.

## Current scope
- Telegram bot skeleton (aiogram 3)
- FastAPI backend health endpoint
- PostgreSQL-ready configuration
- Role model: owner and manually invited operators
- Phone verification interface placeholder
- RU / Uzbek Latin / Uzbek Cyrillic localization files
- Demo mode enabled by default

## Important safety boundaries
This scaffold is for development and sandbox testing only. It does not process real payments,
hold customer funds, transfer crypto, or buy/sell user-owned Telegram Stars.
Do not add real card details or collect real customer payments in demo mode.
Before any live crypto service, obtain Uzbek legal advice and all required licenses/approvals.
For Telegram Stars, implement only flows permitted by current Telegram rules and official APIs.

## Quick start
1. Copy `.env.example` to `.env`.
2. Add your Telegram bot token and your Telegram numeric user ID as `OWNER_TELEGRAM_ID`.
3. Create a virtual environment and install dependencies:
   `pip install -r requirements.txt`
4. Start PostgreSQL (optional for the first bot skeleton) with:
   `docker compose up -d db`
5. Run the API:
   `uvicorn app.api:app --reload`
6. In another terminal run the bot:
   `python -m app.bot`

The phone verification module is intentionally a stub. Choose an SMS provider and implement
rate limits, OTP expiry, abuse prevention, consent, and secure phone-number handling before use.

## Project structure
- `app/bot.py` — Telegram bot entry point
- `app/api.py` — FastAPI service
- `app/config.py` — environment settings
- `app/i18n/` — three language dictionaries
- `app/services/phone_verification.py` — test-only OTP placeholder
- `app/services/operator_access.py` — owner-managed operator access skeleton
- `app/db/` — SQLAlchemy base and models
- `docs/` — architecture and workflow notes
