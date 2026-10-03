```text
┌───────────────────────────────┐
│        React + Vite UI        │
│ Customer / Restaurant / Admin │
└───────────────┬───────────────┘
                │ Axios / JSON
                ▼
┌───────────────────────────────┐
│       Flask REST API          │
│ Routes → Middleware → Services│
└───────────────┬───────────────┘
                │ SQLAlchemy
                ▼
┌───────────────────────────────┐
│           MySQL 8             │
│ Schema + incremental migrations│
└───────────────────────────────┘

External services:
Razorpay • Google OAuth • SMTP • OpenRouter • optional SMS provider
```

## Backend layers

1. **Routes** expose REST endpoints and map requests to domain operations.
2. **Middleware** authenticates JWTs and applies role restrictions.
3. **Services** contain reusable domain logic such as wallet, loyalty, pricing, fraud, AI, nutrition and promotions.
4. **Models** represent the relational domain and database state.
5. **Database migrations** incrementally add later platform features.

## Important security boundary

The frontend controls presentation, but authorization is enforced by the Flask API. A token for one role must not be able to call endpoints reserved for another role.
