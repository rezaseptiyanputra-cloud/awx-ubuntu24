# CIS Ubuntu 24.04 – Playbook sederhana untuk AWX

Satu playbook, 30 kontrol CIS Ubuntu 24.04 LTS v2.0.0.

## Struktur repo Git
```
cis-ubuntu2404/
├── cis_ubuntu2404.yml   <- playbook
├── inventory.ini        <- hanya untuk tes dari CLI (AWX pakai inventory sendiri)
└── README.md
```
Push folder ini ke GitLab/GitHub. AWX akan mengambil playbook dari repo tersebut.

## Setup di AWX (sekali saja)

**1. Credential** (Resources → Credentials → Add)
- Type: **Machine**
- Username: user SSH biasa yang punya sudo (**jangan root**, karena playbook mematikan login root via SSH)
- Password atau SSH Private Key
- Privilege Escalation Method: **sudo**, isi password sudo kalau perlu

Kalau repo Git-nya private, buat juga credential type **Source Control**.

**2. Project** (Resources → Projects → Add)
- Source Control Type: **Git**
- Source Control URL: URL repo
- Centang **Update Revision on Launch**

**3. Inventory** (Resources → Inventories → Add)
- Tambahkan host Ubuntu 24.04 yang mau di-hardening

**4. Job Template** (Resources → Templates → Add → Job Template)
- Job Type: **Check** dulu (dry-run), nanti ganti ke **Run**
- Inventory, Project, Credential: pilih yang tadi dibuat
- Playbook: `cis_ubuntu2404.yml`
- Centang **Privilege Escalation**
- Centang **Show Changes** (supaya terlihat apa yang berubah)

**5. Survey (opsional)**: buat nilai bisa diubah saat launch tanpa edit kode

| Question | Variable name | Type | Default |
|---|---|---|---|
| SSH LogLevel | `ssh_loglevel` | Multiple choice: VERBOSE, INFO | VERBOSE |
| Password history | `password_history` | Integer | 24 |
| Gagal login sebelum lock (max 5) | `lockout_attempts` | Integer (1–5) | 5 |
| Lama lock dalam detik (≥900) | `lockout_time` | Integer | 900 |
| Panjang minimal password (≥14) | `password_minlen` | Integer (min 14) | 14 |

## Menjalankan per poin CIS
Setiap task diberi tag sesuai ID CIS. Di Job Template, isi kolom **Job Tags**:
- Satu poin: `5.1.20`
- Beberapa poin: `5.1.10,5.1.11,5.1.20`
- Kosongkan untuk menjalankan semua poin

Untuk mengecualikan poin tertentu, isi **Skip Tags** (contoh: `5.1.20`).

## Urutan menjalankan
1. Launch dengan Job Type **Check** ke 1 server tes → baca task yang `changed`
2. Ganti ke **Run** → jalankan ke server tes
3. Buka sesi SSH **baru** ke server tes. Pastikan login dan `sudo` masih bisa
4. Kalau aman, baru jalankan ke server lain

## Arti hasil
- **changed**: setting diubah oleh playbook
- **ok**: setting sudah sesuai CIS
- Task **"Hasil"** di poin 5.2.5 dan 5.4.2.x: kalau list-nya kosong `[]` berarti aman. Kalau ada isinya, perbaiki manual

## Daftar kontrol
| Bagian | Kontrol CIS |
|---|---|
| Paket | 1.3.1.1, 5.2.1 |
| SSH | 5.1.2, 5.1.3, 5.1.10, 5.1.11, 5.1.14, 5.1.19, 5.1.20, 5.1.22 |
| Sudo | 5.2.5 |
| Password & lockout | 5.3.2.4, 5.3.3.1.1, 5.3.3.1.2, 5.3.3.2.2, 5.3.3.2.6, 5.3.3.2.7 (+ prasyarat 5.3.2.2 dan 5.3.2.3, ikut jalan otomatis dengan tag-nya) |
| Akun root (cek saja) | 5.4.2.1, 5.4.2.2, 5.4.2.3 |
| Logging | 6.1.1.1.1, 6.1.1.1.6, 6.1.1.1.7 |
| Permission file | 7.1.1, 7.1.3, 7.1.5, 7.1.7 |
| Akun tanpa password | 7.2.2 |

## Catatan
- User terkunci karena salah password? Buka dengan: `sudo faillock --user <nama> --reset`
- Root juga tidak boleh memakai lagi 24 password terakhirnya (`enforce_for_root`)
- Akun yang password-nya kosong akan langsung di-lock
- Kalau `sshd -t` gagal, SSH tidak di-restart, jadi sesi yang sedang berjalan tetap aman. Perbaiki file `/etc/ssh/sshd_config.d/00-cis.conf` lalu jalankan ulang

## Tes dari CLI (tanpa AWX)
```bash
ansible-playbook -i inventory.ini cis_ubuntu2404.yml --check --diff
ansible-playbook -i inventory.ini cis_ubuntu2404.yml
```
