## Customer

Customer accounts can use food discovery, cart, checkout, orders, addresses, favorites, reviews, wallet, loyalty, referrals, group ordering, meal planning, AI features and related customer services.

## Restaurant

Restaurant accounts manage only their restaurant's operational data, including food, offers, orders, kitchen status and plans. Restaurant onboarding is subject to admin approval.

## Admin

Admins operate platform-level management: restaurant approvals, customer/category/food management, orders/payments, promotions, loyalty, disputes, fraud and analytics.

## Authorization model

Role restrictions are enforced by backend decorators/middleware. The frontend should not be treated as the final security boundary.

Resource ownership is also checked for restaurant-scoped operations so one restaurant cannot edit another restaurant's resources.
