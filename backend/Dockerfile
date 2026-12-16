# Using python:3.12 base to avoid Alpine apk DNS/download issues in this environment.
FROM python:3.12 AS python-base
USER 0
RUN mkdir -p /home/Intellectus/.cache/fastembed \
    && chown -R 10001:10001 /home/Intellectus
ENV PATH="/opt/venv/bin:$PATH" HOME=/home/Intellectus \
    PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 \
    EMBEDDING_CACHE_DIR=/home/Intellectus/.cache/fastembed

FROM python-base AS builder
WORKDIR /build
RUN python -m venv /opt/venv
COPY pyproject.toml requirements.txt requirements-dev.txt ./
RUN python -c "import subprocess,tomllib; subprocess.check_call(['pip', 'install', '--no-cache-dir', *tomllib.load(open('pyproject.toml', 'rb'))['project']['dependencies']])"
COPY . .
RUN pip install --no-cache-dir --no-deps -r requirements.txt

FROM builder AS test
RUN pip install --no-cache-dir -r requirements-dev.txt
USER 10001:10001
CMD ["pytest", "-v", "-p", "no:cacheprovider"]

FROM python-base AS runtime
# Celery/kombu resolve ZoneInfo("UTC") at import time, which needs the tz database.
RUN apt-get update && apt-get install -y --no-install-recommends tzdata libgomp1 \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
# Package installation belongs in the builder, not the serving image.
RUN python -m pip uninstall --yes pip
COPY --chown=10001:10001 app ./app
COPY --chown=10001:10001 alembic ./alembic
COPY --chown=10001:10001 scripts ./scripts
COPY --chown=10001:10001 alembic.ini pyproject.toml ./
USER 10001:10001
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
