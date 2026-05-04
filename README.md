# anti-monopoly-api

> REST API for managing Anti-Monopoly board game sessions, players, and game state — powered by PostgreSQL.

---

## Overview

`anti-monopoly-api` is a backend service that handles the full lifecycle of an Anti-Monopoly board game. It manages game rooms, player turns, property ownership, competitor/monopolist role logic, and board state persistence using PostgreSQL.

Anti-Monopoly follows different rules than classic Monopoly — competitors pay reduced rent and monopolists charge full rent, so the API models these role-specific mechanics explicitly.

---

## Tech Stack

| Layer       | Technology           |
|-------------|----------------------|
| Runtime     | Python 3.11+         |
| Framework   | FastAPI              |
| Database    | PostgreSQL           |
| ORM         | SQLAlchemy           |
| Validation  | Pydantic v2          |
| Auth        | JWT                  |
| Migrations  | Alembic              |

---

## Features

- Create and manage game sessions
- Register players and assign roles (Competitor / Monopolist)
- Track board positions, property ownership, and rent rules
- Enforce role-specific rent logic per Anti-Monopoly rules
- Manage player bank balances and transactions
- Handle dice rolls, turn order, and game phase state
- Persist full game state in PostgreSQL for resumable sessions

---

## Database

PostgreSQL is used as the primary data store. Core tables include:

- `games` — session metadata, status, and config
- `players` — player profiles, roles, and balances
- `properties` — board squares, ownership, and pricing
- `transactions` — rent payments, purchases, and bank actions
- `turns` — turn history and dice roll log

---

## Getting Started

### Prerequisites

- Python 3.11+
- PostgreSQL 15+
- `npm` or `pip`

### Installation

```bash
git clone https://github.com/your-org/anti-monopoly-api.git
cd anti-monopoly-api
pip install -r requirements.txt
```

### Environment Setup

Copy the example env file and fill in your database credentials:

```bash
cp .env.example .env
```

```env
DATABASE_URL=postgresql://user:password@localhost:5432/anti_monopoly
JWT_SECRET=your_secret_key
PORT=3000
```

### Database Migration

```bash
alembic upgrade head
```

### Run the Server

```bash
uvicorn api:app --reload
```

The API will be available at `http://localhost:3000`.

---

## API Reference

### Games

| Method | Endpoint              | Description              |
|--------|-----------------------|--------------------------|
| POST   | `/games`              | Create a new game        |
| GET    | `/games/:id`          | Get game state           |
| PATCH  | `/games/:id/start`    | Start the game           |
| DELETE | `/games/:id`          | Delete a game session    |

### Players

| Method | Endpoint                        | Description                    |
|--------|---------------------------------|--------------------------------|
| POST   | `/games/:id/players`            | Join a game as a player        |
| GET    | `/games/:id/players`            | List all players in a game     |
| PATCH  | `/games/:id/players/:playerId`  | Update player state or role    |

### Turns

| Method | Endpoint                    | Description              |
|--------|-----------------------------|--------------------------|
| POST   | `/games/:id/turns`          | Roll dice and take a turn |
| GET    | `/games/:id/turns`          | Get turn history         |

### Properties

| Method | Endpoint                          | Description                    |
|--------|-----------------------------------|--------------------------------|
| GET    | `/games/:id/properties`           | List all board properties      |
| POST   | `/games/:id/properties/:propId/buy` | Purchase a property          |

---

## Project Structure

Laravel-inspired module-based architecture. Each domain owns its own controller, service, repository, models, and request/response schemas.

