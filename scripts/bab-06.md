# Bab 6

File ini mengumpulkan konfigurasi, aplikasi, query, dan script untuk dua latihan log Bab 6. Simpan setiap blok pada path di judulnya; file Markdown ini sendiri tidak dijalankan. Alur serta hasil praktikum dijelaskan di [panduan Bab 6](../bab-06.md).

## compose.yaml

Stack pertama menerima log container melalui Fluent Bit dan menyimpannya ke PostgreSQL; tiga generator menghasilkan log contoh. Port yang dipublikasikan hanya diikat ke loopback host.

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks:
      - logging-net
    healthcheck:
      test:
        - CMD-SHELL
        - "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"
      interval: 5s
      timeout: 5s
      retries: 12
      start_period: 10s
    restart: unless-stopped

  fluent-bit:
    image: fluent/fluent-bit:4.2.8
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - ./fluent-bit/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro
      - flb-storage:/var/log/flb-storage
    ports:
      - "127.0.0.1:24224:24224"
      - "127.0.0.1:2020:2020"
    networks:
      - logging-net
    depends_on:
      postgres-db:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  generator-auth:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"auth","severity":"INFO","event":"login_test","sequence":%s}\n' "$$i"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit

  generator-api:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"api","severity":"WARN","event":"latency_test","duration_ms":%s}\n' "$$((i * 10))"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit

  generator-worker:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"worker","severity":"ERROR","event":"retry_test","attempt":%s}\n' "$$i"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit

volumes:
  pg-data:
  flb-storage:

networks:
  logging-net:
    driver: bridge
```

## fluent-bit/fluent-bit.conf

Konfigurasi Fluent Bit menerima log Docker, menyimpannya ke PostgreSQL, dan juga mengeluarkan salinan JSON ke stdout.

```nginx
[SERVICE]
    Flush                     1
    Daemon                    Off
    Log_Level                 info
    storage.path              /var/log/flb-storage
    storage.sync              normal
    storage.checksum          on
    storage.backlog.mem_limit 10M
    HTTP_Server               On
    HTTP_Listen               0.0.0.0
    HTTP_Port                 2020

[INPUT]
    Name          forward
    Listen        0.0.0.0
    Port          24224
    Mem_Buf_Limit 10M
    storage.type  filesystem

[OUTPUT]
    Name                     pgsql
    Match                    *
    Host                     postgres-db
    Port                     5432
    User                     ${FLUENTBIT_DB_USER}
    Password                 ${FLUENTBIT_DB_PASSWORD}
    Database                 ${POSTGRES_DB}
    Table                    fluentbit
    storage.total_limit_size 256M

[OUTPUT]
    Name   stdout
    Match  *
    Format json_lines
```

## init/01-init-logging.sh

Init script membuat role penulis Fluent Bit, tabel dan indeks log, view log terbaru, serta privilege minimum yang diperlukan. PostgreSQL menjalankannya saat volume data pertama kali diinisialisasi.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

: "${POSTGRES_USER:?POSTGRES_USER belum diatur}"
: "${POSTGRES_DB:?POSTGRES_DB belum diatur}"
: "${FLUENTBIT_DB_USER:?FLUENTBIT_DB_USER belum diatur}"
: "${FLUENTBIT_DB_PASSWORD:?FLUENTBIT_DB_PASSWORD belum diatur}"

psql \
  --set=ON_ERROR_STOP=1 \
  --username "$POSTGRES_USER" \
  --dbname "$POSTGRES_DB" \
  --set=fb_user="$FLUENTBIT_DB_USER" \
  --set=fb_password="$FLUENTBIT_DB_PASSWORD" <<'SQL'
SELECT format(
    'CREATE ROLE %I LOGIN PASSWORD %L',
    :'fb_user',
    :'fb_password'
)
WHERE NOT EXISTS (
    SELECT 1 FROM pg_roles WHERE rolname = :'fb_user'
)
\gexec

CREATE SCHEMA IF NOT EXISTS logs;

CREATE TABLE IF NOT EXISTS logs.fluentbit (
    tag  TEXT NOT NULL,
    time TIMESTAMP WITHOUT TIME ZONE NOT NULL,
    data JSONB NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_fluentbit_time
    ON logs.fluentbit (time DESC);

CREATE INDEX IF NOT EXISTS idx_fluentbit_tag
    ON logs.fluentbit (tag);

CREATE INDEX IF NOT EXISTS idx_fluentbit_data_gin
    ON logs.fluentbit USING GIN (data);

CREATE OR REPLACE VIEW logs.recent_logs AS
SELECT
    time,
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    left(data ->> 'log', 200) AS log_preview
FROM logs.fluentbit
ORDER BY time DESC
LIMIT 100;

SELECT format(
    'ALTER ROLE %I IN DATABASE %I SET search_path TO logs, public',
    :'fb_user',
    current_database()
)
\gexec

SELECT format('GRANT USAGE, CREATE ON SCHEMA logs TO %I', :'fb_user')
\gexec

SELECT format(
    'GRANT SELECT, INSERT ON TABLE logs.fluentbit TO %I',
    :'fb_user'
)
\gexec

SELECT format('GRANT SELECT ON TABLE logs.recent_logs TO %I', :'fb_user')
\gexec
SQL
```

## pmb-devsecops-lab/app/auth_service.py

Service internal ini memvalidasi login lab, menerbitkan `request_id`, dan mencatat event tanpa menaruh password mentah di log.

```python
"""Internal authentication service for the PMB laboratory."""

from __future__ import annotations

import hashlib
import hmac
import os

from flask import Flask, g, jsonify, request

from common import emit_event, normalize_request_id, require_env


SERVICE = "auth-service"
app = Flask(__name__)
app.config["MAX_CONTENT_LENGTH"] = 16 * 1024


def password_digest(password: str) -> str:
    salt = require_env("LAB_PASSWORD_SALT").encode("utf-8")
    return hashlib.pbkdf2_hmac("sha256", password.encode("utf-8"), salt, 310_000).hex()


def username_fingerprint(username: str) -> str:
    return hashlib.sha256(username.encode("utf-8")).hexdigest()[:12]


@app.before_request
def assign_request_id() -> None:
    g.request_id = normalize_request_id(request.headers.get("X-Request-ID"))


@app.after_request
def attach_request_id(response):
    response.headers["X-Request-ID"] = g.request_id
    response.headers["Cache-Control"] = "no-store"
    return response


@app.get("/healthz")
def healthz():
    return jsonify(status="ok", service=SERVICE)


@app.post("/api/login")
def login():
    payload = request.get_json(silent=True) or {}
    username = str(payload.get("username", ""))[:128]
    password = str(payload.get("password", ""))[:256]

    expected_username = require_env("LAB_USERNAME")
    expected_hash = require_env("LAB_PASSWORD_HASH")
    username_ok = hmac.compare_digest(username, expected_username)
    password_ok = hmac.compare_digest(password_digest(password), expected_hash)

    if not (username_ok and password_ok):
        emit_event(
            SERVICE,
            "WARN",
            "login_failed",
            g.request_id,
            username_fingerprint=username_fingerprint(username),
            remote_addr=request.remote_addr,
        )
        return jsonify(error="invalid_credentials", request_id=g.request_id), 401

    user_ref = require_env("LAB_USER_REF")
    emit_event(SERVICE, "INFO", "login_success", g.request_id, user_ref=user_ref)
    return jsonify(user_ref=user_ref, display_name="Mahasiswa Laboratorium", request_id=g.request_id)


@app.errorhandler(413)
def payload_too_large(_error):
    emit_event(SERVICE, "WARN", "payload_rejected", g.request_id, reason="too_large")
    return jsonify(error="payload_too_large", request_id=g.request_id), 413
```

