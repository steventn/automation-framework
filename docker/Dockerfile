FROM python:3.12-slim AS python-tests
WORKDIR /framework
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY requirements.txt ./
RUN python -m pip install --no-cache-dir -r requirements.txt
COPY api ./api
COPY infrastructure ./infrastructure

FROM mcr.microsoft.com/playwright:v1.64.1-noble AS ui-tests
WORKDIR /framework/ui
COPY ui/package.json ui/package-lock.json ./
RUN npm ci
COPY ui/ ./
