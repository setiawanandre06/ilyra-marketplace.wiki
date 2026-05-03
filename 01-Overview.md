# 1. Overview Project

## Tentang Ilyra Marketplace

Ilyra Marketplace adalah sub-produk dari ekosistem **Ilyra ERP** yang berfungsi untuk:

- Memantau harga produk vendor di Shopee secara otomatis
- Menyinkronkan produk ke berbagai marketplace (Shopee, Tokopedia, TikTok Shop)

## Informasi Project

| Komponen     | Detail                |
| ------------ | --------------------- |
| Nama Project | Ilyra Marketplace     |
| Repository   | ilyra-marketplace     |
| Bahasa       | Python 3.14.0         |
| Framework    | Django 6.0.4          |
| Ekosistem    | Bagian dari Ilyra ERP |

## Fase Pengembangan

### Fase 1 — Price Monitor & Export

- Scraping harga produk vendor dari Shopee
- Export data harga ke Excel dengan formula kustom

### Fase 2 — Marketplace Sync

- Sinkronisasi harga & produk ke toko Shopee sendiri via Shopee Open API
- Persiapan integrasi Tokopedia & TikTok Shop

## Skalabilitas

Platform ini dirancang untuk menangani:

- **1.000–3.000+ produk** yang dipantau secara paralel
- **Multi-marketplace** — arsitektur siap untuk tambah marketplace baru
- **Potensi SaaS** — dapat dijual sebagai produk ke pengguna lain