## pmb-devsecops-lab/app/common.py

Modul bersama menyediakan validasi environment, request ID, redaksi field sensitif, format event JSON, koneksi database, dan retry saat database belum siap.

```python
"""Shared utilities for the PMB DevSecOps laboratory."""

from __future__ import annotations

import json
import os
import re
import sys
import time
import uuid
from datetime import datetime, timezone
from typing import Any


REQUEST_ID_RE = re.compile(r"^[A-Za-z0-9][A-Za-z0-9._:-]{7,127}$")
SENSITIVE_MARKERS = (
    "authorization",
    "cookie",
    "password",
    "passwd",
    "secret",
    "session",
    "token",
)


def utc_now() -> str:
    return datetime.now(timezone.utc).isoformat(timespec="milliseconds").replace("+00:00", "Z")


def new_request_id() -> str:
    return f"REQ-{uuid.uuid4().hex}"


def normalize_request_id(candidate: str | None) -> str:
    if candidate and REQUEST_ID_RE.fullmatch(candidate):
        return candidate
    return new_request_id()


def require_env(name: str) -> str:
    value = os.environ.get(name, "")
    if not value:
        raise RuntimeError(f"Environment variable {name} wajib diatur")
    return value


def redact(value: Any, key: str = "") -> Any:
    lowered = key.lower()
    if any(marker in lowered for marker in SENSITIVE_MARKERS):
        return "[REDACTED]"
    if isinstance(value, dict):
        return {str(k): redact(v, str(k)) for k, v in value.items()}
    if isinstance(value, (list, tuple)):
        return [redact(item) for item in value]
    if isinstance(value, str) and len(value) > 1000:
        return value[:1000] + "...[TRUNCATED]"
    return value


def emit_event(
    service: str,
    severity: str,
    event: str,
    request_id: str | None = None,
    **fields: Any,
) -> None:
    record: dict[str, Any] = {
        "timestamp": utc_now(),
        "service": service,
        "severity": severity.upper(),
        "event": event,
        "request_id": normalize_request_id(request_id),
    }
    record.update(redact(fields))
    print(json.dumps(record, ensure_ascii=False, separators=(",", ":")), file=sys.stdout, flush=True)


def db_dsn() -> str:
    host = require_env("APP_DB_HOST")
    port = os.environ.get("APP_DB_PORT", "5432")
    database = require_env("APP_DB_NAME")
    user = require_env("APP_DB_USER")
    password = require_env("APP_DB_PASSWORD")
    return f"host={host} port={port} dbname={database} user={user} password={password} connect_timeout=3"


def wait_for_database(max_attempts: int = 30, delay_seconds: float = 2.0) -> None:
    import psycopg

    last_error: Exception | None = None
    for _ in range(max_attempts):
        try:
            with psycopg.connect(db_dsn()) as connection:
                connection.execute("SELECT 1")
            return
        except Exception as exc:  # startup retry path
            last_error = exc
            time.sleep(delay_seconds)
    raise RuntimeError(f"Database belum siap setelah {max_attempts} percobaan") from last_error
```

## pmb-devsecops-lab/app/Dockerfile

Dockerfile membangun image untuk service PMB dan menjalankan aplikasi sebagai UID/GID non-root `10001`. Service yang memakai image ini menentukan modul dan port pada konfigurasi Compose.

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

RUN groupadd --system --gid 10001 appgroup \
    && useradd --system --uid 10001 --gid appgroup --create-home appuser

WORKDIR /app

COPY requirements.txt .
RUN pip install --requirement requirements.txt

COPY . .

USER 10001:10001

EXPOSE 8080 8081

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "2", "--threads", "2", "--access-logfile", "-", "--error-logfile", "-", "registration_api:app"]
```

## pmb-devsecops-lab/app/registration_api.py

Aplikasi Flask menyediakan login, pendaftaran, status, dan endpoint API; formulir POST dilindungi CSRF dan event request dikirim ke stdout untuk dikumpulkan.

```python
"""Web interface and registration API for the PMB laboratory."""

from __future__ import annotations

import hmac
import os
import re
import secrets
import uuid
from functools import wraps

import psycopg
import requests
from flask import Flask, flash, g, jsonify, redirect, render_template, request, session, url_for
from psycopg.rows import dict_row
from werkzeug.exceptions import HTTPException

from common import db_dsn, emit_event, normalize_request_id, require_env


SERVICE = "registration-api"
EMAIL_RE = re.compile(r"^[^@\s]{1,64}@[^@\s]{1,190}$")
ALLOWED_PROGRAMS = {
    "D3 Teknik Informatika",
    "Sarjana Terapan Teknik Informatika",
    "Magister Terapan Teknik Informatika",
}

app = Flask(__name__)
app.config.update(
    SECRET_KEY=require_env("SESSION_SECRET"),
    MAX_CONTENT_LENGTH=64 * 1024,
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    SESSION_COOKIE_SECURE=False,
)


def connect():
    return psycopg.connect(db_dsn(), row_factory=dict_row)


def csrf_token() -> str:
    token = session.get("csrf_token")
    if not token:
        token = secrets.token_urlsafe(32)
        session["csrf_token"] = token
    return token


app.jinja_env.globals["csrf_token"] = csrf_token


def verify_csrf() -> bool:
    supplied = request.form.get("csrf_token", "")
    expected = session.get("csrf_token", "")
    return bool(supplied and expected and hmac.compare_digest(supplied, expected))


def login_required(view):
    @wraps(view)
    def wrapped(*args, **kwargs):
        if not session.get("user_ref"):
            flash("Silakan masuk terlebih dahulu.", "warning")
            return redirect(url_for("login"))
        return view(*args, **kwargs)

    return wrapped


@app.before_request
def assign_request_id() -> None:
    g.request_id = normalize_request_id(request.headers.get("X-Request-ID"))


@app.after_request
def harden_response(response):
    response.headers["X-Request-ID"] = g.request_id
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["Referrer-Policy"] = "no-referrer"
    response.headers["Content-Security-Policy"] = (
        "default-src 'self'; style-src 'self'; img-src 'self'; form-action 'self'; frame-ancestors 'none'"
    )
    if request.path != "/static/style.css":
        response.headers["Cache-Control"] = "no-store"
    emit_event(
        SERVICE,
        "INFO" if response.status_code < 400 else "WARN",
        "http_request",
        g.request_id,
        method=request.method,
        path=request.path,
        status=response.status_code,
    )
    return response


