# 3.8 is the lowest version with binary wheels for cvxopt on both x86_64 and
# aarch64. On 3.7 pip falls back to the sdist and compiles it from source,
# which is what previously required the numerical -dev libraries below and the
# linux/amd64 platform pin. Django 3.0 supports up to 3.8.
FROM python:3.11-slim-bookworm

ENV PYTHONUNBUFFERED=1

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        postgresql-client \
        libpq-dev \
        gcc \
        g++ \
        git \
        libjpeg-dev \
        zlib1g-dev \
        libfreetype6-dev \
        libpng-dev \
        pkg-config \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /var/app/flap

WORKDIR /var/app/flap

COPY ./requirements.txt .

RUN pip install --no-cache-dir \
    "pip<25" \
    "setuptools<81" \
    wheel

RUN pip install --no-cache-dir \
    numpy==1.23.5

RUN pip install --no-cache-dir -r requirements.txt

# Fix Django 3.0 / psycopg2 2.9 timezone compatibility
RUN python -c "from pathlib import Path; \
p=Path('/usr/local/lib/python3.11/site-packages/django/db/backends/postgresql/utils.py'); \
s=p.read_text(); \
s=s.replace('if offset != 0:', 'if offset != 0 and offset != __import__(\"datetime\").timedelta(0):'); \
p.write_text(s)"

# Adds application code to the image
COPY . .

EXPOSE 8000
