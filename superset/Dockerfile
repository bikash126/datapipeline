FROM apache/superset:latest

USER root

# Install Trino SQLAlchemy dialect directly into Superset's runtime virtualenv.
RUN /app/.venv/bin/python -m ensurepip --upgrade \
    && /app/.venv/bin/python -m pip install --no-cache-dir sqlalchemy-trino cachetools

USER superset