@app.get("/healthz")
def healthz():
    try:
        with connect() as connection:
            connection.execute("SELECT 1")
        return jsonify(status="ok", service=SERVICE)
    except Exception:
        return jsonify(status="degraded", service=SERVICE), 503


@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "GET":
        return render_template("login.html")
    if not verify_csrf():
        emit_event(SERVICE, "WARN", "csrf_rejected", g.request_id, path=request.path)
        return render_template("login.html", error="Token formulir tidak valid."), 400

    username = request.form.get("username", "")[:128]
    password = request.form.get("password", "")[:256]
    try:
        response = requests.post(
            f"{require_env('AUTH_URL')}/api/login",
            json={"username": username, "password": password},
            headers={"X-Request-ID": g.request_id},
            timeout=3,
        )
    except requests.RequestException:
        emit_event(SERVICE, "ERROR", "auth_dependency_unavailable", g.request_id)
        return render_template("login.html", error="Layanan autentikasi tidak tersedia."), 503

    if response.status_code != 200:
        return render_template("login.html", error="Nama pengguna atau kata sandi salah."), 401

    result = response.json()
    session.clear()
    session["user_ref"] = result["user_ref"]
    session["display_name"] = result["display_name"]
    session["csrf_token"] = secrets.token_urlsafe(32)
    flash("Login berhasil.", "success")
    return redirect(url_for("register"))


@app.post("/logout")
@login_required
def logout():
    if not verify_csrf():
        return "CSRF validation failed", 400
    user_ref = session.get("user_ref")
    session.clear()
    emit_event(SERVICE, "INFO", "logout", g.request_id, user_ref=user_ref)
    return redirect(url_for("login"))


@app.route("/", methods=["GET"])
def index():
    return redirect(url_for("status" if session.get("user_ref") else "login"))


@app.route("/register", methods=["GET", "POST"])
@login_required
def register():
    if request.method == "GET":
        return render_template("register.html", programs=sorted(ALLOWED_PROGRAMS))
    if not verify_csrf():
        emit_event(SERVICE, "WARN", "csrf_rejected", g.request_id, path=request.path)
        return render_template("register.html", programs=sorted(ALLOWED_PROGRAMS), error="Token formulir tidak valid."), 400

    full_name = " ".join(request.form.get("full_name", "").split())[:120]
    email = request.form.get("email", "").strip().lower()[:255]
    program = request.form.get("program", "")
    if len(full_name) < 3 or not EMAIL_RE.fullmatch(email) or program not in ALLOWED_PROGRAMS:
        emit_event(SERVICE, "WARN", "registration_validation_failed", g.request_id, user_ref=session["user_ref"])
        return render_template(
            "register.html",
            programs=sorted(ALLOWED_PROGRAMS),
            error="Nama, email, atau program studi tidak valid.",
        ), 400

    public_id = str(uuid.uuid4())
    try:
        with connect() as connection:
            connection.execute(
                """
                INSERT INTO registrations
                    (public_id, user_ref, full_name, email, program, status, request_id)
                VALUES (%s, %s, %s, %s, %s, 'SUBMITTED', %s)
                """,
                (public_id, session["user_ref"], full_name, email, program, g.request_id),
            )
    except psycopg.errors.UniqueViolation:
        emit_event(SERVICE, "WARN", "duplicate_registration", g.request_id, user_ref=session["user_ref"])
        return render_template(
            "register.html",
            programs=sorted(ALLOWED_PROGRAMS),
            error="Email tersebut sudah digunakan pada pendaftaran lain.",
        ), 409

    emit_event(
        SERVICE,
        "INFO",
        "registration_submitted",
        g.request_id,
        user_ref=session["user_ref"],
        registration_id=public_id,
        program=program,
    )
    flash("Pendaftaran diterima dan menunggu verifikasi.", "success")
    return redirect(url_for("status"))


@app.get("/status")
@login_required
def status():
    with connect() as connection:
        rows = connection.execute(
            """
            SELECT public_id::text, program, status, attempt, failure_code,
                   submitted_at, updated_at, request_id
            FROM registrations
            WHERE user_ref = %s
            ORDER BY submitted_at DESC
            LIMIT 20
            """,
            (session["user_ref"],),
        ).fetchall()
        mode = connection.execute(
            "SELECT value FROM lab_control WHERE key = 'incident_mode'"
        ).fetchone()["value"]
    return render_template("status.html", registrations=rows, incident_mode=mode)


@app.get("/api/registrations/<public_id>")
@login_required
def registration_status(public_id: str):
    try:
        parsed_id = uuid.UUID(public_id)
    except ValueError:
        return jsonify(error="invalid_registration_id", request_id=g.request_id), 400
    with connect() as connection:
        row = connection.execute(
            """
            SELECT public_id::text, program, status, attempt, failure_code,
                   submitted_at, updated_at, request_id
            FROM registrations
            WHERE public_id = %s AND user_ref = %s
            """,
            (parsed_id, session["user_ref"]),
        ).fetchone()
    if not row:
        return jsonify(error="not_found", request_id=g.request_id), 404
    return jsonify(row)


@app.errorhandler(413)
def payload_too_large(_error):
    emit_event(SERVICE, "WARN", "payload_rejected", g.request_id, reason="too_large")
    return "Payload too large", 413


@app.errorhandler(Exception)
def unexpected_error(error):
    if isinstance(error, HTTPException):
        return error
    if isinstance(error, psycopg.Error):
        category = "database_error"
    else:
        category = "unexpected_error"
    emit_event(SERVICE, "ERROR", category, getattr(g, "request_id", None), error_type=type(error).__name__)
    return render_template("error.html", request_id=getattr(g, "request_id", "unknown")), 500
```

## pmb-devsecops-lab/app/tests/test_common.py

Unit test ini memeriksa normalisasi request ID dan memastikan field sensitif, termasuk yang bersarang, disamarkan saat event dicatat.

```python
import io
import json
import sys
import unittest
from contextlib import redirect_stdout
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parents[1]))

from common import emit_event, normalize_request_id


class CommonTests(unittest.TestCase):
    def test_valid_request_id_is_preserved(self):
        value = "REQ-20261027-ABCDEFGH"
        self.assertEqual(normalize_request_id(value), value)

    def test_invalid_request_id_is_replaced(self):
        value = normalize_request_id("bad value with spaces")
        self.assertTrue(value.startswith("REQ-"))
        self.assertNotIn(" ", value)

    def test_sensitive_fields_are_redacted(self):
        output = io.StringIO()
        with redirect_stdout(output):
            emit_event(
                "test-service",
                "INFO",
                "test_event",
                "REQ-TEST-12345678",
                password="do-not-log",
                nested={"authorization": "Bearer example", "safe": "ok"},
            )
        record = json.loads(output.getvalue())
        self.assertEqual(record["password"], "[REDACTED]")
        self.assertEqual(record["nested"]["authorization"], "[REDACTED]")
        self.assertEqual(record["nested"]["safe"], "ok")
        self.assertNotIn("do-not-log", output.getvalue())


