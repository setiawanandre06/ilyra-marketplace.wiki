# 2. Tech Stack

## Core

| Library         | Versi  | Fungsi                             |
| --------------- | ------ | ---------------------------------- |
| Django          | 6.0.4  | Web framework utama                |
| python-decouple | 3.8    | Membaca konfigurasi dari file .env |
| asgiref         | 3.11.1 | ASGI support untuk Django          |
| sqlparse        | 0.5.5  | SQL parser untuk Django            |
| tzdata          | 2026.2 | Timezone data                      |

## Task Queue

| Library               | Fungsi                            |
| --------------------- | --------------------------------- |
| Celery                | Task queue untuk scraping paralel |
| Redis                 | Message broker untuk Celery       |
| django-celery-beat    | Scheduler task via Django Admin   |
| django-celery-results | Simpan hasil task ke database     |

## Scraping

| Library | Fungsi                              |
| ------- | ----------------------------------- |
| httpx   | HTTP client modern untuk Python     |
| asyncio | Concurrent requests tanpa threading |

## Database

| Library         | Fungsi                           |
| --------------- | -------------------------------- |
| PostgreSQL      | Database utama (production)      |
| SQLite          | Database sementara (development) |
| psycopg2-binary | Koneksi Python ke PostgreSQL     |

## Export & Notifikasi

| Library             | Fungsi              |
| ------------------- | ------------------- |
| openpyxl            | Generate file Excel |
| python-telegram-bot | Notifikasi Telegram |

## Production

| Library  | Fungsi                      |
| -------- | --------------------------- |
| gunicorn | Web server untuk production |

## Kenapa Django?

- ✅ **Django Admin** — dashboard gratis tanpa coding UI
- ✅ **Django ORM** — pengganti SQLAlchemy, lebih mudah & terintegrasi
- ✅ **Ekosistem Celery** — dokumentasi & integrasi paling matang
- ✅ **Siap REST API** — bisa tambah Django REST Framework kapanpun
