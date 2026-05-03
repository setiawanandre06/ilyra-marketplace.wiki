# 3. Environment & Prasyarat

## Spesifikasi Environment

| Item                | Detail                         |
| ------------------- | ------------------------------ |
| Development OS      | Windows                        |
| Server OS           | Linux (Dev & Production)       |
| Code Editor         | Antigravity (berbasis VS Code) |
| Python              | 3.14.0                         |
| pip                 | 26.1                           |
| Git                 | 2.53.0                         |
| Virtual Environment | .venv                          |

## Prasyarat

Pastikan sudah terinstall sebelum memulai:

- **Python 3.11+** — download di https://python.org
- **Git** — download di https://git-scm.com
- **PostgreSQL** — untuk production (development pakai SQLite)
- **Redis** — untuk Celery task queue

## Environment Variables (.env)

File `.env` berisi konfigurasi rahasia yang **tidak boleh di-commit ke Git**.

```env
DJANGO_SETTINGS_MODULE=config.settings.development
SECRET_KEY=<generated-secret-key>
DEBUG=True
```

> ⚠️ Selalu salin `.env.example` sebagai template saat setup di environment baru.

## Settings per Environment

| File                             | Dipakai Di        | Keterangan              |
| -------------------------------- | ----------------- | ----------------------- |
| `config/settings/base.py`        | Semua environment | Settings umum           |
| `config/settings/development.py` | Laptop / lokal    | DEBUG=True, SQLite      |
| `config/settings/production.py`  | Server            | DEBUG=False, PostgreSQL |

## Menjalankan dengan Settings Tertentu

```bash
# Development (default)
python manage.py runserver

# Production (eksplisit)
python manage.py runserver --settings=config.settings.production
```
