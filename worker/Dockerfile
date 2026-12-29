FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt
FROM python:3.12-slim AS runtime
WORKDIR /app
COPY --from=builder /install /usr/local
RUN useradd --create-home --shell /usr/sbin/nologin appuser
COPY --chown=appuser:appuser worker.py .
USER appuser
CMD ["python", "-u", "worker.py"]