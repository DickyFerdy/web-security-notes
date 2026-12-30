# 2FA simple bypass

**Topik:** Authentication | **Level:** Apprentice | **Tanggal:** 2026-12-30

## Celahnya apa

Broken 2FA logic (forced browsing). Setelah user melewati langkah pertama login (username dan password), server sudah menganggap user terautentikasi dan tidak memeriksa di endpoint `/my-account` apakah langkah verifikasi 2FA (`/login2`) benar-benar sudah diselesaikan.

## Petunjuk awal

- Alur login terdiri dari `/login` → `/login2` (input kode 2FA) → `/my-account`.
- Saat login sebagai `wiener:peter`, cookie sesi sudah terbit sebelum kode 2FA dimasukkan.

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Login sebagai `wiener:peter`, ambil kode 2FA di email client, masuk `/my-account` | Memahami alur login: `/login` → `/login2` → `/my-account`. |
| 2 | Logout, lalu login sebagai `carlos:montoya` | Redirect ke `/login2` (meminta kode 2FA milik `carlos`). |
| 3 | Ubah URL langsung dari `/login2` ke `/my-account` | Halaman akun `carlos` langsung terbuka tanpa 2FA, lab selesai. |

## Payload yang berhasil

Setelah `POST /login` sukses dengan `carlos:montoya`, langsung kirim:

```http
GET /my-account HTTP/1.1
Cookie: session=<session_carlos_pra_2fa>
```

## Kenapa berhasil

Aplikasi hanya memisahkan tahapan login di level alur redirect UI, tanpa menyimpan dan memeriksa status "2FA sudah terverifikasi" di server session sebelum mengizinkan akses ke `/my-account`.

## Dampak di dunia nyata

Seluruh perlindungan 2FA menjadi tidak berguna. Attacker yang berhasil mendapatkan password korban (dari kebocoran data, phishing, atau brute force) bisa langsung mengambil alih akun meski 2FA aktif.

## Cara mencegah

- Simpan state autentikasi terpisah di **server-side session** (misalnya `pending_2fa_user_id` saat tahap 1 sukses, baru buat `session["user_id"]` dan regenerasi session ID setelah 2FA benar-benar lulus).
- Pastikan semua endpoint terproteksi memeriksa status autentikasi penuh, bukan hanya keberadaan session pra-2FA.

```python
@app.route("/my-account")
def my_account():
    # Hanya izinkan jika tahap 1 + 2FA sudah selesai
    if not session.get("user_id") or not session.get("2fa_verified"):
        return redirect("/login")
    ...
```

## Pelajaran

- **Hal baru:** Multi-step authentication rawan di-bypass jika server sudah memberi sesi penuh sebelum semua langkah verifikasi selesai.
- **Yang akan kucek lebih dulu lain kali:** Pada alur login bertahap (2FA, OTP, KYC, reset password), coba langsung lompat ke URL tujuan akhir (`/my-account`, `/dashboard`) di tengah proses.
