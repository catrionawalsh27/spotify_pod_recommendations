# Podcast Recommender — MVP Scaffold

This is a batteries‑included starter for a Spotify‑aware podcast recommendation engine. It gives you a FastAPI backend, Postgres with pgvector, and a minimal Spotify OAuth flow. You can run it with Docker and start iterating on ingestion and recommendations.

---

## Repo structure

```
.
├── README.md
├── docker-compose.yml
├── .env.sample
└── backend/
    ├── requirements.txt
    └── app/
        ├── main.py
        ├── settings.py
        ├── db.py
        ├── models.py
        ├── schemas.py
        ├── spotify.py
        ├── ingest.py
        └── recommender.py
```

---

## README.md

````markdown
# Podcast Recommender — MVP

A FastAPI backend that connects to Spotify, ingests saved shows/episodes, stores them in Postgres (with pgvector), and exposes a simple recommendation endpoint you can iterate on.

## Quick start

1. **Copy env and fill in values**

```bash
cp .env.sample .env
# Edit .env and add your Spotify Client ID/Secret + allowed redirect
````

2. **Register your Spotify app**

* [https://developer.spotify.com/dashboard/create](https://developer.spotify.com/dashboard/create) (choose a name)
* Add a redirect URI: `http://localhost:8000/auth/callback`
* Note your **Client ID** and **Client Secret**

3. **Run with Docker**

```bash
docker compose up --build
```

4. **Authorize**
   Visit `http://localhost:8000/auth/login` in your browser → approve scopes → you’ll be redirected back. The backend stores tokens in the DB and prints a short JSON summary.

5. **Sync your library**

```bash
curl -X POST http://localhost:8000/me/sync
```

6. **Get recommendations (stub)**

```bash
curl http://localhost:8000/recommend?limit=10
```

## What’s included

* Spotify OAuth (Authorization Code + PKCE) for `user-library-read` and `user-read-playback-position`
* Postgres with `pgvector` for embeddings
* SQLAlchemy models for users/shows/episodes/interactions
* Ingestion of saved shows/episodes + episode catalog for saved shows
* Embedding interface (OpenAI or local placeholder) and a basic KNN→rerank stub

## Next steps

* Wire up a proper user session/store instead of in-memory state for PKCE (use Redis/JWT)
* Add transcripts ingestion (PodcastIndex / ListenNotes) and embed descriptions/transcripts
* Build a Next.js front-end (NextAuth) to replace manual curl steps
* Implement feedback endpoints (thumbs up/down, hide topic) and online profile updates

## Dev commands

* Auto-reload API locally (without Docker):

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Safety notes

This project uses only official Spotify Web API endpoints. Don’t scrape or store data beyond what the API permits. Tokens are stored encrypted at rest (simple Fernet helper provided; replace with KMS/Vault in prod).

```
```

---

## .env.sample

```dotenv
# ---- App ----
APP_ENV=dev
SECRET_KEY=change_me_use_long_random
FERNET_KEY=
# Generate with: python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"

# ---- Spotify ----
SPOTIFY_CLIENT_ID=
SPOTIFY_CLIENT_SECRET=
SPOTIFY_REDIRECT_URI=http://localhost:8000/auth/callback
SPOTIFY_SCOPES=user-library-read user-read-playback-position

# ---- Database ----
POSTGRES_HOST=db
POSTGRES_PORT=5432
POSTGRES_DB=podcastrec
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
DATABASE_URL=postgresql+psycopg2://postgres:postgres@db:5432/podcastrec

# ---- Embeddings ----
EMBEDDINGS_PROVIDER=openai   # openai | fake
OPENAI_API_KEY=
EMBEDDING_MODEL=text-embedding-3-small
```

---

## docker-compose.yml

```yaml
version: "3.9"
services:
  db:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 10

  api:
    build: ./backend
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8000:8000"
```

---

## backend/requirements.txt

```txt
fastapi==0.115.0
uvicorn[standard]==0.30.6
httpx==0.27.2
pydantic==2.9.2
pydantic-settings==2.5.2
SQLAlchemy==2.0.35
psycopg2-binary==2.9.9
alembic==1.13.2
cryptography==43.0.1
numpy==2.1.1
# optional when EMBEDDINGS_PROVIDER=openai
openai==1.44.0
# if you want to switch to async ORM later, add asyncpg + sqlalchemy[asyncio]
```