```
anti-monopoly-api/
├── app/
│   ├── modules/
│   │   ├── users/
│   │   │   ├── controllers/
│   │   │   │   └── user_controller.py
│   │   │   ├── services/
│   │   │   │   └── user_service.py
│   │   │   ├── repositories/
│   │   │   │   └── user_repository.py
│   │   │   ├── models/
│   │   │   │   └── user_model.py
│   │   │   ├── requests/
│   │   │   │   └── user_request.py
│   │   │   └── responses/
│   │   │       └── user_response.py
│   │   ├── games/
│   │   │   ├── controllers/
│   │   │   │   └── game_controller.py
│   │   │   ├── services/
│   │   │   │   └── game_service.py
│   │   │   ├── repositories/
│   │   │   │   └── game_repository.py
│   │   │   ├── models/
│   │   │   │   └── game_model.py
│   │   │   ├── requests/
│   │   │   │   └── game_request.py
│   │   │   └── responses/
│   │   │       └── game_response.py
│   │   ├── players/
│   │   │   ├── controllers/
│   │   │   │   └── player_controller.py
│   │   │   ├── services/
│   │   │   │   └── player_service.py
│   │   │   ├── repositories/
│   │   │   │   └── player_repository.py
│   │   │   ├── models/
│   │   │   │   └── player_model.py
│   │   │   ├── requests/
│   │   │   │   └── player_request.py
│   │   │   └── responses/
│   │   │       └── player_response.py
│   │   ├── properties/
│   │   │   ├── controllers/
│   │   │   │   └── property_controller.py
│   │   │   ├── services/
│   │   │   │   └── property_service.py
│   │   │   ├── repositories/
│   │   │   │   └── property_repository.py
│   │   │   ├── models/
│   │   │   │   └── property_model.py
│   │   │   ├── requests/
│   │   │   │   └── property_request.py
│   │   │   └── responses/
│   │   │       └── property_response.py
│   │   ├── turns/
│   │   │   ├── controllers/
│   │   │   │   └── turn_controller.py
│   │   │   ├── services/
│   │   │   │   └── turn_service.py
│   │   │   ├── repositories/
│   │   │   │   └── turn_repository.py
│   │   │   ├── models/
│   │   │   │   └── turn_model.py
│   │   │   ├── requests/
│   │   │   │   └── turn_request.py
│   │   │   └── responses/
│   │   │       └── turn_response.py
│   │   └── transactions/
│   │       ├── controllers/
│   │       │   └── transaction_controller.py
│   │       ├── services/
│   │       │   └── transaction_service.py
│   │       ├── repositories/
│   │       │   └── transaction_repository.py
│   │       ├── models/
│   │       │   └── transaction_model.py
│   │       ├── requests/
│   │       │   └── transaction_request.py
│   │       └── responses/
│   │           └── transaction_response.py
│   ├── routes/
│   │   └── api.py              # Registers all module routers in one place
│   └── middleware/
│       ├── auth.py
│       └── error_handler.py
├── database/
│   ├── migrations/
│   └── seeders/
├── tests/
│   └── modules/
│       ├── users/
│       ├── games/
│       └── ...
├── api.py                      # App entry point — bootstraps FastAPI app
├── .env.example
└── README.md
```

### Layer Responsibilities

| Layer | File | Responsibility |
|-------|------|----------------|
| Controller | `*_controller.py` | Handle HTTP request/response cycle |
| Service | `*_service.py` | Business logic and game rules |
| Repository | `*_repository.py` | All database queries via SQLAlchemy |
| Model | `*_model.py` | PostgreSQL table definitions (ORM) |
| Request | `*_request.py` | Input validation schemas (Pydantic) |
| Response | `*_response.py` | Serialized output schemas (Pydantic) |
| Routes | `routes/*.py` | Route registration per module |
| Entry point | `api.py` | Bootstraps app and mounts all routers |

---

## Game Rules Engine

The `services/` layer encodes Anti-Monopoly-specific rules:

- **Competitors** pay half rent on monopolist-owned properties
- **Monopolists** pay full rent on competitor-owned properties
- Free trade pricing is enforced during property purchases
- Winning condition checks after each turn

---

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push and open a Pull Request

---

## License

MIT — see [LICENSE](./LICENSE) for details.
