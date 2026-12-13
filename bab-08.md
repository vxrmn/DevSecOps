# Praktikum Bab 8 - Docker Security: Hardening, Secrets, Trivy, dan Private Registry

Praktikum dijalankan pada Windows dengan Docker Desktop dan WSL 2, dari direktori `~/docker-lab/bab-8`. Lab membangun aplikasi Flask sebagai image Docker non-root, mengelola secret sebagai file runtime, mengeraskan konfigurasi container, memindai image dengan Trivy, dan menyiapkan private registry.

> Nilai credential yang terlihat pada screenshot hanya untuk lab. Jangan gunakan ulang di lingkungan nyata. File `.env`, secret aktif, private key, dan hash autentikasi registry tidak boleh dibagikan atau dimasukkan ke Git.

## 1. Siapkan direktori

![Struktur direktori praktikum Bab 8](images/bab-08/01-direktori.png)

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
ls -la
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

`mkdir -p` membuat direktori aplikasi, secret, aset registry, script, dan laporan. `chmod 700` membatasi akses direktori registry dan secret kepada pemiliknya. `reports/.gitkeep` menandai direktori laporan agar tetap ada saat disimpan di Git.

## 2. Buat template environment

![File .env.example](images/bab-08/02-env-example.png)

Buat `.env.example`:

```dotenv
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
```

Nilai di atas adalah credential sintetis untuk latihan lokal. Jangan menggunakannya pada sistem nyata.

## 3. Buat konfigurasi lokal `.env`

![Salin template ke .env](images/bab-08/03-copy-env.png)

```bash
cp .env.example .env
chmod 600 .env
```

`cp` menyalin template menjadi konfigurasi lokal yang dibaca Docker Compose. `chmod 600` membatasi akses file kepada pemiliknya. Jangan unggah atau bagikan `.env`.

## 4. Atur `.gitignore`

![File .gitignore](images/bab-08/04-gitignore.png)

Buat `.gitignore`:

```gitignore
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
```

Aturan ini mengabaikan konfigurasi lokal, secret aktif, aset autentikasi dan sertifikat, arsip image, log, serta laporan. File contoh secret dan placeholder laporan tetap dapat dilacak.

## 5. Atur `.dockerignore`

![File .dockerignore](images/bab-08/05-dockerignore.png)

Buat `.dockerignore`:

```dockerignore
.git
.gitignore
.env
secrets/
registry/
reports/
scripts/
compose.yaml
**/__pycache__/
**/*.py[cod]
**/*.log
**/*.tar
```

Konfigurasi ini mengurangi build context serta mencegah secret, sertifikat, laporan, dan file lokal lain ikut terkirim ke Docker saat build.

## 6. Pin dependency aplikasi

![File app/requirements.txt](images/bab-08/06-requirements.png)

Buat `app/requirements.txt`:

```text
Flask==3.1.3
gunicorn==26.2.0
```

Versi dependency dipin agar hasil build lebih konsisten. Perbarui versi melalui proses terencana dan jalankan pemindaian image setelah perubahan.

## 7. Buat aplikasi Flask

![File app/app.py](images/bab-08/07-app.png)

Buat `app/app.py`:

```python
import os
from pathlib import Path

from flask import Flask, jsonify


app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")
MIN_SECRET_BYTES = 32


def secret_ready() -> bool:
    """Secret siap bila dapat dibaca UID aplikasi dan cukup panjang."""
    try:
        return len(SECRET_PATH.read_bytes().strip()) >= MIN_SECRET_BYTES
    except OSError:
        return False


@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_ready=secret_ready(),
    )


@app.get("/health")
def health():
    if not secret_ready():
        return jsonify(status="degraded", reason="secret_unavailable"), 503
    return jsonify(status="ok"), 200
```

Aplikasi memeriksa bahwa secret tersedia dan dapat dibaca, tetapi tidak pernah menampilkan nilainya. Endpoint `/` membantu memverifikasi UID/GID proses dan status secret. Endpoint `/health` mengembalikan HTTP `503` jika secret tidak siap.

## 8. Buat Dockerfile non-root

![File app/Dockerfile](images/bab-08/08-dockerfile.png)

Buat `app/Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.11.18-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \\
    PIP_NO_CACHE_DIR=1

WORKDIR /build

COPY app/requirements.txt ./requirements.txt

RUN python -m venv /opt/venv \\
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt


FROM python:3.11.18-slim AS runtime

ARG APP_UID=10001
ARG APP_GID=10001

ENV PATH="/opt/venv/bin:${PATH}" \\
    PYTHONDONTWRITEBYTECODE=1 \\
    PYTHONUNBUFFERED=1

RUN groupadd --gid "${APP_GID}" appgroup \\
    && useradd \\
        --uid "${APP_UID}" \\
        --gid "${APP_GID}" \\
        --no-create-home \\
        --shell /usr/sbin/nologin \\
        appuser

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app/app.py ./app.py

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \\
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:8080", "--workers=2", "--threads=2", "--worker-tmp-dir=/tmp", "--access-logfile=-", "--error-logfile=-", "app:app"]
```

