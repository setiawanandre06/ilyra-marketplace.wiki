# 4. Struktur Folder

## Gambaran Lengkap

ilyra_marketplace/
├── apps/ # Semua Django apps
│ ├── products/ # Manajemen produk
│ ├── marketplaces/ # Integrasi marketplace
│ │ ├── shopee/ # Shopee scraper & API
│ │ ├── tokopedia/ # Siap diisi nanti
│ │ └── tiktok/ # Siap diisi nanti
│ ├── monitors/ # Logic pemantauan harga
│ ├── exporters/ # Export Excel (Fase 1)
│ └── notifications/ # Alert & notifikasi
├── config/ # Konfigurasi Django
│ ├── settings/
│ │ ├── base.py # Settings umum
│ │ ├── development.py # Settings development
│ │ └── production.py # Settings production
│ ├── celery.py # Setup Celery
│ ├── urls.py # Routing URL utama
│ └── wsgi.py # WSGI entry point
├── core/ # Utility & helper global
├── templates/ # HTML templates
├── static/ # CSS, JS, gambar
├── requirements/
│ ├── base.txt # Dependencies umum
│ ├── development.txt # Dependencies dev
│ └── production.txt # Dependencies production
├── .venv/ # Virtual environment
├── .env # Konfigurasi rahasia
├── .env.example # Template .env
├── .gitignore
├── manage.py
└── README.md

## Penjelasan Per Folder

### `apps/`

Berisi semua Django apps yang dipisah berdasarkan domain fungsionalnya.

| Folder           | Fungsi                                   |
| ---------------- | ---------------------------------------- |
| `products/`      | Model & manajemen data produk vendor     |
| `marketplaces/`  | Integrasi scraping & API per marketplace |
| `monitors/`      | Logic pemantauan harga & Celery tasks    |
| `exporters/`     | Generate file Excel (Fase 1)             |
| `notifications/` | Sistem notifikasi (Telegram, Email)      |

### `apps/marketplaces/`

Dirancang untuk multi-marketplace menggunakan pola **abstract base class**:

```python
# base.py — blueprint yang wajib diikuti semua marketplace
class BaseMarketplace:
    def fetch_product_price(self, item_id): raise NotImplementedError
    def sync_product(self, product_id): raise NotImplementedError
    def update_price(self, item_id, new_price): raise NotImplementedError
```

Setiap marketplace tinggal implement class ini tanpa mengubah kode utama.

### `config/settings/`

Settings dipecah menjadi 3 file agar konfigurasi development dan production tidak bercampur.

### `core/`

Berisi utility dan helper functions yang dipakai bersama oleh semua apps — misalnya custom exceptions, helper formatting harga, dsb.

### `requirements/`

Dependencies dipisah per environment agar production tidak memuat library yang hanya dibutuhkan saat development.
