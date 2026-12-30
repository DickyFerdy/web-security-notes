# Basic SSRF against the local server

**Topik:** SSRF | **Level:** Apprentice | **Tanggal:** 2026-12-30

## Celahnya apa

Server-Side Request Forgery (SSRF). Fitur **Check stock** menerima URL penuh dari parameter `stockApi` lalu server langsung melakukan HTTP request ke URL tersebut tanpa validasi, sehingga kita bisa memaksa server mengakses endpoint internal (`http://localhost/admin`) yang tidak bisa diakses dari luar.

## Petunjuk awal

- Klik **Check stock** pada halaman produk mengirim `POST /product/stock`.
- Body request berisi URL internal di parameter `stockApi`, seperti `http://stock.weliketoshop.net:8080/product/stock/check?productId=1&storeId=1`.

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Akses `GET /admin` langsung dari browser | Ditolak (hanya bisa diakses dari user lokal). |
| 2 | Intercept `POST /product/stock`, kirim ke **Burp Repeater** | Terlihat parameter `stockApi` berisi URL penuh. |
| 3 | Ubah `stockApi=http://localhost/admin` | `200 OK`, HTML panel admin muncul di response, terlihat link `/admin/delete?username=carlos`. |
| 4 | Ubah `stockApi=http://localhost/admin/delete?username=carlos` | User `carlos` terhapus dan lab selesai. |

## Payload yang berhasil

```http
POST /product/stock HTTP/1.1
Content-Type: application/x-www-form-urlencoded

stockApi=http://localhost/admin/delete?username=carlos
```

*(URL-encoded jika diperlukan: `http%3A%2F%2Flocalhost%2Fadmin%2Fdelete%3Fusername%3Dcarlos`)*

## Kenapa berhasil

1. Server menerima URL tujuan langsung dari input klien (`stockApi`) dan mem-fetch isinya tanpa allowlist domain/IP maupun pembatasan scheme.
2. Endpoint `/admin` hanya mengandalkan kepercayaan bahwa request berasal dari `localhost`, sehingga request dari server itu sendiri langsung diizinkan tanpa autentikasi tambahan.

## Dampak di dunia nyata

- **Akses layanan internal:** admin panel, API internal, database/cache HTTP (Redis, Elasticsearch), atau dashboard monitoring yang terisolasi di jaringan lokal.
- **Pencurian kredensial cloud:** pada AWS/GCP/Azure, SSRF bisa membaca endpoint metadata instance (mis. `http://169.254.169.254/...`) untuk mencuri IAM token/secret.

## Cara mencegah

- **Jangan terima URL penuh dari user** — cukup kirim ID/parameter (mis. `productId`, `storeId`) lalu rakit URL di server menggunakan base URL tetap.
- Jika memang harus mengambil URL eksternal, terapkan **allowlist domain/IP & scheme (`https`/`http`)** yang ketat, blokir loopback/private IP range (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`, dll.) setelah resolusi DNS, dan matikan auto-redirect.
- Tetap terapkan **autentikasi & otorisasi** di endpoint internal seperti `/admin` (jangan hanya mengandalkan asal request `localhost`).

```python
from urllib.parse import urlparse

ALLOWED_HOSTS = {"stock.weliketoshop.net"}


def fetch_stock(product_id: int, store_id: int):
    # Bangun URL di server, jangan terima URL bebas dari klien
    url = f"https://stock.weliketoshop.net/product/stock/check?productId={int(product_id)}&storeId={int(store_id)}"
    parsed = urlparse(url)
    if parsed.scheme != "https" or parsed.hostname not in ALLOWED_HOSTS:
        raise ValueError("Host not allowed")
    ...
```

## Pelajaran

- **Hal baru:** Kalau server menerima URL dari input user untuk di-fetch, kita bisa memanfaatkan server sebagai perantara untuk menjangkau `localhost` dan jaringan internal.
- **Yang akan kucek lebih dulu lain kali:** Cari parameter yang nilainya berupa URL (`url`, `api`, `callback`, `redirect`, `image`, `stockApi`), lalu uji dengan `http://localhost`, `http://127.0.0.1`, atau URL internal lain.
