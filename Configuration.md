Configuration is environment-driven. Start from `backend/.env.example` and `frontend/.env.example`.

## Backend configuration areas

- MySQL host, port, user, password and database
- `SECRET_KEY` and `JWT_SECRET_KEY`
- Google Client ID
- Razorpay key ID and secret
- OpenRouter API key/model/base URL
- SMTP host, port, username and password
- Email enable/disable flag
- OTP expiry, attempt and resend settings
- Frontend URL

## Frontend configuration areas

- API base URL
- Google Client ID

## Local-development behavior

The README documents a SQLite fallback when database environment variables are absent. This is useful for booting the application quickly, while the supported production schema/migration path targets MySQL.

> Never commit `.env` files or real credentials. Keep secrets server-side whenever possible.
