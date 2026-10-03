## Razorpay

The backend creates payment orders and verifies Razorpay signatures server-side. The secret key must never be exposed to the frontend.

## Google Sign-In

The application uses a Google Client ID shared through backend/frontend environment configuration. The backend verifies the token audience.

## SMTP Email OTP

Registration email verification and forgot-password flows can use SMTP. OTPs are hashed before persistence and are purpose-scoped.

## Mobile OTP

The repository supports a debug mode for local testing. A production SMS provider must be connected before relying on real SMS verification.

## OpenRouter

The AI assistant and recipe-to-order features use an OpenAI-compatible chat completions endpoint through OpenRouter. The API key remains server-side.
