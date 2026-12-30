# Username enumeration via different responses

**Topik:** Authentication | **Level:** Apprentice | **Tanggal:** 2026-12-30

## Celahnya apa

Username enumeration pada halaman login. Aplikasi menampilkan pesan error yang berbeda untuk username tidak terdaftar (`Invalid username`) dan password salah (`Incorrect password`), sehingga attacker bisa menebak username valid lalu mem-brute-force password-nya tanpa batas percobaan.

## Petunjuk awal

- Login dengan username acak mengembalikan pesan `Invalid username`.
- Tidak terlihat rate limiting, CAPTCHA, atau lockout saat mencoba `POST /login` berulang kali.

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Kirim `POST /login` dengan kredensial acak, kirim ke **Burp Intruder** | Respons `200 OK` berisi `Invalid username`. |
| 2 | Fuzz parameter `username` (Sniper) dengan wordlist username kandidat | Satu username menghasilkan panjang respons berbeda berisi `Incorrect password`. |
| 3 | Fuzz parameter `password` (Sniper) untuk username valid tadi dengan wordlist password | Satu password menghasilkan status `302 Found` (redirect ke `/my-account`). |
| 4 | Login dengan username dan password yang ditemukan | Masuk ke halaman akun dan lab selesai. |

## Payload yang berhasil

```http
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=§test§&password=invalid
```

Setelah username valid ketemu:

```http
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=<valid_username>&password=§test§
```

## Kenapa berhasil

1. Server membocorkan apakah akun ada atau tidak lewat pesan error (`Invalid username` vs `Incorrect password`).
2. Tidak ada mekanisme pembatasan percobaan login (rate limiting / lockout / CAPTCHA), sehingga enumerasi dan brute force bisa diotomatisasi.

## Dampak di dunia nyata

Attacker bisa memetakan daftar username/email valid di sistem, lalu melakukan targeted brute force atau password spraying untuk mengambil alih akun pengguna.

## Cara mencegah

- Gunakan **pesan error yang generik** dan respons yang seragam (misal `Invalid username or password`), baik username salah maupun password salah.
- Samakan waktu respons (hindari perbedaan timing antara user ada vs tidak ada).
- Terapkan **rate limiting**, exponential backoff, account lockout, atau CAPTCHA serta dukung **MFA**.

```python
@app.route("/login", methods=["POST"])
def login():
    user = get_user_by_username(request.form.get("username", ""))
    password = request.form.get("password", "")

    # Pesan & kode status harus sama untuk kedua kasus gagal
    if not user or not verify_password_hash(user.password_hash, password):
        return render_template("login.html", error="Invalid username or password"), 401

    session["user_id"] = user.id
    return redirect("/my-account")
```

## Pelajaran

- **Hal baru:** Pesan error login yang terlalu spesifik membagi masalah brute force menjadi dua langkah yang jauh lebih ringan (tebak username dulu, baru tebak password).
- **Yang akan kucek lebih dulu lain kali:** Di form login, bandingkan isi pesan, panjang respons (`Length`), status code, dan waktu respons saat menguji username valid vs acak.
