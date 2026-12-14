# Habib-main

Existing Python/Aiohttp project with Firebase Realtime Database persistence.

## Deployment

See `RAILWAY-DEPLOY.md` for Railway Variables, Firebase service-account setup,
legacy JSON migration, and verification instructions.

Required Railway Variables:

- `FIREBASE_DATABASE_URL`
- `FIREBASE_SERVICE_ACCOUNT_JSON`
The existing admin password remains unchanged; no `ADMIN_PASSWORD` variable is needed.

The Firebase Admin SDK is used only by the Python backend. Do not commit a real
service-account JSON file or private key.
