# 🍔 Quickbite — Food Delivery Wiki

Welcome to the project documentation for **Quickbite**, a full-stack food delivery platform with separate Customer, Restaurant, and Admin portals.

## Overview

Quickbite is built with React/Vite on the frontend, Python/Flask on the backend, and MySQL for persistence. The platform includes standard ordering as well as loyalty, referrals, group ordering, meal planning, subscriptions, flash/surplus deals, disputes, fraud detection, analytics, and AI-assisted flows.

## Documentation

- [Features](Features)
- [Tech Stack](Tech-Stack)
- [Architecture](Architecture)
- [Project Structure](Project-Structure)
- [Setup and Installation](Setup-and-Installation)
- [Configuration](Configuration)
- [Roles and Access](Roles-and-Access)
- [API Overview](API-Overview)
- [Integrations](Integrations)
- [Security](Security)
- [Quick Walkthrough](Quick-Walkthrough)
- [Troubleshooting](Troubleshooting)
- [Contributing](Contributing)

## Main Portals

| Portal | Purpose |
|---|---|
| Customer | Discover food, order, pay, track orders, manage wallet/loyalty and use advanced features |
| Restaurant | Manage menu, offers, orders, kitchen state and restaurant subscriptions |
| Admin | Platform governance, approvals, customers, payments, disputes, fraud and analytics |

## Core runtime

- Frontend: React + Vite
- Backend: Python 3.10+ + Flask REST API
- Database: MySQL 8+
- Authentication: JWT + bcrypt + role-based backend protection