if __name__ == "__main__":
    unittest.main()
```

## pmb-devsecops-lab/app/worker.py

Worker mengambil pendaftaran berstatus `SUBMITTED` dari database dan mengubah hasilnya sesuai mode lab: normal menjadi `VERIFIED`, sedangkan mode timeout menghasilkan percobaan ulang dan `FAILED`.

```python
"""Background verification worker with controllable laboratory failures."""

from __future__ import annotations

import os
import signal
import time

import psycopg
from psycopg.rows import dict_row

from common import db_dsn, emit_event, wait_for_database


SERVICE = "verification-worker"
running = True


def stop_worker(_signum, _frame) -> None:
    global running
    running = False


def claim_registration():
    with psycopg.connect(db_dsn(), row_factory=dict_row) as connection:
        with connection.transaction():
            row = connection.execute(
                """
                SELECT id, public_id::text, user_ref, program, request_id
                FROM registrations
                WHERE status = 'SUBMITTED'
                ORDER BY submitted_at
                FOR UPDATE SKIP LOCKED
                LIMIT 1
                """
            ).fetchone()
            if not row:
                return None
            connection.execute(
                """
                UPDATE registrations
                SET status = 'PROCESSING', attempt = 0,
                    failure_code = NULL, updated_at = CURRENT_TIMESTAMP
                WHERE id = %s
                """,
                (row["id"],),
            )
            return row


def incident_mode() -> str:
    with psycopg.connect(db_dsn(), row_factory=dict_row) as connection:
        row = connection.execute(
            "SELECT value FROM lab_control WHERE key = 'incident_mode'"
        ).fetchone()
        return row["value"] if row else "none"


def update_result(registration_id: int, status: str, attempt: int, failure_code: str | None) -> None:
    with psycopg.connect(db_dsn()) as connection:
        connection.execute(
            """
            UPDATE registrations
            SET status = %s, attempt = %s, failure_code = %s,
                updated_at = CURRENT_TIMESTAMP
            WHERE id = %s
            """,
            (status, attempt, failure_code, registration_id),
        )


def process_registration(row) -> None:
    request_id = row["request_id"]
    registration_id = row["public_id"]
    mode = incident_mode()
    emit_event(
        SERVICE,
        "INFO",
        "verification_started",
        request_id,
        registration_id=registration_id,
        user_ref=row["user_ref"],
        mode=mode,
    )

    if mode == "timeout":
        for attempt in range(1, 4):
            update_result(row["id"], "PROCESSING", attempt, None)
            emit_event(
                SERVICE,
                "WARN",
                "verification_retry",
                request_id,
                registration_id=registration_id,
                attempt=attempt,
                dependency="document-verifier",
            )
            time.sleep(1)
        update_result(row["id"], "FAILED", 3, "VERIFY-TIMEOUT")
        emit_event(
            SERVICE,
            "ERROR",
            "dependency_timeout",
            request_id,
            registration_id=registration_id,
            attempt=3,
            dependency="document-verifier",
            error_code="VERIFY-TIMEOUT",
        )
        return

    time.sleep(1)
    update_result(row["id"], "VERIFIED", 1, None)
    emit_event(
        SERVICE,
        "INFO",
        "verification_completed",
        request_id,
        registration_id=registration_id,
        attempt=1,
    )


def main() -> None:
    signal.signal(signal.SIGTERM, stop_worker)
    signal.signal(signal.SIGINT, stop_worker)
    poll_seconds = max(1.0, float(os.environ.get("WORKER_POLL_SECONDS", "2")))
    wait_for_database()
    emit_event(SERVICE, "INFO", "worker_started", poll_seconds=poll_seconds)

    while running:
        try:
            row = claim_registration()
            if row:
                process_registration(row)
            else:
                time.sleep(poll_seconds)
        except Exception as error:
            emit_event(SERVICE, "ERROR", "worker_cycle_failed", error_type=type(error).__name__)
            time.sleep(poll_seconds)
    emit_event(SERVICE, "INFO", "worker_stopped")


if __name__ == "__main__":
    main()
```

## pmb-devsecops-lab/compose.yaml

Compose memisahkan database aplikasi dan database log, lalu menghubungkan keduanya ke service Fluent Bit, autentikasi, API pendaftaran, dan worker. Credential harus disediakan melalui `.env` lokal.

```yaml
name: pmb-lab

x-fluentd-logging: &fluentd-logging
  driver: fluentd
  options:
    fluentd-address: "127.0.0.1:24224"
    fluentd-async: "true"
    fluentd-buffer-limit: "4096"
    tag: "pmb.{{.Name}}"

x-app-environment: &app-environment
  APP_DB_HOST: app-db
  APP_DB_PORT: "5432"
  APP_DB_NAME: ${APP_DB_NAME}
  APP_DB_USER: ${APP_DB_USER}
  APP_DB_PASSWORD: ${APP_DB_PASSWORD}

services:
  app-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${APP_DB_NAME}
      POSTGRES_USER: ${APP_DB_ADMIN_USER}
      POSTGRES_PASSWORD: ${APP_DB_ADMIN_PASSWORD}
      APP_DB_USER: ${APP_DB_USER}
      APP_DB_PASSWORD: ${APP_DB_PASSWORD}
    volumes:
      - app-db-data:/var/lib/postgresql/data
      - ./init-app:/docker-entrypoint-initdb.d:ro
    networks:
      - app-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 10s
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  log-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${LOG_DB_NAME}
      POSTGRES_USER: ${LOG_DB_ADMIN_USER}
      POSTGRES_PASSWORD: ${LOG_DB_ADMIN_PASSWORD}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - log-db-data:/var/lib/postgresql/data
      - ./init-log:/docker-entrypoint-initdb.d:ro
    networks:
      - logging-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 20
      start_period: 10s
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  fluent-bit:
    image: fluent/fluent-bit:4.2.8
    environment:
      LOG_DB_NAME: ${LOG_DB_NAME}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - ./fluent-bit/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro
      - fluent-bit-buffer:/var/log/flb-storage
    ports:
      - "127.0.0.1:24224:24224"
      - "127.0.0.1:2020:2020"
    networks:
      - logging-net
    depends_on:
      log-db:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  auth-service:
    build:
      context: ./app
    command:
      - gunicorn
      - --bind
      - 0.0.0.0:8081
      - --workers
      - "2"
      - --threads
      - "2"
      - --access-logfile
      - "-"
      - --error-logfile
      - "-"
      - auth_service:app
    environment:
      LAB_USERNAME: ${LAB_USERNAME}
      LAB_USER_REF: ${LAB_USER_REF}
      LAB_PASSWORD_SALT: ${LAB_PASSWORD_SALT}
      LAB_PASSWORD_HASH: ${LAB_PASSWORD_HASH}
    networks:
      - app-net
    depends_on:
      fluent-bit:
        condition: service_started
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8081/healthz', timeout=2)"]
      interval: 5s
      timeout: 3s
      retries: 20
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp:size=16M,mode=1777
    logging: *fluentd-logging
    restart: unless-stopped

  registration-api:
    build:
      context: ./app
    environment:
      <<: *app-environment
      AUTH_URL: ${AUTH_URL}
      SESSION_SECRET: ${SESSION_SECRET}
    ports:
      - "127.0.0.1:8080:8080"
    networks:
      - app-net
    depends_on:
      app-db:
        condition: service_healthy
      auth-service:
        condition: service_healthy
      fluent-bit:
        condition: service_started
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=2)"]
      interval: 5s
      timeout: 3s
      retries: 20
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp:size=16M,mode=1777
    logging: *fluentd-logging
    restart: unless-stopped

  verification-worker:
    build:
      context: ./app
    command: ["python", "worker.py"]
    environment:
      <<: *app-environment
      WORKER_POLL_SECONDS: ${WORKER_POLL_SECONDS}
    networks:
      - app-net
    depends_on:
      app-db:
        condition: service_healthy
      fluent-bit:
        condition: service_started
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp:size=16M,mode=1777
    logging: *fluentd-logging
    restart: unless-stopped

