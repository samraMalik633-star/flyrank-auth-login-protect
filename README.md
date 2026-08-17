# FlyRank — Auth Login & Protect

Secure authentication API built for the FlyRank internship assignment using **Python, FastAPI, and Supabase Auth**.

The API supports Sign Up, Log In, protected routes using Bearer JWTs, Logout, public information, reusable authentication dependencies, and FastAPI Swagger UI.

## Assignment stages

1. `Stage 0: setup server and supabase client`
2. `Stage 1: signup and login routes working`
3. `Stage 2: public route and unverified protected route`
4. `Stage 3: profile route token verification`
5. `Stage 4: auth middleware and logout endpoint`
6. `Stage 5: Swagger UI documentation with bearer auth`
7. `Stage 6: publish to GitHub and write README`

## Tech stack

- Python 3.10+
- FastAPI
- Supabase Python SDK
- Supabase Auth
- Swagger UI / OpenAPI
- Git / GitHub

Supabase's Python SDK supports `create_client()`, password sign-in, and `auth.get_user(jwt)` for server-side access-token validation. citeturn0search5turn0search0turn0search2

## Important security rule

**Never commit `.env` or Supabase secrets to GitHub.**

This repository includes `.env` in `.gitignore`. Create your own local `.env` file from `.env.example`.

## 1. Create a Supabase project

Create a Supabase project and obtain the project URL and client key from the project dashboard.

Use a publishable/anon client key. **Do not use a Supabase service-role/secret key in this application.**

## 2. Configure environment variables

Copy:

```text
.env.example
```

to:

```text
.env
```

Then fill in:

```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_KEY=your_publishable_or_anon_key
PORT=8000
```

Do not upload `.env`.

## 3. Install

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 4. Run

```powershell
uvicorn app.main:app --reload --port 8000
```

Server:

```text
http://localhost:8000
```

Swagger UI:

```text
http://localhost:8000/docs
```

## API reference

| Method | Endpoint | Auth |
|---|---|---|
| GET | `/` | No |
| POST | `/auth/signup` | No |
| POST | `/auth/login` | No |
| POST | `/auth/logout` | Bearer token |
| GET | `/protected/profile` | Bearer token |
| GET | `/protected/dashboard` | Bearer token |
| GET | `/public/info` | No |

## Expected status codes

- `201` — successful signup
- `200` — successful login/public/protected read
- `204` — successful logout
- `400` — invalid/missing signup or login input
- `401` — missing, invalid, expired, or incorrect authentication

## Authentication flow

```text
Client
  |
  | email + password
  v
Supabase Auth
  |
  | Access Token (JWT)
  v
Client
  |
  | Authorization: Bearer <JWT>
  v
FastAPI
  |
  | supabase.auth.get_user(token)
  v
Protected route
```

The protected routes use a reusable FastAPI dependency rather than repeating token-checking logic in every route.

## Swagger testing

Open:

```text
http://localhost:8000/docs
```

1. Use `/auth/signup` to create a test account.
2. Use `/auth/login` and copy the `access_token`.
3. Click **Authorize** in Swagger.
4. Enter the token as the Bearer credential.
5. Test `/protected/profile`.
6. Test `/protected/dashboard`.
7. Try the protected routes without a token to confirm `401`.

FastAPI automatically provides Swagger UI at `/docs`; the `HTTPBearer` dependency supplies the bearer security scheme.

## Logout note

Supabase's current Python SDK documents `sign_out()` as operating on the signed-in client session. Supabase also documents that signing out revokes the refresh token, while an already-issued access-token JWT remains valid until it expires. Therefore this backend validates the supplied bearer token for the logout request and returns `204`; clients should discard their access/refresh tokens after logout. citeturn0search1

## Tests

Run:

```powershell
pytest -q
```

The automated tests cover the public endpoint and rejection of unauthenticated protected/logout requests.

The complete Supabase signup/login flow requires your own Supabase project credentials, so those integration calls are intentionally not executed in the automated tests.

## Project structure

```text
flyrank_auth_login_protect_python/
├── app/
│   ├── __init__.py
│   ├── auth.py
│   ├── config.py
│   ├── main.py
│   ├── schemas.py
│   └── supabase_client.py
├── docs/
│   └── curl-examples.md
├── tests/
│   └── test_routes.py
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

## Before GitHub submission

- [ ] Create your Supabase project.
- [ ] Create local `.env`.
- [ ] Run the server.
- [ ] Test signup.
- [ ] Test login and copy JWT.
- [ ] Test protected profile.
- [ ] Test invalid token.
- [ ] Test dashboard.
- [ ] Test logout.
- [ ] Open `/docs`.
- [ ] Take the required Swagger screenshot.
- [ ] Make sure `.env` is NOT tracked.
- [ ] Push the repository publicly to GitHub.

## Commit history

The repository is prepared with the required stage commits. Supabase credentials are not included.
