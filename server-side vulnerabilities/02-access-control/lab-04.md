# User ID controlled by request parameter, with unpredictable user IDs

**Topik:** Access control | **Level:** Apprentice | **Tanggal:** 2026-12-30

## Celahnya apa

Horizontal privilege escalation (IDOR). Aplikasi mengambil data akun berdasarkan parameter `id` berupa GUID yang sulit ditebak, tetapi GUID milik user lain (`carlos`) bocor di halaman publik blog dan server tidak memverifikasi apakah `id` tersebut milik user yang sedang login.

## Petunjuk awal

- Setelah login sebagai `wiener:peter`, halaman akun memakai URL `/my-account?id=<guid-wiener>`.
- GUID tidak bisa ditebak langsung, tapi link nama penulis pada artikel blog memuat `?userId=<guid-penulis>`.

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Login dengan akun `wiener:peter` dan buka **My Account** | URL menampilkan `/my-account?id=<guid-wiener>`. |
| 2 | Buka artikel blog yang ditulis `carlos` dan cek link profil penulis | Didapat `<guid-carlos>` dari `/blogs?userId=<guid-carlos>`. |
| 3 | Ganti parameter `id` di `/my-account?id=<guid-carlos>` | Halaman akun `carlos` terbuka dan API key-nya tampil. |
| 4 | Submit API key `carlos` | Lab selesai. |

## Payload yang berhasil

```http
GET /my-account?id=<guid-carlos> HTTP/1.1
Cookie: session=<session_wiener>
```

## Kenapa berhasil

1. Server memakai GUID hanya sebagai upaya menghindari enumerasi, bukan sebagai pengganti otorisasi.
2. Endpoint `/my-account` tidak memeriksa kecocokan antara parameter `id` di request dengan user yang sedang login pada sesi aktif.
3. GUID `carlos` diekspos di halaman publik (`/blogs?userId=...`).

## Dampak di dunia nyata

User biasa bisa membaca data privat (API key, email, informasi akun) milik pengguna lain selama ID/GUID-nya bisa ditemukan lewat URL publik, response API, log, atau fitur share.

## Cara mencegah

- Ambil identitas user langsung dari **server-side session**, bukan dari parameter `id` yang dikirim klien.
- Jika endpoint memang butuh menerima ID objek, wajib lakukan **ownership check** (pastikan pemilik resource = user yang login).
- Hindari mengekspos ID internal/sensitif di halaman publik jika tidak perlu.

```python
@app.route("/my-account")
@login_required
def my_account():
    # Ambil langsung dari session, bukan request.args.get("id")
    user = get_user_by_id(session["user_id"])
    return render_template("my_account.html", user=user)
```

## Pelajaran

- **Hal baru:** GUID/UUID tidak membuat endpoint aman dari IDOR jika tidak ada pemeriksaan kepemilikan di server.
- **Yang akan kucek lebih dulu lain kali:** Jika parameter ID berupa UUID/GUID acak, cari apakah ID target bocor di halaman publik lain (profil, komentar, postingan, atau response JSON).
