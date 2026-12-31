# Web shell upload via Content-Type restriction bypass

**Topik:** File upload | **Level:** Apprentice | **Tanggal:** 2026-12-31

## Celahnya apa

Validasi file upload yang lemah. Server hanya memeriksa header `Content-Type` yang dikirim klien (mis. mengharuskan `image/jpeg` atau `image/png`) tanpa memvalidasi ekstensi maupun isi asli file, sementara direktori penyimpanan tetap mengizinkan eksekusi file PHP.

## Petunjuk awal

- Setelah login sebagai `wiener:peter`, upload file `.php` biasa ditolak dengan pesan bahwa tipe file tidak didukung (mis. hanya `image/jpeg` dan `image/png` yang diizinkan).
- Pada request multipart upload di Burp Proxy, terdapat header `Content-Type` di bagian part file yang nilainya ditentukan oleh browser/klien.

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Upload langsung [exploited.php](exploited.php) melalui form avatar di `/my-account` | Ditolak karena `Content-Type` bernilai `application/x-php` (bukan tipe gambar). |
| 2 | Intercept `POST /my-account/avatar` dan kirim ke **Burp Repeater** | Terlihat header `Content-Type` pada part file dikirim dari sisi klien. |
| 3 | Ubah header `Content-Type` pada part file menjadi `image/jpeg` dengan nama file tetap `.php` | Upload diterima oleh server. |
| 4 | Akses file hasil upload di `/files/avatars/exploited.php` | Server mengeksekusi script dan menampilkan isi `/home/carlos/secret`, lalu submit untuk menyelesaikan lab. |

## Payload yang berhasil

Header pada bagian part file di Burp Repeater diubah dari `application/x-php` menjadi:

```http
Content-Type: image/jpeg
```

Dengan file [exploited.php](exploited.php) yang sama seperti lab sebelumnya, lalu diakses melalui:

```http
GET /files/avatars/exploited.php HTTP/1.1
```

## Kenapa berhasil

1. Server mempercayai header `Content-Type` yang sepenuhnya bisa dimodifikasi oleh klien sebagai satu-satunya validasi tipe file.
2. Tidak ada pengecekan allowlist ekstensi di sisi server maupun verifikasi struktur/magic bytes file gambar.
3. Direktori `/files/avatars/` masih mengizinkan eksekusi file `.php` oleh web server.

## Dampak di dunia nyata

Bypass validasi upload seperti ini memiliki dampak setara dengan unrestricted file upload: eksekusi kode arbitrer di server (RCE), kebocoran kredensial/secret aplikasi, manipulasi data, hingga kompromi sistem.

## Cara mencegah

- Jangan pernah mengandalkan header `Content-Type` dari klien sebagai kontrol keamanan.
- Terapkan **allowlist ekstensi** di server, cek **magic bytes / konten asli** (idealnya *re-encode* gambar dengan library seperti Pillow/GD).
- Ganti nama file secara acak (UUID), simpan di **luar web root** atau object storage terpisah, dan nonaktifkan eksekusi script di direktori penyimpanan upload.

```python
from pathlib import Path
from uuid import uuid4
from PIL import Image

ALLOWED_EXTS = {".jpg", ".jpeg", ".png"}


def save_verified_image(upload_stream, original_name: str, dest_dir: Path) -> str:
    ext = Path(original_name).suffix.lower()
    if ext not in ALLOWED_EXTS:
        raise ValueError("Ekstensi tidak diizinkan")

    # Verifikasi konten asli file gambar, bukan header Content-Type
    with Image.open(upload_stream) as img:
        img.verify()

    new_name = f"{uuid4().hex}{ext}"
    ...
    return new_name
```

## Pelajaran

- **Hal baru:** Header `Content-Type` pada request upload adalah input dari klien yang tidak boleh dipercaya.
- **Yang akan kucek lebih dulu lain kali:** Jika upload file ditolak dengan pesan tipe MIME tidak valid, cek apakah server hanya memeriksa `Content-Type` tanpa memvalidasi ekstensi dan isi file yang sebenarnya.
