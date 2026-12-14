# # Day 1 start: this works on a laptop, but it is not ready for production.
# # Today's task is to find what is wrong with it and fix it.
# FROM python:3.12

# WORKDIR /app
# COPY . .
# RUN pip install -r requirements.txt

# CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]




# ==========================================
# STAGE 1: DEPENDENCY BUILDER
# ==========================================

FROM python:3.12-slim-bookworm AS dependencies

# Set up dependency workspace
WORKDIR /tmp/build

# Create isolated Python environment
RUN python -m venv /opt/python-env

ENV PATH="/opt/python-env/bin:$PATH"

# Install dependencies before application code
COPY requirements.txt /tmp/build/

RUN pip install --upgrade pip --no-cache-dir && \
    pip install --no-cache-dir -r requirements.txt


# ==========================================
# STAGE 2: APPLICATION RUNTIME
# ==========================================

FROM python:3.12-slim-bookworm AS application

# Configure runtime environment
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONFAULTHANDLER=1 \
    PATH="/opt/python-env/bin:$PATH"

WORKDIR /app

# Create an unprivileged application account
RUN groupadd -r service && \
    useradd -r -g service -u 10001 \
    -d /home/service -m -s /usr/sbin/nologin service

# Transfer installed Python dependencies
COPY --from=dependencies /opt/python-env /opt/python-env

# Add application files with restricted ownership
COPY --chown=service:service app/ /app/app/

# Drop root privileges
USER service

# Expose FastAPI service port
EXPOSE 8000

# Monitor application availability
HEALTHCHECK --start-period=20s \
    --interval=30s \
    --timeout=5s \
    --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)" || exit 1

# Launch the API server
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
