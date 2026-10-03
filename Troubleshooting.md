## Backend does not start

- Confirm Python 3.10+ is installed.
- Activate the virtual environment.
- Run `pip install -r requirements.txt`.
- Check `.env` database and secret settings.

## Database errors

- Create the database from `schema.sql`.
- Apply every migration in numeric order.
- Load `seed.sql` where reference data is required.
- Verify MySQL credentials.

## Frontend cannot reach API

- Confirm Flask is running on port 5000.
- Check the frontend API base configuration.
- Check browser network errors and CORS configuration.

## OTP problems

For local mobile OTP testing, check the documented debug mode. For real email OTP, verify SMTP configuration and email enablement.

## Razorpay errors

If Razorpay keys are missing, the application intentionally reports that payment is not configured rather than pretending a payment succeeded.

## AI features fail

Verify the server-side OpenRouter API key, model and base URL.
