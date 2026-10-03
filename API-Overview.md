The Flask application registers roughly **35 blueprints** and the repository contains **48 route modules**.

## Domain groups

The route layer covers domains including:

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
- `subscription_routes`
- `surplus_routes`
- `wallet_routes`

## Typical request flow

```text
Browser
  ↓
Axios service
  ↓
Flask route / blueprint
  ↓
JWT + role middleware
  ↓
Domain service
  ↓
SQLAlchemy model / external provider
  ↓
JSON response
```

## Sensitive operations

Payment signatures, wallet debits, reward issuance, fraud checks and role-protected operations are validated on the server.

For endpoint-level details, use the corresponding route module in `backend/routes/` as the source of truth; this Wiki intentionally summarizes the API surface without inventing undocumented request/response schemas.