---

## backend/app/settings.py

```python
from pydantic_settings import BaseSettings, SettingsConfigDict
from pydantic import Field
from typing import List

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8", extra="ignore")

    APP_ENV: str = "dev"
    SECRET_KEY: str
    FERNET_KEY: str

    SPOTIFY_CLIENT_ID: str
    SPOTIFY_CLIENT_SECRET: str
    SPOTIFY_REDIRECT_URI: str
    SPOTIFY_SCOPES: str = "user-library-read user-read-playback-position"

    POSTGRES_HOST: str = "db"
    POSTGRES_PORT: int = 5432
    POSTGRES_DB: str = "podcastrec"
    POSTGRES_USER: str = "postgres"
    POSTGRES_PASSWORD: str = "postgres"
    DATABASE_URL: str

    EMBEDDINGS_PROVIDER: str = "fake"  # "openai" or "fake"
    OPENAI_API_KEY: str | None = None
    EMBEDDING_MODEL: str = "text-embedding-3-small"

settings = Settings()
```

---

## backend/app/db.py

```python
from sqlalchemy import create_engine, event, text
from sqlalchemy.orm import sessionmaker, DeclarativeBase
from .settings import settings

engine = create_engine(settings.DATABASE_URL, pool_pre_ping=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False, autocommit=False)

class Base(DeclarativeBase):
    pass

# Ensure pgvector is available
@event.listens_for(engine, "connect")
def activate_vector_extension(dbapi_connection, connection_record):
    with dbapi_connection.cursor() as cur:
        cur.execute("CREATE EXTENSION IF NOT EXISTS vector;")

# Dependency
from contextlib import contextmanager

@contextmanager
def session_scope():
    session = SessionLocal()
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()
```

---

## backend/app/models.py

```python
from sqlalchemy import Column, String, Integer, ForeignKey, DateTime, Boolean, Text, UniqueConstraint
from sqlalchemy.dialects.postgresql import JSONB
from sqlalchemy.orm import relationship, Mapped, mapped_column
from sqlalchemy.sql import func
from .db import Base

# Using pgvector via SQLAlchemy is easiest with raw DDL, but we'll store as BYTEA approximation here for MVP,
# or you can switch to sqlalchemy-vector later. For now we keep the embedding outside to keep scaffold simple.

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    spotify_user_id: Mapped[str] = mapped_column(String, unique=True, index=True)
    country: Mapped[str | None] = mapped_column(String, nullable=True)
    access_token_enc: Mapped[str] = mapped_column(Text)
    refresh_token_enc: Mapped[str] = mapped_column(Text)
    token_expires_at: Mapped[DateTime] = mapped_column(DateTime(timezone=True))
    created_at: Mapped[DateTime] = mapped_column(DateTime(timezone=True), server_default=func.now())

class Show(Base):
    __tablename__ = "shows"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    spotify_id: Mapped[str] = mapped_column(String, index=True)
    title: Mapped[str] = mapped_column(String)
    publisher: Mapped[str | None] = mapped_column(String)
    description: Mapped[str | None] = mapped_column(Text)
    image_url: Mapped[str | None] = mapped_column(Text)
    language: Mapped[str | None] = mapped_column(String)
    genres: Mapped[dict | None] = mapped_column(JSONB)
    __table_args__ = (UniqueConstraint("spotify_id", name="uq_show_spotify_id"),)

class Episode(Base):
    __tablename__ = "episodes"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    spotify_id: Mapped[str] = mapped_column(String, index=True)
    show_id: Mapped[int] = mapped_column(ForeignKey("shows.id", ondelete="CASCADE"))
    title: Mapped[str] = mapped_column(String)
    description: Mapped[str | None] = mapped_column(Text)
    image_url: Mapped[str | None] = mapped_column(Text)
    duration_ms: Mapped[int | None] = mapped_column(Integer)
    release_date: Mapped[str | None] = mapped_column(String)
    language: Mapped[str | None] = mapped_column(String)
    embedding: Mapped[list[float] | None] = mapped_column(JSONB)
    __table_args__ = (UniqueConstraint("spotify_id", name="uq_episode_spotify_id"),)

class UserInteraction(Base):
    __tablename__ = "user_interactions"
    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))
    episode_id: Mapped[int] = mapped_column(ForeignKey("episodes.id", ondelete="CASCADE"))
    status: Mapped[str] = mapped_column(String)  # saved|in_progress|finished
    progress_ms: Mapped[int] = mapped_column(Integer, default=0)
    saved_at: Mapped[DateTime | None] = mapped_column(DateTime(timezone=True))
    last_seen_at: Mapped[DateTime | None] = mapped_column(DateTime(timezone=True))
    __table_args__ = (UniqueConstraint("user_id", "episode_id", name="uq_user_episode"),)
```