volumes:
  app-db-data:
  log-db-data:
  fluent-bit-buffer:

networks:
  app-net:
    internal: false
  logging-net:
    internal: false
```

## pmb-devsecops-lab/fluent-bit/fluent-bit.conf

Konfigurasi Fluent Bit untuk lab PMB meneruskan log service bertag `pmb.*` ke database log dan stdout, dengan buffer filesystem untuk membantu penanganan gangguan sementara.

```nginx
[SERVICE]
    Flush                     1
    Daemon                    Off
    Log_Level                 info
    storage.path              /var/log/flb-storage
    storage.sync              normal
    storage.checksum          on
    storage.backlog.mem_limit 10M
    HTTP_Server               On
    HTTP_Listen               0.0.0.0
    HTTP_Port                 2020

[INPUT]
    Name          forward
    Listen        0.0.0.0
    Port          24224
    Mem_Buf_Limit 10M
    storage.type  filesystem

[OUTPUT]
    Name                     pgsql
    Match                    pmb.*
    Host                     log-db
    Port                     5432
    User                     ${FLUENTBIT_DB_USER}
    Password                 ${FLUENTBIT_DB_PASSWORD}
    Database                 ${LOG_DB_NAME}
    Table                    fluentbit
    storage.total_limit_size 256M

[OUTPUT]
    Name   stdout
    Match  pmb.*
    Format json_lines
```

## pmb-devsecops-lab/init-app/01-init-app.sh

Init script membuat role aplikasi, tabel pendaftaran dan kontrol insiden, indeks, serta privilege untuk akun aplikasi. Jalankan pada inisialisasi awal volume database aplikasi.

```bash
#!/usr/bin/env sh
set -eu

: "${POSTGRES_USER:?POSTGRES_USER belum diatur}"
: "${POSTGRES_DB:?POSTGRES_DB belum diatur}"
: "${APP_DB_USER:?APP_DB_USER belum diatur}"
: "${APP_DB_PASSWORD:?APP_DB_PASSWORD belum diatur}"

psql \
  --set=ON_ERROR_STOP=1 \
  --username "$POSTGRES_USER" \
  --dbname "$POSTGRES_DB" \
  --set=app_user="$APP_DB_USER" \
  --set=app_password="$APP_DB_PASSWORD" <<'SQL'
SELECT format('CREATE ROLE %I LOGIN PASSWORD %L', :'app_user', :'app_password')
WHERE NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = :'app_user')
\gexec

