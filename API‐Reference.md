# API Reference

## Documentation

Interactive API documentation is available at `/docs` when running the controller.

## Base URL

http://localhost:8000/api/v1

## Authentication

All endpoints except `/health` require JWT authentication.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | /auth/login | Authenticate user |
| POST | /auth/register | Create user (admin) |
| POST | /auth/change-password | Change password |
| GET | /nodes | List nodes |
| POST | /nodes/register | Register node |
| POST | /commands | Create command |

## Rate Limits

- Login: 5 requests/minute
- Registration: 10 requests/minute

See `/docs` for complete OpenAPI specification.