# Securo Finance for Runtipi

Community adaptation of Securo Finance for Runtipi Dynamic Compose v2.

Includes the web frontend, backend, PostgreSQL with pgvector, Redis, one-shot Alembic migrations, Celery worker and Celery beat.

## Notes

- This is an initial community package and has not been validated on the user's Runtipi instance yet.
- Uses `${APP_DATA_DIR}` for persistent database and application data.
- Credentials are generated during installation through Runtipi form fields.
- Keep regular backups of the app data before upgrading or uninstalling.
- The app uses the upstream `latest` image tags; consider pinning tested image versions for production.
