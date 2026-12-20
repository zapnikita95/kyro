<p align="center">
  <img src="android-app/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="88" alt="Kyro app icon" />
</p>

<h1 align="center">Kyro</h1>
<p align="center"><b>A smarter personal YouTube library.</b></p>

<p align="center">
  <a href="https://kyro.193.124.35.77.sslip.io/">Explore the live app</a> ·
  <a href="designs/index.html">Browse product mockups</a> ·
  <a href="android-app/">Android app</a>
</p>

Kyro helps people turn an overflowing watch-later list into a library they can actually use. Save a video in seconds, organize it around your interests, and rediscover what you want to watch.

## The product

- **Capture:** save a YouTube link or share a video directly from Android.
- **Organize:** group videos in custom lists and tags, with a personal watch queue.
- **Rediscover:** find related videos from your own library and browse curated home sections.
- **Watch:** open video details and launch the original on YouTube.

The live web app supports Google sign-in and uses an independent PostgreSQL database. The Android app uses Kotlin and Jetpack Compose.

## How it fits together

| Component | Responsibility |
| --- | --- |
| Web | Personal library, watch queue, video details |
| Android | Native browsing and YouTube share integration |
| Backend | Flask REST API, authentication, metadata and recommendations |
| Storage | PostgreSQL in production, SQLite for local development |

The public codebase was originally named **Clip Queue**. Kyro is the product's current name.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m backend.app
```

Open [localhost:8765](http://127.0.0.1:8765) and use the development login. See [setup and integration docs](docs/) for configuration. A Dockerfile is included for server deployment.

## Explore the project

- [Product mockups](designs/index.html)
- [Android integration guide](docs/14_ANDROID_APP.md)
- [Backend](backend/) and [web application](web/)
