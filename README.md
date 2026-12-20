# Clip Queue

A personal YouTube watch-later library and companion to [Movie Planner](https://movie-planner.ru). Save videos from a link or the Android share menu, organize them by tags and collections, and rediscover related videos from your own library.

## Product features

- Save and browse a personal video queue.
- Organize videos using custom lists and tags, with recommendations from the saved library.
- Explore video detail cards and open videos on YouTube.
- Share directly from YouTube to the Android app built with Kotlin and Jetpack Compose.

## Stack

Python 3.12, Flask, Gunicorn, a static single-page web application, SQLite for local development and PostgreSQL for production. Clip Queue maintains its own data independently of Movie Planner.

## Local development

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m backend.app
```

Open [http://127.0.0.1:8765](http://127.0.0.1:8765) and use the development login. Follow the [documentation](docs/) for setup and integrations.

## Android and deployment

- [Android application](android-app/) and [integration documentation](docs/14_ANDROID_APP.md).
- [Product mockups](designs/index.html).
- Dockerfile provided for deployment with a dedicated PostgreSQL instance; health check at `/health`.

The hosted deployment is being migrated. Local development remains available through the instructions above.
