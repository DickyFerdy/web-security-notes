# User ID controlled by request parameter with password disclosure

**Topik:** Access control | **Level:** Apprentice | **Tanggal:** 2026-12-30

## Celahnya apa

Broken access control (IDOR) yang dikombinasikan dengan password disclosure. Parameter `id` di `/my-account` bisa diganti menjadi `administrator` tanpa verifikasi kepemilikan, dan server mengembalikan password asli dalam plaintext di atribut `value` pada field `<input type="password">`.

## Petunjuk awal

- Setelah login sebagai `wiener:peter`, halaman akun memakai URL `/my-account?id=wiener`.
- Field password tampil ter-masking (`••••`), tetapi saat di-inspect di HTML/response Burp, atribut `value` berisi password asli (`peter`).

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Login dengan `wiener:peter` dan buka `/my-account?id=wiener` | Terlihat field password terisi otomatis; plaintext ada di atribut `value`. |
| 2 | Ubah parameter menjadi `GET /my-account?id=administrator` | Halaman akun `administrator` terbuka. |
| 3 | Inspect `<input name="password">` / cek response HTML | Didapat password plaintext milik `administrator`. |
| 4 | Logout, login sebagai `administrator`, buka **Admin panel**, lalu hapus `carlos` | User `carlos` terhapus dan lab selesai. |

## Payload yang berhasil

```http
GET /my-account?id=administrator HTTP/1.1
Cookie: session=<session_wiener>
```

Ambil nilai dari HTML response:

```html
<input required type="password" name="password" value="<admin_password>">
```

## Kenapa berhasil

1. Endpoint `/my-account` tidak memverifikasi apakah parameter `id` cocok dengan user yang sedang login.
2. Aplikasi menyimpan atau menampilkan ulang password dalam bentuk plaintext (bukan hash satu arah) di HTML response meskipun di UI terlihat tersembunyi oleh `type="password"`.

## Dampak di dunia nyata

User biasa bisa mengambil alih akun siapa pun — termasuk `administrator` (vertical privilege escalation) — lalu mengontrol penuh aplikasi dan menghapus atau mencuri data.

## Cara mencegah

- Ambil data akun dari **server-side session**, bukan parameter `id` dari klien.
- Simpan password dengan **strong one-way hash** (Argon2 / bcrypt / scrypt), bukan plaintext atau enkripsi dua arah.
- Jangan pernah mengirim ulang password ke frontend/HTML, bahkan di field `type="password"`.

```python
@app.route("/my-account")
@login_required
def my_account():
    # Ambil user dari session, dan jangan kirim password ke template
    user = get_user_by_id(session["user_id"])
    return render_template("my_account.html", username=user.username, email=user.email)
```

## Pelajaran

- **Hal baru:** `type="password"` hanya menyamarkan tampilan di browser, bukan melindungi data di HTML/HTTP response. Password tidak boleh bisa diambil kembali dalam plaintext.
- **Yang akan kucek lebih dulu lain kali:** Saat menemukan IDOR di halaman akun/profil, cek juga response mentah (HTML/JSON) di Burp siapa tahu ada field sensitif seperti password, token, atau API key yang ikut dikirim.