Dockerfile menggunakan multi-stage build dan menjalankan proses sebagai UID/GID `10001`, bukan root. Dependency dipasang pada virtual environment di tahap builder, lalu virtual environment disalin ke image runtime.

## 9. Buat contoh format secret

![File secrets/app_secret.txt.example](images/bab-08/09-secret-example.png)

Buat `secrets/app_secret.txt.example`:

```text
GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB
```

File tersebut hanya contoh format, bukan secret aktif. Pada langkah berikutnya buat secret acak tersendiri untuk lab. Jangan menyalin placeholder ini sebagai nilai secret.

## 10. Buat konfigurasi Docker Compose

![Konfigurasi Docker Compose](images/bab-08/10-compose.png)

Buat `compose.yaml` sesuai konfigurasi pada gambar. File ini mendefinisikan aplikasi non-root dengan root filesystem read-only, batas resource, secret file, registry TLS dan autentikasi, serta Trivy pada profile `tools`.

Pastikan `build.context` adalah direktori Bab 8 (`.`), sesuai Dockerfile yang menyalin berkas dari `app/`. Network `app-net` dan `registry-net` tidak memakai `internal: true`; port yang dipublikasikan dibatasi ke `127.0.0.1`.

## 11. Buat script aset registry

![Script generate-registry-assets.sh](images/bab-08/11-generate-registry-assets.png)

Buat `scripts/generate-registry-assets.sh` mengikuti kode yang tampak pada gambar. Script menghasilkan sertifikat self-signed dengan SAN `localhost` dan file autentikasi bcrypt `htpasswd`. Script menolak menimpa aset yang sudah ada agar rotasi dilakukan secara sadar.

## 12. Buat script scan Trivy

![Script scan-image.sh](images/bab-08/12-scan-image.png)

Buat `scripts/scan-image.sh` untuk menyimpan image sebagai arsip, mencatat image ID, lalu menjalankan Trivy untuk vulnerability, misconfiguration, secret scan, dan SBOM CycloneDX. Gate memblokir promosi image bila ditemukan vulnerability HIGH/CRITICAL yang dapat diperbaiki.

## 13. Buat script push registry

![Script push-registry.sh](images/bab-08/13-push-registry.png)

Buat `scripts/push-registry.sh` mengikuti kode yang tampak pada gambar. Script hanya melakukan push setelah security gate lulus dan memastikan image ID belum berubah sejak dipindai. Setelah push, image di-pull kembali dan identitas, katalog, tag, serta digest diverifikasi.

## 14. Buat script verifikasi hardening

![Script verify-hardening.sh](images/bab-08/14-verify-hardening.png)

Buat `scripts/verify-hardening.sh` mengikuti kode yang tampak pada gambar. Script menguji UID proses, rootfs read-only, tmpfs `/tmp`, capabilities, `no-new-privileges`, seccomp, akses secret, Docker socket, resource limit, health endpoint, autentikasi registry, dan validasi sertifikat.

## 15. Validasi sintaks dan konfigurasi

![Validasi script, Python, dan Compose](images/bab-08/15-validasi-sintaks.png)

```bash
chmod +x scripts/*.sh
bash -n scripts/generate-registry-assets.sh
bash -n scripts/scan-image.sh
bash -n scripts/push-registry.sh
bash -n scripts/verify-hardening.sh
python3 -m py_compile app/app.py
docker compose config --quiet
```

`bash -n` memeriksa sintaks tanpa menjalankan script. `py_compile` memeriksa sintaks Python dan `docker compose config --quiet` memvalidasi konfigurasi Compose.

## 16. Buat secret dan aset registry