CREATE TABLE IF NOT EXISTS registrations (
    id BIGSERIAL PRIMARY KEY,
    public_id UUID NOT NULL UNIQUE,
    user_ref VARCHAR(64) NOT NULL,
    full_name VARCHAR(120) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    program VARCHAR(120) NOT NULL,
    status VARCHAR(20) NOT NULL
        CHECK (status IN ('SUBMITTED', 'PROCESSING', 'VERIFIED', 'FAILED')),
    attempt INTEGER NOT NULL DEFAULT 0 CHECK (attempt BETWEEN 0 AND 10),
    failure_code VARCHAR(64),
    request_id VARCHAR(128) NOT NULL,
    submitted_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_registrations_user_time
    ON registrations(user_ref, submitted_at DESC);

CREATE INDEX IF NOT EXISTS idx_registrations_status_time
    ON registrations(status, submitted_at);

CREATE INDEX IF NOT EXISTS idx_registrations_request
    ON registrations(request_id);

CREATE TABLE IF NOT EXISTS lab_control (
    key VARCHAR(64) PRIMARY KEY,
    value VARCHAR(64) NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO lab_control(key, value)
VALUES ('incident_mode', 'none')
ON CONFLICT (key) DO NOTHING;

SELECT format('GRANT CONNECT ON DATABASE %I TO %I', current_database(), :'app_user')
\gexec
SELECT format('GRANT USAGE ON SCHEMA public TO %I', :'app_user')
\gexec
SELECT format('GRANT SELECT, INSERT, UPDATE ON TABLE registrations TO %I', :'app_user')
\gexec
SELECT format('GRANT SELECT ON TABLE lab_control TO %I', :'app_user')
\gexec
SELECT format('GRANT USAGE, SELECT ON SEQUENCE registrations_id_seq TO %I', :'app_user')
\gexec
SQL
```

## pmb-devsecops-lab/init-log/01-init-log.sh

Init script membuat role Fluent Bit, schema dan tabel log, indeks, view ringkasan, serta privilege penulis/pembaca pada database log.

```bash
#!/usr/bin/env sh
set -eu

: "${POSTGRES_USER:?POSTGRES_USER belum diatur}"
: "${POSTGRES_DB:?POSTGRES_DB belum diatur}"
: "${FLUENTBIT_DB_USER:?FLUENTBIT_DB_USER belum diatur}"
: "${FLUENTBIT_DB_PASSWORD:?FLUENTBIT_DB_PASSWORD belum diatur}"

psql \
  --set=ON_ERROR_STOP=1 \
  --username "$POSTGRES_USER" \
  --dbname "$POSTGRES_DB" \
  --set=fb_user="$FLUENTBIT_DB_USER" \
  --set=fb_password="$FLUENTBIT_DB_PASSWORD" <<'SQL'
SELECT format('CREATE ROLE %I LOGIN PASSWORD %L', :'fb_user', :'fb_password')
WHERE NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = :'fb_user')
\gexec

CREATE SCHEMA IF NOT EXISTS logs;

CREATE TABLE IF NOT EXISTS logs.fluentbit (
    tag TEXT NOT NULL,
    time TIMESTAMP WITHOUT TIME ZONE NOT NULL,
    data JSONB NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_fluentbit_time
    ON logs.fluentbit(time DESC);
CREATE INDEX IF NOT EXISTS idx_fluentbit_tag
    ON logs.fluentbit(tag);
CREATE INDEX IF NOT EXISTS idx_fluentbit_data_gin
    ON logs.fluentbit USING GIN(data);

CREATE OR REPLACE VIEW logs.recent_logs AS
SELECT
    time,
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    left(data ->> 'log', 500) AS log_preview
FROM logs.fluentbit
ORDER BY time DESC
LIMIT 200;

SELECT format(
    'ALTER ROLE %I IN DATABASE %I SET search_path TO logs, public',
    :'fb_user', current_database()
)
\gexec
SELECT format('GRANT USAGE, CREATE ON SCHEMA logs TO %I', :'fb_user')
\gexec
SELECT format('GRANT SELECT, INSERT ON TABLE logs.fluentbit TO %I', :'fb_user')
\gexec
SELECT format('GRANT SELECT ON TABLE logs.recent_logs TO %I', :'fb_user')
\gexec
SQL
```

## pmb-devsecops-lab/Makefile

Target Makefile menjadi pintasan untuk setup, validasi, menjalankan dan menghentikan stack, menjalankan skenario normal/insiden, serta mengumpulkan evidence. Perhatikan bahwa target `clean` menghapus volume.

```makefile
.PHONY: setup validate build up down clean logs normal incident recover verify test evidence

setup:
	./scripts/setup.sh

validate:
	./scripts/validate.sh

build:
	docker compose build --pull

up:
	docker compose up -d --build

down:
	docker compose down --remove-orphans

clean:
	docker compose down --volumes --remove-orphans

logs:
	docker compose logs --tail 100 --follow

normal:
	./scripts/demo-normal.sh

incident:
	./scripts/demo-incident.sh

recover:
	./scripts/set-incident.sh none

verify:
	./scripts/verify.sh

test:
	docker compose run --rm --no-deps registration-api python -m unittest discover -s tests -v

evidence:
	./scripts/collect-evidence.sh
```

## pmb-devsecops-lab/queries/incident-analysis.sql

Query ini merangkum log per service, menyusun kronologi event berdasarkan `request_id`, meninjau event per severity, serta mencari pola yang mungkin sensitif. Ganti placeholder request ID sebelum analisis transaksi tertentu; perintah DELETE retensi tetap dikomentari.

```sql
\pset pager off
\timing on

-- 1. Memastikan log dari ketiga service tersedia.
SELECT tag, count(*) AS total_event
FROM logs.fluentbit
GROUP BY tag
ORDER BY total_event DESC, tag;

-- 2. Kronologi event aplikasi. Cast aman dibatasi pada record JSON buatan aplikasi.
WITH events AS (
    SELECT time, tag, (data ->> 'log')::jsonb AS event
    FROM logs.fluentbit
    WHERE tag LIKE 'pmb.%'
      AND left(ltrim(data ->> 'log'), 1) = '{'
)
SELECT
    time,
    event ->> 'service' AS service,
    event ->> 'severity' AS severity,
    event ->> 'event' AS event_name,
    event ->> 'request_id' AS request_id,
    event ->> 'registration_id' AS registration_id,
    event ->> 'error_code' AS error_code
FROM events
ORDER BY time DESC
LIMIT 50;

-- 3. Semua event WARN dan ERROR per service.
WITH events AS (
    SELECT time, (data ->> 'log')::jsonb AS event
    FROM logs.fluentbit
    WHERE tag LIKE 'pmb.%'
      AND left(ltrim(data ->> 'log'), 1) = '{'
)
SELECT
    event ->> 'service' AS service,
    event ->> 'severity' AS severity,
    count(*) AS total
FROM events
WHERE event ->> 'severity' IN ('WARN', 'ERROR')
GROUP BY service, severity
ORDER BY total DESC, service;

-- 4. Ganti nilai request ID untuk merekonstruksi satu transaksi.
\set investigated_request_id 'REQ-GANTI-DENGAN-NILAI-AKTUAL'
WITH events AS (
    SELECT time, tag, (data ->> 'log')::jsonb AS event
    FROM logs.fluentbit
    WHERE tag LIKE 'pmb.%'
      AND left(ltrim(data ->> 'log'), 1) = '{'
)
SELECT
    time,
    event ->> 'service' AS service,
    event ->> 'event' AS event_name,
    event ->> 'severity' AS severity,
    event ->> 'attempt' AS attempt,
    event ->> 'error_code' AS error_code
FROM events
WHERE event ->> 'request_id' = :'investigated_request_id'
ORDER BY time;

-- 5. Laju ingest per menit.
SELECT date_trunc('minute', time) AS minute_bucket, count(*) AS total
FROM logs.fluentbit
GROUP BY minute_bucket
ORDER BY minute_bucket DESC
LIMIT 15;

-- 6. Pemeriksaan indikasi secret pada payload log.
SELECT time, tag, left(data ->> 'log', 300) AS suspicious_message
FROM logs.fluentbit
WHERE data ->> 'log' ~* '(password|passwd|authorization|bearer|cookie|session[_-]?secret|api[_-]?key)'
ORDER BY time DESC;

-- 7. Preview data sebelum retensi. Jangan hapus tanpa review.
SELECT count(*) AS candidate_for_deletion
FROM logs.fluentbit
WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';

-- DELETE FROM logs.fluentbit
-- WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';
```

## pmb-devsecops-lab/scripts/collect-evidence.sh

Script ini menyimpan status service, metrics Fluent Bit, status pendaftaran, hasil query insiden, dan checksum konfigurasi ke `reports/`. Review laporan sebelum dibagikan dan jangan sertakan `.env`.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."
source scripts/lib.sh
load_env
mkdir -p reports

docker compose ps >reports/compose-ps.txt
curl -fsS http://127.0.0.1:2020/api/v1/metrics >reports/fluent-bit-metrics.json

docker compose exec -T app-db psql \
    --username "$APP_DB_ADMIN_USER" --dbname "$APP_DB_NAME" \
    --command='SELECT public_id, status, attempt, failure_code, request_id, updated_at FROM registrations ORDER BY submitted_at;' \
    >reports/registration-status.txt

docker compose exec -T log-db psql \
    --username "$LOG_DB_ADMIN_USER" --dbname "$LOG_DB_NAME" \
    --file=/dev/stdin <queries/incident-analysis.sql \
    >reports/incident-analysis.txt

sha256sum compose.yaml app/*.py app/requirements.txt fluent-bit/fluent-bit.conf \
    init-app/01-init-app.sh init-log/01-init-log.sh queries/incident-analysis.sql \
    >reports/config-sha256.txt

echo "[PASS] Evidence dibuat di direktori reports/. File .env tidak disertakan."
```

## pmb-devsecops-lab/scripts/demo-incident.sh

Script menjalankan skenario terkontrol `timeout`, mengirim satu pendaftaran sintetis, lalu menampilkan statusnya. Hasil yang diharapkan adalah `FAILED` dengan kode `VERIFY-TIMEOUT`.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."
source scripts/lib.sh
load_env

wait_http "Portal PMB" "http://127.0.0.1:8080/healthz"
./scripts/set-incident.sh timeout >/dev/null
request_id="$(submit_application INCIDENT)"
echo "[INFO] Request ID: $request_id"
sleep 8

docker compose exec -T app-db psql \
    --username "$APP_DB_ADMIN_USER" --dbname "$APP_DB_NAME" \
    --set=request_id="$request_id" <<'SQL'
SELECT public_id, status, attempt, failure_code, request_id
FROM registrations
WHERE request_id = :'request_id';
SQL

echo "[INFO] Gunakan request ID di atas pada queries/incident-analysis.sql."
echo "[PASS] Demo insiden selesai. Status yang diharapkan: FAILED / VERIFY-TIMEOUT."
```

## pmb-devsecops-lab/scripts/demo-normal.sh

Script mengatur mode normal, mengirim pendaftaran sintetis, dan menampilkan status hasil pemrosesan. Hasil yang diharapkan adalah `VERIFIED`.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."
source scripts/lib.sh
load_env

wait_http "Portal PMB" "http://127.0.0.1:8080/healthz"
./scripts/set-incident.sh none >/dev/null
request_id="$(submit_application NORMAL)"
echo "[INFO] Request ID: $request_id"
sleep 5

docker compose exec -T app-db psql \
    --username "$APP_DB_ADMIN_USER" --dbname "$APP_DB_NAME" \
    --set=request_id="$request_id" <<'SQL'
SELECT public_id, status, attempt, failure_code, request_id
FROM registrations
WHERE request_id = :'request_id';
SQL

echo "[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED."
```

## pmb-devsecops-lab/scripts/lib.sh

Fungsi bersama ini memuat `.env`, menunggu endpoint HTTP, mengambil token CSRF, dan mengirim pendaftaran sintetis sambil membersihkan file sementara.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

PROJECT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"

load_env() {
    if [[ ! -f "$PROJECT_DIR/.env" ]]; then
        echo "[FAIL] .env belum tersedia. Jalankan ./scripts/setup.sh" >&2
        exit 1
    fi
    set -a
    # shellcheck disable=SC1091
    source "$PROJECT_DIR/.env"
    set +a
}

wait_http() {
    local name="$1"
    local url="$2"
    local attempts="${3:-60}"
    local i
    for ((i = 1; i <= attempts; i++)); do
        if curl -fsS --max-time 3 "$url" >/dev/null; then
            echo "[PASS] $name siap"
            return 0
        fi
        sleep 2
    done
    echo "[FAIL] $name tidak siap: $url" >&2
    return 1
}

extract_csrf() {
    sed -n 's/.*name="csrf_token" value="\([^"]*\)".*/\1/p' | head -n 1
}

submit_application() {
    local scenario="$1"
    local cookie_file header_file login_page register_page csrf email request_id
    cookie_file="$(mktemp)"
    header_file="$(mktemp)"
    login_page="$(mktemp)"
    register_page="$(mktemp)"
    trap "rm -f '$cookie_file' '$header_file' '$login_page' '$register_page'" EXIT

    curl -fsS -c "$cookie_file" http://127.0.0.1:8080/login >"$login_page"
    csrf="$(extract_csrf <"$login_page")"
    [[ -n "$csrf" ]] || { echo "[FAIL] CSRF login tidak ditemukan" >&2; return 1; }

    curl -fsS -o /dev/null -b "$cookie_file" -c "$cookie_file" \
        -X POST http://127.0.0.1:8080/login \
        --data-urlencode "csrf_token=$csrf" \
        --data-urlencode "username=${LAB_USERNAME:-student}" \
        --data-urlencode "password=${LAB_LOGIN_PASSWORD:-StudentLab!2026}"

    curl -fsS -b "$cookie_file" -c "$cookie_file" \
        http://127.0.0.1:8080/register >"$register_page"
    csrf="$(extract_csrf <"$register_page")"
    [[ -n "$csrf" ]] || { echo "[FAIL] CSRF pendaftaran tidak ditemukan" >&2; return 1; }

    email="${scenario}.$(date +%s).$(printf '%04d' "$((RANDOM % 10000))")@example.test"
    curl -fsS -D "$header_file" -o /dev/null -b "$cookie_file" -c "$cookie_file" \
        -X POST http://127.0.0.1:8080/register \
        --data-urlencode "csrf_token=$csrf" \
        --data-urlencode "full_name=Mahasiswa ${scenario}" \
        --data-urlencode "email=$email" \
        --data-urlencode "program=Sarjana Terapan Teknik Informatika"

    request_id="$(awk 'BEGIN{IGNORECASE=1} /^X-Request-ID:/ {gsub("\r", "", $2); print $2}' "$header_file" | tail -n 1)"
    [[ -n "$request_id" ]] || { echo "[FAIL] X-Request-ID tidak ditemukan" >&2; return 1; }
    rm -f "$cookie_file" "$header_file" "$login_page" "$register_page"
    trap - EXIT
    echo "$request_id"
}
```

## pmb-devsecops-lab/scripts/set-incident.sh

Script hanya menerima mode `none` atau `timeout`, lalu memperbarui `lab_control.incident_mode` pada database aplikasi. Perubahan ini memengaruhi hasil pemrosesan pendaftaran berikutnya.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."
source scripts/lib.sh
load_env

mode="${1:-}"
case "$mode" in
    none|timeout) ;;
    *) echo "Penggunaan: $0 {none|timeout}" >&2; exit 2 ;;
esac

docker compose exec -T app-db \
    psql --set=ON_ERROR_STOP=1 \
    --username "$APP_DB_ADMIN_USER" \
    --dbname "$APP_DB_NAME" \
    --set=mode="$mode" <<'SQL'
UPDATE lab_control
SET value = :'mode', updated_at = CURRENT_TIMESTAMP
WHERE key = 'incident_mode';
TABLE lab_control;
SQL

echo "[PASS] Mode insiden: $mode"
```

## pmb-devsecops-lab/scripts/setup.sh

Script menyalin `.env.example` hanya jika `.env` belum ada, mengganti placeholder credential dengan nilai acak, dan memberi izin eksekusi pada script lab.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ -f .env ]]; then
    echo "[INFO] .env sudah ada; konfigurasi dipertahankan."
