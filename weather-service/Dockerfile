FROM ghcr.io/open-meteo/open-meteo:1.8.0

ENV REMOTE_DATA_DIRECTORY=https://openmeteo.s3.amazonaws.com/data/ \
    DATA_DIRECTORY=/tmp/openmeteo/ \
    CACHE_SIZE=128MB \
    REMOTE_DATA_MAX_CONCURRENT_FETCHES=12 \
    REMOTE_DATA_PRELOAD_MAX_AGE_SECONDS=0

ENTRYPOINT []
CMD ["sh", "-c", "mkdir -p /tmp/openmeteo && exec /app/openmeteo-api serve --env production --hostname 0.0.0.0 --port \"${PORT:-8080}\""]