![Membuat secret dan aset registry](images/bab-08/16-generate-assets.png)

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
```

Periksa mode file:

```bash
stat -c '%a %n' secrets secrets/app_secret.txt registry registry/certs registry/auth registry/certs/domain.crt registry/certs/domain.key registry/auth/htpasswd
```

Direktori diharapkan bermode `700`, sertifikat publik `644`, sedangkan secret aplikasi, private key, dan `htpasswd` `444`. Jangan mencetak atau membagikan nilai secret.

## 17. Verifikasi sertifikat registry

![Memeriksa sertifikat registry](images/bab-08/17-verify-certificate.png)

```bash
openssl x509 -in registry/certs/domain.crt -noout -subject -issuer -dates -ext subjectAltName
```

Pastikan SAN berisi `DNS:localhost` dan `IP Address:127.0.0.1`. Sertifikat self-signed ini hanya untuk lab.

## 18. Build image aplikasi

![Build image pens-web](images/bab-08/18-build-image.png)

```bash
docker compose build --pull app
```

Perintah membangun image aplikasi dan meminta base image diperbarui.

## 19. Jalankan aplikasi dan registry

![Status aplikasi dan registry](images/bab-08/19-compose-up.png)

```bash
docker compose up -d app registry
docker compose ps
```

Pastikan kedua service berstatus `Up` dan aplikasi akhirnya `healthy`. Binding port yang diharapkan adalah `127.0.0.1:8088` untuk aplikasi dan `127.0.0.1:5000` untuk registry.

## 20. Verifikasi aplikasi dan secret

![Response aplikasi menunjukkan UID non-root dan secret siap](images/bab-08/20-app-response.png)

```bash
curl --fail --silent --show-error http://127.0.0.1:8088/ | python3 -m json.tool
```

Response yang diharapkan menunjukkan UID/GID `10001`, status `running`, dan `secret_ready: true`. Aplikasi tidak mengembalikan nilai secret.

## 21. Jalankan pengujian hardening

![Hasil verify-hardening.sh](images/bab-08/21-verify-hardening-result.png)

```bash
./scripts/verify-hardening.sh
```

Hasil `[PASS]` membuktikan kontrol yang dicakup script aktif. Simpan konfigurasi runtime sebagai evidence:

![File evidence konfigurasi runtime](images/bab-08/22-runtime-evidence.png)

```bash
docker inspect "$(docker compose ps -q app)" --format '{{json .HostConfig}}' > reports/app-hostconfig.json
docker image inspect pens-web:1.0 --format '{{json .Config}}' > reports/app-image-config.json
```

## 22. Scan image dan periksa security gate

![Trivy scan dan security gate](images/bab-08/23-trivy-scan.png)

```bash
./scripts/scan-image.sh
cat reports/gate-status.txt
cat reports/trivy-version.txt
cat reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

![Status gate PASS dan checksum laporan](images/bab-08/24-gate-checksum.png)

`PASS` berarti gate yang dikonfigurasi tidak menemukan vulnerability HIGH/CRITICAL yang dapat diperbaiki. Ini bukan bukti image bebas seluruh risiko. Jika `BLOCKED`, tinjau temuan dan jangan mengubah status gate secara manual.

## 23. Push dan pull melalui private registry

![Push, pull, dan verifikasi private registry](images/bab-08/25-push-registry.png)

Jalankan setelah gate lulus:

```bash
./scripts/push-registry.sh
```

Script memverifikasi autentikasi, image ID, push/pull, katalog, tag, dan digest. Validasi TLS dilakukan menggunakan klien dengan CA lab; push ke `localhost` saja bukan bukti bahwa Docker Engine memvalidasi sertifikat.

## 24. Pastikan secret tidak tertanam di image

![Secret tidak ditemukan pada history dan filesystem image](images/bab-08/26-secret-image-check.png)

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt

if grep -qF -f secrets/app_secret.txt reports/docker-history.txt; then
  echo "[FAIL] Nilai secret ditemukan pada history image."
else
  echo "[PASS] Nilai secret tidak ditemukan pada history image."
fi
```

Periksa filesystem image dengan mengirim nilai secret melalui stdin:

```bash
docker run --rm -i --network none --entrypoint sh pens-web:1.0 \
  -c 'read -r s
      if grep -rqsF -- "$s" /app /opt /etc /usr/local; then
        echo "[FAIL] Nilai secret ditemukan pada filesystem image."; exit 1
      fi
      echo "[PASS] Nilai secret tidak ditemukan pada filesystem image."' \
  < secrets/app_secret.txt
```

PASS menunjukkan nilai secret aktif tidak ditemukan pada history image dan direktori yang diperiksa. Pemeriksaan ini tidak menggantikan review build context atau laporan secret scanner.

## Hasil dan batasan

- Aplikasi berjalan sebagai UID/GID non-root `10001`, dengan root filesystem read-only dan batas resource.
- Secret dipasang sebagai file runtime dan tidak dicetak aplikasi.
- Trivy memindai arsip image tanpa Docker socket serta menghasilkan laporan dan SBOM.
- Registry hanya menerima push setelah gate lulus dan identitas image diverifikasi.
- Sertifikat self-signed dan credential yang digunakan hanya untuk lab lokal, bukan produksi.
- Temuan scanner tetap perlu ditriase; base image harus diperbarui dan dipindai berkala.
