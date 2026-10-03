The project README and `SECURITY.md` emphasize server-side protection for sensitive workflows.

## Authentication

- Passwords are hashed with bcrypt.
- JWTs carry role information.
- Sensitive routes enforce role requirements in the backend.
- Password-reset and OTP workflows use short-lived verification mechanisms.

## Financial integrity

Wallet balances and debits are calculated server-side. Clients cannot directly choose their own wallet balance.

Razorpay payment signatures are verified server-side before a payment is treated as valid.

## Reward integrity

Game rewards are generated server-side and protected so a completed session cannot be paid multiple times.

## Multi-tenant restaurant safety

Restaurant operations verify that the requested resource belongs to the authenticated restaurant.

## Deployment rules

- Do not commit `.env` files.
- Do not expose SMTP, Razorpay or AI secrets in Vite variables.
- Replace development credentials before public deployment.
- Review `SECURITY.md` before production deployment.