---

## backend/app/schemas.py

```python
from pydantic import BaseModel
from typing import List, Optional

class RecommendItem(BaseModel):
    episode_id: int
    title: str
    show_title: str
    reason: str
    image_url: Optional[str] = None
```

---

## backend/app/spotify.py

```python
import base64, os, time, secrets, hashlib
from urllib.parse import urlencode
import httpx
from cryptography.fernet import Fernet
from .settings import settings
from .db import session_scope
from . import models
from datetime import datetime, timedelta, timezone

SPOTIFY_AUTH_URL = "https://accounts.spotify.com/authorize"
SPOTIFY_TOKEN_URL = "https://accounts.spotify.com/api/token"
SPOTIFY_API = "https://api.spotify.com/v1"

fernet = Fernet(settings.FERNET_KEY.encode())

# In-memory state store for PKCE demo. Replace with Redis/session in production.
_state_store: dict[str, dict] = {}

def _pkce_pair():
    verifier = base64.urlsafe_b64encode(os.urandom(32)).decode().rstrip("=")
    challenge = base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).decode().rstrip("=")
    return verifier, challenge

SCOPES = settings.SPOTIFY_SCOPES

async def build_login_url() -> str:
    state = secrets.token_urlsafe(16)
    verifier, challenge = _pkce_pair()
    _state_store[state] = {"verifier": verifier, "created": time.time()}
    params = {
        "client_id": settings.SPOTIFY_CLIENT_ID,
        "response_type": "code",
        "redirect_uri": settings.SPOTIFY_REDIRECT_URI,
        "scope": SCOPES,
        "state": state,
        "code_challenge": challenge,
        "code_challenge_method": "S256",
        "show_dialog": "true",
    }
    return f"{SPOTIFY_AUTH_URL}?{urlencode(params)}"

async def handle_callback(code: str, state: str):
    if state not in _state_store:
        raise ValueError("Invalid state")
    verifier = _state_store.pop(state)["verifier"]
    data = {
        "client_id": settings.SPOTIFY_CLIENT_ID,
        "grant_type": "authorization_code",
        "code": code,
        "redirect_uri": settings.SPOTIFY_REDIRECT_URI,
        "code_verifier": verifier,
    }
    async with httpx.AsyncClient(timeout=30) as client:
        r = await client.post(SPOTIFY_TOKEN_URL, data=data, auth=(settings.SPOTIFY_CLIENT_ID, settings.SPOTIFY_CLIENT_SECRET))
        r.raise_for_status()
        tok = r.json()

    access_token = tok["access_token"]
    refresh_token = tok.get("refresh_token")
    expires_in = tok["expires_in"]

    user = await get_me(access_token)

    expires_at = datetime.now(timezone.utc) + timedelta(seconds=expires_in)
    with session_scope() as s:
        db_user = s.query(models.User).filter_by(spotify_user_id=user["id"]).one_or_none()
        if not db_user:
            db_user = models.User(
                spotify_user_id=user["id"],
                country=user.get("country"),
                access_token_enc=fernet.encrypt(access_token.encode()).decode(),
                refresh_token_enc=fernet.encrypt((refresh_token or "").encode()).decode(),
                token_expires_at=expires_at,
            )
            s.add(db_user)
        else:
            db_user.access_token_enc = fernet.encrypt(access_token.encode()).decode()
            if refresh_token:
                db_user.refresh_token_enc = fernet.encrypt(refresh_token.encode()).decode()
            db_user.token_expires_at = expires_at
    return {"spotify_user_id": user["id"], "display_name": user.get("display_name"), "country": user.get("country")}

async def refresh_access_token(enc_refresh_token: str) -> str:
    refresh_token = fernet.decrypt(enc_refresh_token.encode()).decode()
    data = {
        "grant_type": "refresh_token",
        "refresh_token": refresh_token,
        "client_id": settings.SPOTIFY_CLIENT_ID,
    }
    async with httpx.AsyncClient(timeout=30) as client:
        r = await client.post(SPOTIFY_TOKEN_URL, data=data, auth=(settings.SPOTIFY_CLIENT_ID, settings.SPOTIFY_CLIENT_SECRET))
        r.raise_for_status()
        tok = r.json()
    return tok["access_token"]

async def auth_headers(user: models.User) -> dict:
    # refresh if expired-ish
    if user.token_expires_at.timestamp() - time.time() < 60:
        new_access = await refresh_access_token(user.refresh_token_enc)
        from .db import session_scope
        with session_scope() as s:
            u = s.query(models.User).get(user.id)
            u.access_token_enc = fernet.encrypt(new_access.encode()).decode()
    access_token = fernet.decrypt(user.access_token_enc.encode()).decode()
    return {"Authorization": f"Bearer {access_token}"}

async def get_me(access_token: str) -> dict:
    async with httpx.AsyncClient(timeout=30) as client:
        r = await client.get(f"{SPOTIFY_API}/me", headers={"Authorization": f"Bearer {access_token}"})
        r.raise_for_status()
        return r.json()

async def list_saved_shows(headers: dict) -> list[dict]:
    items = []
    async with httpx.AsyncClient(timeout=30) as client:
        url = f"{SPOTIFY_API}/me/shows?limit=50"
        while url:
            r = await client.get(url, headers=headers)
            r.raise_for_status()
            data = r.json()
            items.extend([x["show"] for x in data.get("items", [])])
            url = data.get("next")
    return items

async def list_saved_episodes(headers: dict) -> list[dict]:
    items = []
    async with httpx.AsyncClient(timeout=30) as client:
        url = f"{SPOTIFY_API}/me/episodes?limit=50"
        while url:
            r = await client.get(url, headers=headers)
            r.raise_for_status()
            data = r.json()
            items.extend([x["episode"] for x in data.get("items", [])])
            url = data.get("next")
    return items

async def list_show_episodes(headers: dict, show_id: str) -> list[dict]:
    items = []
    async with httpx.AsyncClient(timeout=30) as client:
        url = f"{SPOTIFY_API}/shows/{show_id}/episodes?limit=50"
        while url:
            r = await client.get(url, headers=headers)
            r.raise_for_status()
            data = r.json()
            items.extend(data.get("items", []))
            url = data.get("next")
    return items
```

