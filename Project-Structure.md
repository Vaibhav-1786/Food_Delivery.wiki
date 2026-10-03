```text
Food_Delivery-main/
├── backend/
│   ├── app.py
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── pages/customer/
│       ├── pages/restaurant/
│       ├── pages/admin/
│       ├── pages/auth/
│       ├── components/
│       ├── services/
│       └── hooks/
├── database/
│   ├── schema.sql
│   ├── migrations/
│   └── seed.sql
├── SECURITY.md
└── README.md
```

## Backend route modules

The repository contains **48 route modules**. Representative domains include:

- `__init__`
- `address_routes`
- `admin_analytics_routes`
- `admin_authority_routes`
- `admin_dispute_routes`
- `admin_fraud_routes`
- `admin_loyalty_routes`
- `admin_pass_routes`
- `admin_promotion_routes`
- `admin_referral_routes`
- `admin_routes`
- `admin_subscription_routes`
- `ai_routes`
- `allergen_routes`
- `auth_routes`
- `cart_routes`
- `chef_special_routes`
- `combo_routes`
- `customer_routes`
- `dispute_routes`
- `favorite_routes`
- `flash_sale_routes`
- `food_routes`
- `game_routes`
- `group_order_routes`
- `kitchen_routes`
- `location_routes`
- `loyalty_routes`
- `meal_planner_routes`
- `mood_routes`
- `nutrition_routes`
- `order_routes`
- `packing_proof_routes`
- `pass_routes`
- `payment_routes`
- `photo_reorder_routes`
- `recipe_routes`
- `referral_routes`
- `reorder_routes`
- `restaurant_routes`
- `review_routes`
- `scheduled_order_routes`
- `self_authority_routes`
- `sponsored_routes`
- `streak_routes`

## Services

The `backend/services` layer contains **30 service modules**, keeping business logic separate from HTTP route definitions.

## Frontend page groups

- Customer pages: **24** files
- Restaurant pages: **11** files
- Admin pages: **17** files
- Authentication pages: **7** files

## Database migrations

There are **15** SQL migration files in `database/migrations/`. They should be applied in numeric order as described by the project README.
