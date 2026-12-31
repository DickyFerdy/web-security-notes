# SQL injection vulnerability allowing login bypass

**Topik:** SQL injection | **Level:** Apprentice | **Tanggal:** 2026-12-31

## Celahnya apa

SQL injection pada form login yang memungkinkan authentication bypass. Nilai `username` digabung langsung ke query SQL tanpa parameterized query, sehingga pengecekan password bisa dikomentari dan kita bisa masuk sebagai `administrator` tanpa mengetahui password-nya.

## Petunjuk awal

- Halaman login (`My account`) menerima input `username` dan `password` lewat `POST /login`.
- Tidak ada indikasi validasi karakter khusus atau proteksi terhadap sintaks SQL pada input username.

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Login dengan username `administrator'--` dan password sembarang (mis. `test`) | Langsung masuk ke halaman akun `administrator` dan lab selesai. |

## Payload yang berhasil

Isi pada field **Username** (password bebas):

```text
administrator'--
```

## Kenapa berhasil

Query SQL asli yang dijalankan server kira-kira seperti:

```sql
SELECT * FROM users WHERE username = '<username>' AND password = '<password>'
```

Dengan input `administrator'--`, query berubah menjadi:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'test'
```

- `administrator'` menutup string literal username.
- `--` menandai komentar di SQL sehingga seluruh pengecekan `' AND password = 'test'` diabaikan oleh database.
- Database mengembalikan baris user `administrator`, dan aplikasi langsung menganggap login berhasil.

## Dampak di dunia nyata

- **Pengambilalihan akun penuh (termasuk admin):** attacker bisa login sebagai user mana pun tanpa mengetahui password.
- Bahkan jika tidak tahu nama admin, payload seperti `' OR 1=1--` bisa membuat query mengembalikan baris pertama di tabel `users` (sering kali akun admin).

## Cara mencegah

- Gunakan **parameterized queries (prepared statements)** untuk semua query database.
- Ambil baris user berdasarkan `username` saja, lalu **verifikasi password hash di kode aplikasi** (mis. Argon2/bcrypt) — jangan membandingkan password plaintext di dalam query SQL.

```python
def login_user(cursor, username: str, password: str):
    # Aman: parameterized query + verifikasi hash di aplikasi
    cursor.execute(
        "SELECT id, username, password_hash FROM users WHERE username = %s",
        (username,),
    )
    user = cursor.fetchone()
    if not user or not verify_password_hash(user["password_hash"], password):
        return None
    return user
```

## Pelajaran

- **Hal baru:** SQL injection pada form login memungkinkan kita mengomentari pengecekan password (`--`) hanya lewat field `username`.
- **Yang akan kucek lebih dulu lain kali:** Saat menguji form login, coba payload komentar SQL seperti `admin'--` (atau `'#` untuk MySQL) untuk mengecek apakah query autentikasi rentan.
