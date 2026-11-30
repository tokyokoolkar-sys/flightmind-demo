# Backend image for Railway (and local tests). Build from the REPO ROOT, because the API reads
# contracts/openapi.yaml from the repo root at runtime, and the upload worker runs the pipeline:
#   docker build -f services/intel/Dockerfile -t flightmind-api .
# Runtime environment (set in Railway, never in this file):
#   FLIGHTMIND_DSN              Postgres connection string (required for the real API)
#   FLIGHTMIND_CORS_ORIGINS     comma-separated web origins, e.g. https://your-app.vercel.app
#   FLIGHTMIND_UPLOAD_WORKER    "off" to disable the background upload worker
#   PORT                        set by Railway; defaults to 8000
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLIGHTMIND_API_APP=real_api.app:app \
    FLIGHTMIND_ASTERIX_BIN=/opt/asterix/asterix \
    FLIGHTMIND_ASTERIX_CONFIG=/opt/asterix/config/asterix.ini

# The Croatia Control decoder is built from source (services/pipeline/scripts/build_asterix.sh).
RUN apt-get update \
    && apt-get install -y --no-install-recommends bash git make g++ libexpat1-dev ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY services/pipeline/scripts /app/services/pipeline/scripts
RUN bash /app/services/pipeline/scripts/build_asterix.sh /opt/asterix

COPY contracts /app/contracts
COPY services/intel /app/services/intel
COPY services/pipeline /app/services/pipeline

# The pipeline is a normal package; the API process imports flightmind_pipeline for the upload job.
RUN pip install --no-cache-dir -r /app/services/intel/requirements.txt \
    && pip install --no-cache-dir /app/services/pipeline

WORKDIR /app/services/intel
CMD ["sh", "-c", "uvicorn serve:app --host 0.0.0.0 --port ${PORT:-8000}"]
