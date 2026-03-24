# TextbookPerfect (bookTrade)

TextbookPerfect is a Django web application that takes a photo of a textbook page/cover, extracts text with Google Cloud Vision, identifies a matching topic keyword, and then surfaces:

- related webpages discovered by Vision Web Detection,
- related YouTube videos for that keyword,
- recent comments for those videos,
- sentiment analysis of those comments using Google Cloud Natural Language.

The goal is to give students a “scan once, get study resources” workflow.

---

## What this project does

1. **Upload an image** from the homepage (`/`).
2. The app performs **OCR text detection** on the uploaded image.
3. It checks extracted words against a built-in `key_terms` list (math, physics, CS, business-related topics, etc.).
4. Using the first matched keyword, it queries **YouTube Data API v3** for videos.
5. It fetches top-level comments for each video and runs **sentiment analysis**.
6. It also uses **Vision Web Detection** to find pages with matching images.
7. Results are rendered in one page with:
   - extracted text,
   - discovered links,
   - video cards,
   - comments,
   - sentiment score and magnitude per video.

---

## High-level architecture

### Django project layout

- `bookTrade/` – project configuration (settings, URL routing, WSGI/ASGI entrypoints).
- `reviews/` – main app that holds view logic and templates.
- `static/` – static assets.
- `db.sqlite3` – local SQLite DB for development.

### Request flow

- `bookTrade/urls.py` routes `/` to `reviews.views.review_view`.
- `review_view` handles both initial page load and image upload POST.
- The view orchestrates all external API calls and prepares template context.
- `reviews/templates/reviews/review_detail.html` renders everything.

---

## Key code files explained

### `reviews/views.py`

This is the core of the app:

- Defines `language_analysis(text)` helper to call Google Natural Language sentiment API.
- Defines `review_view(request)`:
  - reads uploaded file from `request.FILES['myfile']`,
  - runs Vision OCR (`text_detection`),
  - selects the first matched keyword from `key_terms`,
  - calls YouTube Search and Videos endpoints,
  - calls YouTube CommentThreads endpoint per video,
  - aggregates comments by video,
  - computes sentiment score/magnitude per video,
  - calls Vision `web_detection` for matching pages,
  - renders all results into template context.

### `reviews/templates/reviews/review_detail.html`

The single-page UI for the app:

- Upload form for image capture/upload.
- Section showing extracted keywords/text.
- Section showing web resource links.
- Section showing YouTube thumbnails, titles, links, comments, and sentiment.
- Includes animated/styled sections using inline CSS and linked fonts.

### `bookTrade/settings.py`

Project configuration:

- Django 3.1.x style defaults.
- Installed apps include `rest_framework` and `reviews`.
- SQLite database (`db.sqlite3`).
- Static/media configuration for local dev.
- `DEBUG=True` (development mode).

### `bookTrade/urls.py`

Maps only two routes:

- `/admin/` → Django admin
- `/` → `review_view`

and serves media files in debug mode.

---

## Dependencies and external services

The code imports/uses:

- **Django**
- **djangorestframework** (installed, but no API endpoints currently exposed)
- **requests**
- **google-cloud-vision**
- **google-cloud-language**
- **google-api-python-client** (imported)
- **google-cloud-storage** (imported)
- **beautifulsoup4** (imported)

### API/services required

- Google Cloud Vision API (OCR + web detection)
- Google Cloud Natural Language API (sentiment)
- YouTube Data API v3 (search/videos/comments)

---

## Important caveats in the current code

1. **Secrets are hardcoded in source**
   - YouTube API key appears directly in `reviews/views.py`.
   - Google credentials path is hardcoded to a Windows local path.

2. **Keyword matching is strict**
   - It only works if OCR output contains one of the predefined `key_terms`.

3. **Error handling is minimal**
   - API failures or empty responses can raise exceptions.

4. **Single large view**
   - `review_view` does OCR, search, comment fetch, sentiment, and rendering all in one function.

5. **Unused imports / technical debt**
   - Several imports are present but unused, suggesting refactor opportunities.

---

## Local development setup

> The following is the recommended setup for this repository.

### 1) Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
```

### 2) Install dependencies

If your repo has a `requirements.txt`, run:

```bash
pip install -r requirements.txt
```

Otherwise install the minimum likely set:

```bash
pip install django djangorestframework requests google-cloud-vision google-cloud-language google-api-python-client google-cloud-storage beautifulsoup4
```

### 3) Configure credentials via environment (recommended)

Set these in your shell instead of hardcoding:

```bash
export GOOGLE_APPLICATION_CREDENTIALS="/absolute/path/to/service-account.json"
export YOUTUBE_API_KEY="your_api_key"
```

> Note: current code still contains hardcoded values; refactor `reviews/views.py` to use env vars consistently.

### 4) Run migrations and start server

```bash
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/`.

---

## Recommended next improvements

- Move API keys/credentials to environment variables and secrets manager.
- Split `review_view` into service/helper modules.
- Add robust error handling and fallback UI states.
- Add tests for keyword extraction and API response parsing.
- Introduce caching/rate-limit handling for API quotas.
- Normalize and deduplicate extracted OCR tokens before keyword matching.

---

## Project status

This appears to be a prototype/MVP focused on demonstrating the end-to-end idea of textbook scan → curated learning resources.

