# Unprotected admin functionality with unpredictable URL

**Topik:** Access control | **Level:** Apprentice | **Tanggal:** 2026-12-29

## Celahnya apa

Broken access control pada panel admin dengan URL acak (tidak mudah ditebak). URL tersebut tetap bocor di source code JavaScript sisi klien (`<script>`) dan endpoint admin tidak punya pengecekan otorisasi di server.

## Petunjuk awal

- URL admin tidak ada di navigasi maupun `/robots.txt`.
- Di HTML/JavaScript halaman utama terdapat blok script yang menampilkan link admin jika `isAdmin` bernilai `true` — lengkap dengan path seperti `/admin-xxxxxx`.

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Cek `/robots.txt` dan `/administrator-panel` | Tidak ditemukan / bukan path yang benar. |
| 2 | Inspect page source halaman utama | Ditemukan script `adminPanelTag.setAttribute('href', '/admin-xxxxxx')`. |
| 3 | Akses `GET /admin-xxxxxx` langsung tanpa login | `200 OK`, panel admin terbuka. |
| 4 | Klik **Delete** pada user `carlos` | User `carlos` terhapus dan lab selesai. |

## Payload yang berhasil

```http
GET /admin-xxxxxx HTTP/1.1
GET /admin-xxxxxx/delete?username=carlos HTTP/1.1
```

*(Ganti `xxxxxx` sesuai path yang muncul di source code lab.)*

## Kenapa berhasil

1. Aplikasi menaruh path admin di kode JavaScript yang dikirim ke browser semua user.
2. Endpoint admin tidak memverifikasi sesi maupun role admin di sisi server — hanya mengandalkan URL yang "sulit ditebak" (*security by obscurity*).

## Dampak di dunia nyata

Siapa pun yang melihat source code atau file JS publik bisa langsung mengakses panel admin, menghapus akun, atau memanipulasi data tanpa autentikasi.

## Cara mencegah

- Terapkan **authorization check di sisi server** pada setiap endpoint admin (jangan mengandalkan URL acak atau pengecekan `isAdmin` di frontend).
- Jangan mengirim route, logika, atau secret khusus admin ke bundle JavaScript publik.

```python
@app.route("/admin-panel")
@require_admin  # verifikasi sesi & role di server
def admin_panel():
    ...
```

## Pelajaran

- **Hal baru:** URL acak tetap tidak aman jika bocor di HTML/JS dan tidak dijaga otorisasi server.
- **Yang akan kucek lebih dulu lain kali:** Cek **View Source**, file `.js`, dan respons HTTP di Burp untuk mencari route tersembunyi atau kondisi seperti `isAdmin`.