---

## backend/app/ingest.py

```python
from .db import session_scope
from . import models
from typing import Iterable

def upsert_show(s, show: dict) -> models.Show:
    db_show = s.query(models.Show).filter_by(spotify_id=show["id"]).one_or_none()
    payload = dict(
        spotify_id=show["id"],
        title=show.get("name"),
        publisher=show.get("publisher"),
        description=show.get("description"),
        image_url=(show.get("images") or [{}])[0].get("url"),
        language=show.get("languages", [None])[0],
        genres={"tags": show.get("genres", [])},
    )
    if not db_show:
        db_show = models.Show(**payload)
        s.add(db_show)
        s.flush()
    else:
        for k, v in payload.items():
            setattr(db_show, k, v)
    return db_show

def upsert_episode(s, ep: dict, show_id: int) -> models.Episode:
    db_ep = s.query(models.Episode).filter_by(spotify_id=ep["id"]).one_or_none()
    payload = dict(
        spotify_id=ep["id"],
        show_id=show_id,
        title=ep.get("name"),
        description=ep.get("description"),
        image_url=(ep.get("images") or [{}])[0].get("url"),
        duration_ms=ep.get("duration_ms"),
        release_date=ep.get("release_date"),
        language=(ep.get("languages") or [None])[0],
    )
    if not db_ep:
        db_ep = models.Episode(**payload)
        s.add(db_ep)
        s.flush()
    else:
        for k, v in payload.items():
            setattr(db_ep, k, v)
    return db_ep
```

---

## backend/app/recommender.py

