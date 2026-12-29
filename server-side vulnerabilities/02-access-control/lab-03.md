# User role controlled by request parameter

**Topik:** Access control | **Level:** Apprentice | **Tanggal:** 2026-12-30

## Celahnya apa

Broken access control (vertical privilege escalation). Aplikasi menentukan hak akses admin berdasarkan nilai cookie `Admin` yang dikirim dari sisi klien (`Admin=false`), sehingga user biasa bisa memodifikasinya menjadi `Admin=true`.

## Petunjuk awal

- Setelah login sebagai `wiener:peter`, muncul cookie `Admin=false` selain cookie `session`.
- Mengakses `/admin` saat `Admin=false` ditolak.

## Yang kucoba

| No | Percobaan | Hasil |
|----|-----------|-------|
| 1 | Login dengan akun `wiener:peter` | Dapat cookie `session=...; Admin=false`. |
| 2 | Akses `GET /admin` | Ditolak (tidak punya akses admin). |
| 3 | Ubah cookie `Admin=false` menjadi `Admin=true` lalu akses `/admin` | Panel admin terbuka. |
| 4 | Klik **Delete** pada user `carlos` (`GET /admin/delete?username=carlos`) | User `carlos` terhapus dan lab selesai. |

## Payload yang berhasil

```http
GET /admin/delete?username=carlos HTTP/1.1
Cookie: session=<session_id>; Admin=true
```

## Kenapa berhasil

Server langsung mempercayai nilai cookie `Admin` dari request klien tanpa memverifikasi role asli user berdasarkan data sesi atau database di sisi server.

## Dampak di dunia nyata

User biasa mana pun bisa menaikkan hak akses menjadi admin hanya dengan mengubah cookie/parameter di browser atau Burp, lalu menghapus akun, mengubah data, atau mengakses fitur sensitif.

## Cara mencegah

- Simpan status role/permission di **server-side session atau database**, bukan di cookie, hidden field, atau parameter yang bisa diedit user.
- Jika memang harus mengirim claim ke klien (misal JWT), wajib ditandatangani dan diverifikasi server — jangan pernah memakai flag plain-text seperti `Admin=true`.

```python
@app.route("/admin/delete", methods=["POST"])
@login_required
def delete_user():
    # Cek role dari data server/DB, bukan request.cookies["Admin"]
    user = get_user_by_id(session["user_id"])
    if user.role != "admin":
        abort(403)
    ...
```

## Pelajaran

- **Hal baru:** Jangan pernah menaruh penentu hak akses (role/flag `Admin`) di parameter atau cookie yang bisa dimanipulasi klien.
- **Yang akan kucek lebih dulu lain kali:** Setelah login, cek semua cookie, header, dan parameter request yang berisi indikator hak akses (`admin`, `role`, `isAdmin`, `privilege`, `group`).