else
    cp .env.example .env
    chmod 600 .env

    random_hex() {
        if command -v openssl >/dev/null 2>&1; then
            openssl rand -hex 24
        else
            python3 -c 'import secrets; print(secrets.token_hex(24))'
        fi
    }

    sed -i "s/change-me-app-admin/$(random_hex)/" .env
    sed -i "s/change-me-app-writer/$(random_hex)/" .env
    sed -i "s/change-me-log-admin/$(random_hex)/" .env
    sed -i "s/change-me-log-writer/$(random_hex)/" .env
    sed -i "s/change-me-session-secret/$(random_hex)/" .env
    echo "[PASS] .env dibuat dengan credential acak."
fi

chmod +x init-app/01-init-app.sh init-log/01-init-log.sh
chmod +x scripts/*.sh

echo "[INFO] Login laboratorium: student / StudentLab!2026"
echo "[INFO] Berikutnya: make validate && make up"
```

## pmb-devsecops-lab/scripts/validate.sh

Validasi ini memeriksa sintaks shell dan Python, struktur service Compose, unit test, serta konfigurasi Compose bila Docker tersedia. Script tidak memulai stack.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

for script in scripts/*.sh; do
    bash -n "$script"
done
sh -n init-app/01-init-app.sh
sh -n init-log/01-init-log.sh

python3 -m compileall -q app tests 2>/dev/null || python3 -m compileall -q app

python3 - <<'PY'
from pathlib import Path
import yaml

with Path("compose.yaml").open(encoding="utf-8") as stream:
    document = yaml.safe_load(stream)
assert isinstance(document, dict)
assert set(document["services"]) == {
    "app-db", "log-db", "fluent-bit", "auth-service",
    "registration-api", "verification-worker"
}
print("[PASS] YAML Compose dapat diparse dan enam service ditemukan")
PY

python3 -m unittest discover -s app/tests -v

if command -v docker >/dev/null 2>&1; then
    [[ -f .env ]] || { echo "[FAIL] Jalankan ./scripts/setup.sh terlebih dahulu" >&2; exit 1; }
    docker compose config --quiet
    echo "[PASS] docker compose config"
else
    echo "[SKIP] Docker CLI tidak tersedia; validasi runtime dijalankan di laptop laboratorium."
fi

echo "[PASS] Validasi statis selesai."
```

## pmb-devsecops-lab/scripts/verify.sh

Script memeriksa health Fluent Bit dan portal, menghitung transaksi serta record log, lalu mencari pola secret pada payload log. Jalankan setelah skenario transaksi dan log dibuat.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."
source scripts/lib.sh
load_env

docker compose ps
wait_http "Fluent Bit" "http://127.0.0.1:2020/api/v1/health"
wait_http "Portal PMB" "http://127.0.0.1:8080/healthz"

app_rows="$(docker compose exec -T app-db psql \
    --username "$APP_DB_ADMIN_USER" --dbname "$APP_DB_NAME" \
    --tuples-only --no-align --command='SELECT count(*) FROM registrations;')"
log_rows="$(docker compose exec -T log-db psql \
    --username "$LOG_DB_ADMIN_USER" --dbname "$LOG_DB_NAME" \
    --tuples-only --no-align --command='SELECT count(*) FROM logs.fluentbit;')"

echo "[INFO] Pendaftaran: $app_rows"
echo "[INFO] Record log: $log_rows"

if (( app_rows < 1 )); then
    echo "[FAIL] Belum ada transaksi. Jalankan make normal dan make incident." >&2
    exit 1
fi
if (( log_rows < 1 )); then
    echo "[FAIL] Belum ada log terpusat." >&2
    exit 1
fi

suspicious="$(docker compose exec -T log-db psql \
    --username "$LOG_DB_ADMIN_USER" --dbname "$LOG_DB_NAME" \
    --tuples-only --no-align \
    --command="SELECT count(*) FROM logs.fluentbit WHERE data ->> 'log' ~* '(password|authorization|bearer|cookie|session[_-]?secret|api[_-]?key)';")"
if (( suspicious > 0 )); then
    echo "[FAIL] Ditemukan $suspicious log yang memerlukan review secret." >&2
    exit 1
fi

echo "[PASS] Service sehat, transaksi tersedia, log tersimpan, dan pemeriksaan secret bersih."
```

## queries/analysis.sql

Query untuk stack generator pertama ini merangkum jumlah, tag, metadata, severity, dan laju ingest log. Bagian retensi hanya contoh yang dikomentari; tinjau data sebelum mengaktifkan penghapusan.

```sql
\pset pager off
\timing on

-- 1. Jumlah event dan rentang waktu.
SELECT
    count(*) AS total_event,
    min(time) AS event_pertama,
    max(time) AS event_terakhir
FROM logs.fluentbit;

-- 2. Distribusi berdasarkan tag Docker.
SELECT
    tag,
    count(*) AS total
FROM logs.fluentbit
GROUP BY tag
ORDER BY total DESC, tag;

-- 3. Metadata terstruktur dari Docker logging driver.
SELECT
    time,
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    left(data ->> 'log', 160) AS log_preview
FROM logs.fluentbit
ORDER BY time DESC
LIMIT 15;

-- 4. Pencarian severity pada JSON yang masih berada di field log.
SELECT
    time,
    tag,
    data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE data ->> 'log' ILIKE '%"severity":"ERROR"%'
ORDER BY time DESC;

-- 5. Ringkasan per menit untuk mengamati laju ingest.
SELECT
    date_trunc('minute', time) AS minute_bucket,
    count(*) AS total
FROM logs.fluentbit
GROUP BY minute_bucket
ORDER BY minute_bucket DESC
LIMIT 10;

-- Contoh retensi; tinjau dahulu sebelum menghapus data.
-- DELETE FROM logs.fluentbit
-- WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';
```

## scripts/generate-logs.sh

Script menyalakan PostgreSQL dan Fluent Bit, menunggu health endpoint, lalu membuat ulang tiga generator log. Menjalankannya kembali menghasilkan batch log baru.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

docker compose up -d postgres-db fluent-bit

for attempt in {1..30}; do
    if curl -fsS http://127.0.0.1:2020/api/v1/health >/dev/null; then
        break
    fi

    if [[ "$attempt" -eq 30 ]]; then
        echo "[FAIL] Endpoint kesehatan Fluent Bit belum siap." >&2
        exit 1
    fi
    sleep 2
done

docker compose up -d --force-recreate \
    generator-auth \
    generator-api \
    generator-worker

echo "[PASS] Tiga generator telah dijalankan. Tunggu sekitar 25 detik."
echo "[INFO] Pantau dengan: docker compose ps"
```

## scripts/test-buffering.sh

Uji ini mencatat jumlah record, menghentikan PostgreSQL selama generator mengirim log, lalu menyalakan database kembali dan menunggu jumlah record bertambah. Jalankan hanya pada lab karena script sengaja menghentikan service database.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

count_rows() {
    docker compose exec -T postgres-db \
        psql \
        --username "$POSTGRES_USER" \
        --dbname "$POSTGRES_DB" \
        --tuples-only \
        --no-align \
        --command 'SELECT count(*) FROM logs.fluentbit;'
}

before="$(count_rows)"
echo "[INFO] Jumlah awal: $before"

docker compose stop postgres-db

docker compose up -d --no-deps --force-recreate \
    generator-auth \
    generator-api \
    generator-worker

echo "[INFO] PostgreSQL berhenti; generator berjalan selama 25 detik."
sleep 25

docker compose start postgres-db

for attempt in {1..30}; do
    if docker compose exec -T postgres-db \
        pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB" >/dev/null 2>&1; then
        break
    fi

    if [[ "$attempt" -eq 30 ]]; then
        echo "[FAIL] PostgreSQL tidak kembali sehat." >&2
        exit 1
    fi
    sleep 2
done

for attempt in {1..60}; do
    after="$(count_rows)"
    if (( after > before )); then
        echo "[PASS] Jumlah sesudah pemulihan: $after"
        echo "[INFO] Kenaikan record: $((after - before))"
        exit 0
    fi
    sleep 2
done

echo "[FAIL] Tidak ada record baru setelah PostgreSQL pulih." >&2
echo "[INFO] Periksa: docker compose logs --tail 200 fluent-bit" >&2
exit 1
```