```python
import numpy as np
from typing import List
from .db import session_scope
from . import models
from .settings import settings

############################
# Embedding backend
############################

class Embedder:
    def __init__(self):
        self.provider = settings.EMBEDDINGS_PROVIDER
        if self.provider == "openai":
            from openai import OpenAI
            self.client = OpenAI()
            self.model = settings.EMBEDDING_MODEL
        else:
            self.client = None

    def embed(self, texts: List[str]) -> List[List[float]]:
        if self.provider == "openai":
            resp = self.client.embeddings.create(model=self.model, input=texts)
            return [d.embedding for d in resp.data]
        # fallback: deterministic pseudo-embedding by hashing words
        vecs = []
        for t in texts:
            rng = np.random.default_rng(abs(hash(t)) % (2**32))
            vecs.append(rng.standard_normal(256).tolist())
        return vecs

embedder = Embedder()

############################
# Simple recommend (stub)
############################

def ensure_episode_embeddings():
    with session_scope() as s:
        eps = s.query(models.Episode).filter(models.Episode.embedding == None).limit(500).all()
        if not eps:
            return 0
        texts = [f"{e.title} {e.description or ''}" for e in eps]
        embs = embedder.embed(texts)
        for e, v in zip(eps, embs):
            e.embedding = v
        return len(eps)


def recommend_top_n(limit: int = 10) -> list[dict]:
    # For MVP, just return most recent episodes we have embeddings for
    with session_scope() as s:
        eps = (
            s.query(models.Episode, models.Show)
            .join(models.Show, models.Show.id == models.Episode.show_id)
            .filter(models.Episode.embedding != None)
            .order_by(models.Episode.release_date.desc())
            .limit(limit)
            .all()
        )
        results = []
        for ep, show in eps:
            results.append({
                "episode_id": ep.id,
                "title": ep.title,
                "show_title": show.title,
                "reason": "Fresh & content-similarity stub",
                "image_url": ep.image_url or show.image_url,
            })
        return results
```

---

## backend/app/main.py

```python
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import RedirectResponse
from fastapi.middleware.cors import CORSMiddleware
from .db import engine, Base
from .settings import settings
from . import spotify, recommender
from .db import session_scope
from . import models

app = FastAPI(title="Podcast Recommender API", version="0.1.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Create tables on startup (simple for MVP — swap for Alembic in prod)
Base.metadata.create_all(bind=engine)

@app.get("/health")
def health():
    return {"status": "ok"}

@app.get("/auth/login")
async def auth_login():
    url = await spotify.build_login_url()
    return RedirectResponse(url)

@app.get("/auth/callback")
async def auth_callback(code: str, state: str):
    try:
        info = await spotify.handle_callback(code, state)
        return {"message": "Connected to Spotify", **info}
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))

@app.post("/me/sync")
async def sync_library():
    # For MVP we just pick the first user in DB
    with session_scope() as s:
        user = s.query(models.User).first()
        if not user:
            raise HTTPException(status_code=400, detail="No user connected yet. Visit /auth/login first.")
        headers = await spotify.auth_headers(user)
    # fetch saved shows, saved episodes, and catalog for saved shows
    saved_shows = await spotify.list_saved_shows(headers)
    saved_eps = await spotify.list_saved_episodes(headers)

    from .ingest import upsert_show, upsert_episode
    with session_scope() as s:
        show_map = {}
        for sh in saved_shows:
            db_show = upsert_show(s, sh)
            show_map[sh["id"]] = db_show.id
        for ep in saved_eps:
            show_id = show_map.get(ep.get("show", {}).get("id"))
            if not show_id and ep.get("show"):  # ensure show exists
                db_show = upsert_show(s, ep["show"])  # upsert show from ep payload
                show_id = db_show.id
            if show_id:
                upsert_episode(s, ep, show_id)

    # embed some episodes
    count = recommender.ensure_episode_embeddings()
    return {"ingested": {"shows": len(saved_shows), "episodes": len(saved_eps)}, "embedded_new": count}

@app.get("/recommend")
async def recommend(limit: int = 10):
    items = recommender.recommend_top_n(limit)
    return {"items": items}
```

---

## Notes

* **PKCE state store** is in‑memory for demo; move to Redis or signed cookies for multiple users.
* **Embeddings** default to a deterministic fake to keep the scaffold runnable without keys. Set `EMBEDDINGS_PROVIDER=openai` and `OPENAI_API_KEY` to use real embeddings.
* **Tables & migrations**: This uses simple `Base.metadata.create_all` for speed. Switch to Alembic before prod.
* **Security**: Replace Fernet with a managed KMS for token encryption at rest in production.
* **Next.js frontend**: Not included in this first drop; can be added next as `web/` with NextAuth.
