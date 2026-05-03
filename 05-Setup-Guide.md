# 5. Setup Guide

## Prasyarat

Pastikan sudah terinstall:

- Python 3.11+
- Git
- Code editor (Antigravity / VS Code)

---

## Langkah-Langkah

### Step 1 — Verifikasi Python

```bash
python --version
# Output: Python 3.14.0

pip --version
# Output: pip 26.1
```

### Step 2 — Clone Repository

```bash
git clone https://github.com/setiawanandre06/ilyra-marketplace.git
cd ilyra-marketplace
```

### Step 3 — Buat Virtual Environment

```bash
python -m venv .venv
```

Aktifkan virtual environment:

```bash
# Windows
.venv\Scripts\activate

# Mac / Linux
source .venv/bin/activate
```

Tanda berhasil: muncul `(.venv)` di awal terminal.

### Step 4 — Install Dependencies

```bash
pip install -r requirements/development.txt
```

### Step 5 — Setup File .env

```bash
# Windows
copy .env.example .env

# Mac / Linux
cp .env.example .env
```

Generate SECRET_KEY:

```bash
python -c "from django.utils.crypto import get_random_string; print(get_random_string(50))"
```

Buka file `.env` dan isi nilainya:

```env
DJANGO_SETTINGS_MODULE=config.settings.development
SECRET_KEY=<hasil-generate-di-atas>
DEBUG=True
```

### Step 6 — Jalankan Migrasi

```bash
python manage.py migrate
```

### Step 7 — Buat Akun Admin

```bash
python manage.py createsuperuser
```

### Step 8 — Jalankan Development Server

```bash
python manage.py runserver
```

Buka browser ke: http://127.0.0.1:8000/admin

---

## Menjalankan Celery (Terminal Terpisah)

```bash
# Worker
celery -A config worker --loglevel=info --concurrency=10

# Beat (scheduler)
celery -A config beat --loglevel=info
```

---

## Troubleshooting

| Masalah                          | Solusi                                            |
| -------------------------------- | ------------------------------------------------- |
| `ModuleNotFoundError: django`    | Pastikan `.venv` sudah aktif                      |
| `SECRET_KEY not set`             | Pastikan file `.env` sudah diisi                  |
| `FATAL: database does not exist` | Buat database PostgreSQL terlebih dahulu          |
| Port 8000 sudah dipakai          | Jalankan dengan `python manage.py runserver 8080` |
