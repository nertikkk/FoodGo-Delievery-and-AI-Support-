# FoodGo **Video Exam (FoodGO)** 
**#[Watch on Youtube](https://youtu.be/O0JmpZPFZUA)**

Food delivery platform with built-in AI customer support. It is a study project about design patterns: every pattern here solves a real task in the system, and a late order opens a support ticket by itself.


![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Tests](https://img.shields.io/badge/tests-56-2ea44f)

| Customer app | Dispatcher |
|---|---|
| ![Customer app](docs/screenshots/customer.jpg) | ![Dispatcher page with a live map](docs/screenshots/dispatcher.jpg) |
| **Operator desk** | **Support channels** |
| ![Operator desk with tickets](docs/screenshots/operator.jpg) | ![Support chat with the handler trace](docs/screenshots/support-chat.jpg) |

## Features

**Delivery**

- Restaurants, menu search and filters, cart, promo codes, favorites and reorder
- Delivery by courier or self-pickup, with live order tracking on a map
- Dynamic delivery price that depends on time, demand and weather
- Couriers that move along real streets (simulation, routes from OSRM)
- Group orders with an invite code, bonus points and the FoodGo Club subscription
- AI meal planner that suggests dishes from the current menu
- Customer and dispatcher pages in Kazakh, Russian, English and Chinese

**Support**

- One inbox for web chat, Telegram and email messages (the last two are simulated)
- A bot that answers "where is my order?" from live order data
- Handover to a human operator when the customer is angry, asks for a person, or the bot is unsure twice in a row
- Automatic ticket and operator alert when an order is late

## Quick start

You need Python 3.11 or newer.

```bash
git clone https://github.com/<your-username>/<repository>.git
cd <repository>
python -m venv .venv
```

Activate the environment:

```bash
.venv\Scripts\Activate.ps1      # Windows PowerShell
source .venv/bin/activate       # macOS / Linux
```

Install and run:

```bash
pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

The database and demo data are created on the first start.

| Page | Address | For |
|---|---|---|
| Customer app | http://127.0.0.1:8000/delivery | ordering and tracking |
| Dispatcher | http://127.0.0.1:8000/dispatch | couriers, pricing, live map |
| Operator desk | http://127.0.0.1:8000/operator | support tickets |
| Support channels | http://127.0.0.1:8000/client | testing web, Telegram and email messages |
| API docs | http://127.0.0.1:8000/docs | Swagger |

An internet connection is needed for page styles, map tiles and street routes.

### AI key (optional)

Without a key the bot uses a built-in simulator, so the project runs anyway. To use Google Gemini, copy `.env.example` to `.env` and put your key there:

```
GEMINI_API_KEY=your-key
```

Never commit `.env`. It is already listed in `.gitignore`.

## Try it in two minutes

1. Open `/delivery` and place an order. Pay with cash or with the test card `4242 4242 4242 4242`.
2. Press the help button and ask "Where is my order?". The bot answers from live data.
3. Open `/dispatch` and press **+60s** on the order to simulate a delay.
4. Open `/operator`. An escalated ticket is already there. Assign it, reply, resolve and close it.

## Design patterns

Seven patterns, twelve implementations.

| Pattern | Where it is used | Code |
|---|---|---|
| State | order lifecycle (7 states), ticket lifecycle (6 states) | [order_state.py](app/patterns/order_state.py), [state.py](app/patterns/state.py) |
| Strategy | delivery price, courier choice, bot answers | [pricing.py](app/patterns/pricing.py), [routing.py](app/patterns/routing.py), [strategy.py](app/patterns/strategy.py) |
| Adapter | payment methods, support channels | [payment.py](app/patterns/payment.py), [adapter.py](app/patterns/adapter.py) |
| Facade | one entry point for delivery and one for support | [delivery_service.py](app/services/delivery_service.py), [support_service.py](app/services/support_service.py) |
| Chain of Responsibility | processing of a support message in five steps | [chain.py](app/patterns/chain.py) |
| Observer | reactions to order and ticket events | [observer.py](app/patterns/observer.py) |
| Repository | access to orders, tickets, couriers and restaurants | [repositories.py](app/repositories.py) |

### How delivery and support are connected

```mermaid
flowchart LR
    C[Customer app] --> DS[DeliveryService]
    D[Dispatcher] --> DS
    DS --> P[Pricing and courier strategies]
    DS --> G[Payment adapters]
    DS -- ORDER_DELAYED --> E[Event manager]
    E --> T[Support ticket]
    E --> A[Operator alert]
    E --> L[Audit log]
    E --> N[Customer notification]
    M[Web, Telegram, email] --> CA[Channel adapters]
    CA --> SS[SupportService]
    SS --> H[Chain of five handlers]
    H -. reads live order data .-> DS
    T --> O[Operator desk]
```

### Order states

```mermaid
stateDiagram-v2
    [*] --> Placed
    Placed --> Confirmed
    Confirmed --> Preparing
    Preparing --> ReadyForPickup
    ReadyForPickup --> OutForDelivery
    ReadyForPickup --> Delivered: self-pickup
    OutForDelivery --> Delivered
    Placed --> Cancelled
    Confirmed --> Cancelled
    Preparing --> Cancelled
    ReadyForPickup --> Cancelled
    Delivered --> [*]
    Cancelled --> [*]
```

A wrong transition returns HTTP 409.

## Tests

```bash
pip install -r requirements-dev.txt
python -m pytest tests
```

56 tests cover the order lifecycle, prices, payments, support, loyalty, group orders and the pages.

## Project structure

```
app/
  main.py            API and pages
  models.py          database tables
  repositories.py    database access
  patterns/          design pattern implementations
  services/          delivery, support, Gemini client, street routes
frontend/            HTML pages, dish photos, Leaflet
tests/               automated tests
docs/                detailed documentation and screenshots
knowledge_base.json  answers for the support bot
```

All features, the full API and longer demo scripts are in [docs/DETAILS.md](docs/DETAILS.md).

## Limitations

This is a study project and is not ready for production.

- Payments are simulated and no money is charged.
- There are no user accounts, so access to orders is not protected.
- Courier movement is simulated. Trip time and price use the straight-line distance.
- SQLite is used, and no load testing was done.

## Team

IITU, group SIS-2413CS, Design Patterns course, 2026. Instructor: Baimuratov O. A.

| Member | Part |
|---|---|
| Kanaibekov Temirlan | delivery and payments |
| Gontar Maxim | AI support |
| Moldabai Amirzhan | events, database, integration and tests |

## Credits

Maps: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, [Leaflet](https://leafletjs.com), [OSRM](https://project-osrm.org). Dish photos come from Wikimedia Commons; authors and licenses are listed in [CREDITS.md](frontend/images/dishes/CREDITS.md).
