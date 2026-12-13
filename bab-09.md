# Praktikum Bab 9 - Identity and Access Management dengan Keycloak di Docker

Praktikum dijalankan pada Windows dengan Docker Desktop dan WSL 2, dari direktori `~/docker-lab/bab-09`. Keycloak menggunakan PostgreSQL sebagai database, lalu aplikasi Flask memakai OpenID Connect Authorization Code Flow dengan PKCE S256. Role `viewer` dan `admin` digunakan untuk menguji RBAC.

Referensi materi: [Bab 9 — Identity and Access Management dengan Keycloak di Docker](https://github.com/ferryas-pens/devsecops/blob/main/bab-09.md).

Kumpulan konfigurasi dan script Bab 9 tersedia di [kumpulan kode Bab 9](scripts/bab-09.md).

> Lab ini ditujukan untuk penggunaan lokal. Keycloak berjalan dengan `start-dev`, aplikasi memakai HTTP, dan cookie sesi tidak disetel `Secure`; jangan memindahkan konfigurasi tersebut ke produksi. Jangan membagikan `.env`, password, client secret, token, atau cookie sesi. Jika credential pernah terlihat di screenshot atau laporan, rotasi sebelum dipakai lagi.

## Tujuan Praktikum

- Memahami pemisahan autentikasi dan otorisasi pada aplikasi web.
- Menghubungkan aplikasi Flask ke Keycloak melalui OpenID Connect Authorization Code Flow dengan PKCE S256.
- Menguji kontrol akses berbasis role dan hardening container dalam lingkungan lokal.

## Konsep Dasar

Keycloak bertindak sebagai penyedia identitas (Identity Provider), sedangkan aplikasi Flask menjadi klien OIDC. Pengguna diarahkan ke Keycloak untuk autentikasi; setelah callback, aplikasi menyimpan profil minimum dan role pada sesi Flask. Autentikasi menjawab siapa pengguna, sementara otorisasi menentukan apakah role yang dimiliki mengizinkan akses ke endpoint. Pada praktikum ini `/viewer` memerlukan role `viewer` dan `/admin` memerlukan role `admin`.

## 1. Siapkan direktori

![Struktur direktori praktikum Bab 9](images/bab-09/01-direktori.png)

```bash
mkdir -p ~/docker-lab/bab-09/{app,realm,scripts,reports}
cd ~/docker-lab/bab-09
ls -la
```

Direktori `app` menyimpan aplikasi Flask dan Dockerfile, `realm` menyimpan konfigurasi Keycloak, `scripts` menyimpan script validasi dan evidence, sedangkan `reports` menyimpan hasil praktikum.

## 2. Buat template environment

![File .env.example](images/bab-09/02-env-example.png)

Buat `.env.example`:

```dotenv
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=GANTI_DENGAN_NILAI_ACAK

KC_BOOTSTRAP_ADMIN_USERNAME=kcadmin
KC_BOOTSTRAP_ADMIN_PASSWORD=GANTI_DENGAN_NILAI_ACAK

FLASK_CLIENT_ID=flask-app
FLASK_CLIENT_SECRET=GANTI_DENGAN_NILAI_ACAK
FLASK_SESSION_SECRET=GANTI_DENGAN_NILAI_ACAK

MAHASISWA_PASSWORD=GANTI_DENGAN_NILAI_ACAK
ADMINLAB_PASSWORD=GANTI_DENGAN_NILAI_ACAK
```

File ini mendokumentasikan variabel yang dibutuhkan. Nilai placeholder bukan credential operasional; konfigurasi lokal berisi nilai acak akan dibuat menggunakan script.

## 3. Atur `.gitignore`

![File .gitignore](images/bab-09/03-gitignore.png)

Buat `.gitignore`:

```gitignore
.env
reports/*
!reports/.gitkeep
__pycache__/
*.py[cod]
.pytest_cache/
```

Aturan ini mencegah credential, laporan lokal, bytecode Python, dan cache test masuk ke Git. Buat placeholder laporan:

```bash
touch reports/.gitkeep
```

## 4. Atur `.dockerignore`

![File .dockerignore](images/bab-09/04-dockerignore.png)

Buat `.dockerignore`:

```dockerignore
.env
.git
.gitignore
reports
realm
scripts
__pycache__
*.pyc
*.pyo
```

Konfigurasi ini mencegah credential, konfigurasi realm, laporan, script, dan file cache yang tidak diperlukan masuk ke build context aplikasi.

## 5. Buat konfigurasi realm Keycloak

![File realm/devsecops-lab-realm.json](images/bab-09/05-realm-json.png)

Buat `realm/devsecops-lab-realm.json` mengikuti konfigurasi yang terlihat pada gambar: realm `devsecops-lab`, role realm `viewer` dan `admin`, client confidential `flask-app`, redirect URI eksak, PKCE S256, dan dua user lab.

Realm mengatur Authorization Code Flow saja. Implicit Flow, Direct Access Grant, service account, dan `fullScopeAllowed` dinonaktifkan. User `mahasiswa1` diberi role `viewer`; `adminlab` diberi role `viewer` dan `admin`. Password user serta client secret diisi dari environment saat realm diimpor.

## 6. Pin dependency aplikasi

![File app/requirements.txt](images/bab-09/06-requirements.png)

Buat `app/requirements.txt`:

```text
Flask==3.1.3
Authlib==1.7.2
gunicorn==26.1.0
requests>=2.32.3
```

Flask, Authlib, dan Gunicorn memakai versi yang dipin; `requests` menggunakan batas versi minimum, bukan pin versi eksak. Karena itu hasil build belum sepenuhnya terkunci ke dependency yang identik. Tinjau dan uji dependency setelah perubahan.

## 7. Buat aplikasi Flask dengan OIDC dan RBAC

![File app/app.py](images/bab-09/07-app-py.png)

Buat `app/app.py` mengikuti kode pada gambar. Aplikasi mendaftarkan Keycloak sebagai OIDC provider melalui metadata discovery, memakai Authorization Code Flow dengan PKCE S256, dan menyimpan hanya profil minimum serta role ke sesi Flask. Token tidak ditampilkan pada halaman atau ditulis ke log.

Endpoint `/viewer` memerlukan role `viewer`; endpoint `/admin` memerlukan role `admin`. Aplikasi mengalihkan pengguna tanpa sesi ke login dan mengembalikan HTTP `403` jika pengguna sudah terautentikasi tetapi tidak memiliki role yang dibutuhkan.

## 8. Buat Dockerfile aplikasi

![File app/Dockerfile](images/bab-09/08-dockerfile.png)

Buat `app/Dockerfile` sesuai isi pada gambar. Image memakai multi-stage build, user non-root UID/GID `10001`, health check, serta Gunicorn sebagai WSGI server. Build context Compose untuk service aplikasi harus menunjuk ke direktori `app` agar `requirements.txt` dan `app.py` dapat disalin.

## 9. Buat Docker Compose

![File compose.yaml](images/bab-09/09-compose-yaml.png)

Buat `compose.yaml` dengan tiga service:

- `db` menjalankan PostgreSQL dengan volume persisten dan health check; port database tidak dipublikasikan ke host.
- `keycloak` menjalankan Keycloak dalam mode development, mengimpor realm, dan memakai PostgreSQL. Port browser `8080` dan readiness `9000` hanya diikat ke `127.0.0.1`.
- `app` menjalankan Flask sebagai non-root, dengan root filesystem read-only, capability di-drop, batas PID/memori, dan port lokal `5000`.

Semua service berkomunikasi pada network Compose. Pastikan versi image, environment, volume, alias hostname `keycloak.localhost`, dan port sesuai konfigurasi pada gambar.

## 10. Buat script pembangkit `.env`

![File scripts/generate-env.sh](images/bab-09/10-generate-env.png)

Buat `scripts/generate-env.sh` sesuai kode pada gambar. Script menghasilkan password acak untuk database, administrator Keycloak, client Flask, session Flask, serta kedua user lab. File dibuat dengan permission terbatas dan script menolak menimpa `.env` yang sudah ada.

## 11. Buat script validasi lab

![File scripts/validate-lab.sh](images/bab-09/11-validate-lab.png)

Buat `scripts/validate-lab.sh` sesuai kode pada gambar. Validasi mencakup struktur JSON realm, konfigurasi client OIDC, PKCE, redirect URI, role user, Dockerfile non-root, konfigurasi Compose, serta sintaks aplikasi Python.

## 12. Buat script pengujian negatif

![File scripts/negative-tests.sh](images/bab-09/12-negative-tests.png)

Buat `scripts/negative-tests.sh` sesuai kode pada gambar. Script menguji akses viewer/admin tanpa sesi, redirect URI yang tidak terdaftar, permintaan authorization tanpa PKCE, dan penolakan Direct Access Grant. Pengujian Direct Grant menggunakan akun yang tidak ada dan password sintetis, bukan password pengguna nyata.

## 13. Buat script pengumpulan evidence

![File scripts/collect-evidence.sh](images/bab-09/13-collect-evidence.png)

Buat `scripts/collect-evidence.sh` sesuai kode pada gambar. Script menyimpan status service, image, konfigurasi Compose tanpa interpolasi, log, readiness Keycloak, metadata OIDC, health aplikasi, dan checksum sumber ke `reports/`. Periksa isi laporan sebelum dibagikan; jangan memasukkan `.env`, token, atau cookie sesi.

## 14. Buat `.env` dan validasi konfigurasi

Berikan izin eksekusi pada script, buat environment lokal, lalu jalankan validasi:

```bash
chmod +x scripts/*.sh
./scripts/generate-env.sh
ls -l .env
```

![Environment lokal dibuat dengan permission terbatas](images/bab-09/14-generate-env-result.png)

File `.env` menyimpan credential acak dengan permission terbatas. Simpan password user dari `.env` ke password manager lokal. Jangan menampilkan atau membagikan isi file tersebut.

Jalankan validasi realm dan Compose:

![Validasi realm dan daftar service serta image](images/bab-09/15-validate-config.png)

```bash
./scripts/validate-lab.sh
docker compose config --services
docker compose config --images
```

Pastikan validasi menampilkan `PASS`. Simpan password user dari `.env` ke password manager lokal. Jangan menampilkan seluruh isi `.env` pada screenshot atau laporan.

## 15. Build dan jalankan lab

![Build image aplikasi Flask](images/bab-09/16-build-app.png)

```bash
docker compose pull
docker compose build --pull app
```

`docker compose pull` mengambil image PostgreSQL dan Keycloak. Image Flask dibangun lokal dari `app/Dockerfile`, sehingga dibangun dengan perintah kedua.

![Menjalankan service dan memeriksa status Compose](images/bab-09/17-compose-up.png)

```bash
docker compose up -d
docker compose ps
docker compose logs --tail 100 keycloak
```

Tunggu endpoint readiness Keycloak dan health aplikasi:

![Keycloak readiness dan metadata OIDC](images/bab-09/18-readiness-oidc.png)

```bash
until curl --fail --silent http://localhost:9000/health/ready >/dev/null; do sleep 3; done
curl --fail http://localhost:5000/healthz
curl --fail http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration \
  | python3 -m json.tool | sed -n '1,30p'
```

Jika loop readiness terlalu lama, cek port mapping dengan `docker compose ps` dan log Keycloak dengan `docker compose logs --tail 100 keycloak`. Pastikan port `9000` dipublikasikan ke `127.0.0.1` pada Compose.

## 16. Uji login dan RBAC

![Halaman utama aplikasi sebelum login](images/bab-09/19-app-before-login.png)

1. Buka `http://localhost:5000` lalu pilih **Login**.

![Form login Keycloak](images/bab-09/20-keycloak-login.png)

2. Login sebagai `mahasiswa1` dengan password yang dihasilkan script.

![Identitas mahasiswa1 dan role viewer](images/bab-09/21-user-viewer-identity.png)

3. Pastikan identitas tervalidasi menampilkan claim minimum dan role `viewer`.

![Akses endpoint viewer berhasil](images/bab-09/22-viewer-pass.png)

4. Akses `/viewer`; hasil yang diharapkan HTTP `200`.

![Akses endpoint admin ditolak untuk mahasiswa1](images/bab-09/23-admin-forbidden.png)

5. Akses `/admin`; hasil yang diharapkan HTTP `403` karena `mahasiswa1` tidak memiliki role `admin`.
6. Pilih **Logout SSO**, lalu login sebagai `adminlab`.
7. Uji `/viewer` dan `/admin`; keduanya diharapkan HTTP `200`.

HTTP `403` untuk `mahasiswa1` pada endpoint admin adalah hasil yang benar: autentikasi berhasil, tetapi otorisasi tidak mengizinkan akses.

Bukti gambar yang tersedia menunjukkan identitas dan role `viewer` milik `mahasiswa1`, akses `/viewer` berhasil, dan akses `/admin` ditolak dengan `403`. Belum ada gambar hasil login `adminlab` atau respons sukses dari `/admin`; perlakukan hasil untuk akun admin sebagai langkah uji yang perlu didokumentasikan, bukan sebagai hasil yang sudah dibuktikan oleh screenshot.

## 17. Jalankan pengujian negatif

Keluar dari sesi browser agar cookie tidak memengaruhi pengujian, lalu jalankan:

![Hasil pengujian negatif OIDC dan RBAC](images/bab-09/24-negative-tests.png)

```bash
./scripts/negative-tests.sh | tee reports/negative-tests.txt
```

Hasil yang diharapkan menunjukkan akses tanpa sesi dialihkan ke login, redirect URI tidak sah dan permintaan tanpa PKCE ditolak, serta Direct Access Grant tidak menghasilkan token.

## 18. Periksa hardening dan persistensi

![Pemeriksaan user, filesystem, resource limit, dan persistensi realm](images/bab-09/25-hardening-persistence.png)

```bash
docker compose exec app id
docker inspect "$(docker compose ps -q app)" \
  --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{json .HostConfig.CapDrop}} Pids={{.HostConfig.PidsLimit}} Memory={{.HostConfig.Memory}}'
docker compose exec app sh -c 'touch /should-fail'
docker compose exec app sh -c 'touch /tmp/allowed && test -f /tmp/allowed'
```

Aplikasi seharusnya berjalan sebagai UID `10001`; filesystem root harus read-only, sehingga penulisan ke `/should-fail` gagal. Penulisan pada `/tmp` seharusnya berhasil.

Periksa realm pada database, restart Keycloak, lalu pastikan realm tetap tersedia:

```bash
docker compose exec db psql -U keycloak -d keycloak \
  -c 'SELECT COUNT(*) AS realm_count FROM realm;'
docker compose restart keycloak
curl --fail http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration >/dev/null
```

Persistensi berasal dari volume PostgreSQL. Jangan menghapus volume jika data lab masih dibutuhkan.

## 19. Kumpulkan evidence

![Pengumpulan evidence dan manifest checksum](images/bab-09/26-collect-evidence.png)

```bash
./scripts/collect-evidence.sh
find reports -maxdepth 1 -type f -printf '%f\n' 2>/dev/null | sort
sha256sum reports/* > reports-manifest-sha256.txt
```

Tinjau semua file di `reports/` sebelum diserahkan. Evidence dapat mencakup status container, health, metadata OIDC, konfigurasi realm yang aman, dan hasil allow/deny. Token, cookie, password, dan client secret bukan evidence yang boleh dibagikan.

## Hasil dan batasan

- Login berlangsung melalui OIDC Authorization Code Flow dengan PKCE S256.
- Keycloak mengelola realm, client, user, dan role; aplikasi Flask tetap menegakkan RBAC pada setiap endpoint.
- Bukti yang tersedia menunjukkan `mahasiswa1` dapat mengakses `/viewer` dan menerima `403` pada `/admin`. Realm memberi `adminlab` role `viewer` dan `admin`; akses sukses akun tersebut perlu evidence tersendiri.
- Keycloak menggunakan `start-dev` dan HTTP loopback untuk latihan lokal saja. Produksi memerlukan TLS, hostname tervalidasi, secret manager, backup dan uji restore, high availability, monitoring, serta prosedur upgrade.
- Logout lokal menghapus sesi Flask; logout SSO juga mengakhiri sesi pada Keycloak. Access token yang telah diterbitkan tidak otomatis dicabut hanya karena cookie lokal dihapus.

## Analisis

Evidence readiness dan metadata OIDC menunjukkan layanan Keycloak tersedia dan menerbitkan konfigurasi provider. Pengujian negatif mencatat akses tanpa sesi dialihkan ke login, redirect URI tidak terdaftar ditolak, permintaan tanpa PKCE ditolak, dan Direct Access Grant tidak menghasilkan token. Uji container menunjukkan proses berjalan sebagai UID `10001`, root filesystem read-only, capability di-drop, dan penulisan ke `/tmp` tersedia. Screenshot persistensi menunjukkan dua realm tercatat sebelum restart dan endpoint OIDC kembali dapat diakses setelah Keycloak direstart.
