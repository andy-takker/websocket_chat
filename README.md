# websocket_chat

An unfinished take-home assignment for a Senior Backend position: a chat service with WebSocket messaging, group chats and message history on FastAPI, SQLAlchemy (async), PostgreSQL and Redis. The original task (in Russian) is in [TASK.md](TASK.md).

## What is implemented

- Layered structure (`domain` / `adapters` / `presentors`) with dependency injection via [dishka](https://github.com/reagento/dishka).
- Database schema and Alembic migration: users, devices, chats, chat participants, messages.
- JWT auth: `POST /api/v1/auth/register`, `/login`, `/refresh`; refresh tokens stored in Redis.
- Chat history: `GET /api/v1/chat/history/{chat_id}` with `limit`/`offset`, for chat members only.
- WebSocket endpoint `/api/ws/chat/{chat_id}?token=...` with a connection manager keyed by chat, user and device (several devices per user).
- Health check: `GET /api/v1/monitoring/health`.
- Tests for migrations, the JWT service, password hashing and the Redis refresh-token storage.

## What is not done

- Saving messages and read receipts: `SaveMessageUseCase` and `ReadMessageUseCase` are stubs, so sending a message over WebSocket does not work yet.
- Protection against duplicate messages on concurrent sends.
- Group management endpoints, a test-data command and a Docker image for the app (Compose starts only PostgreSQL and Redis).

## Run tests

Requires Python 3.12, [uv](https://github.com/astral-sh/uv) and Docker.

```bash
make develop          # .venv with dependencies
make local            # PostgreSQL + Redis, in a separate terminal
set -a && source .env.dev && set +a
.venv/bin/pytest ./tests
```

## Status

Not maintained.
