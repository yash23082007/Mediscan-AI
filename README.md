# MediscanAI

MediscanAI is a research prototype for guided symptom intake, experimental model estimates, and clinician review. It is not clinically validated, does not provide a diagnosis, and is not for emergency care.

## What it includes

- **Patient workspace:** account registration, a branching symptom questionnaire, saved assessment summaries, and health records.
- **Clinician workspace:** a review queue, case details, review feedback, and aggregate analytics for authorized clinician or administrator accounts.
- **Model transparency:** service availability, dataset metadata, source notes, and limitations are shown in the application.
- **Research model:** a scikit-learn classifier served by the Python AI service. Training profiles are synthetic symptom combinations, not patient records. The listed test profiles overlap with training data, so the project does not publish performance metrics.

The model may return no estimate. A model estimate is not clinical evidence or medical advice. Users should consult a qualified healthcare professional for health concerns. For a suspected emergency, contact local emergency services.

## Architecture

| Component | Location | Purpose |
| --- | --- | --- |
| Web client | `client/` | Next.js and React interface |
| API | `server/` | Node.js and Express authentication, assessment, records, and review endpoints |
| AI service | `ai-engine/` | Flask API serving the symptom classification model |
| Database setup | `database/` | MongoDB questionnaire seed and local demo-account setup |

Docker Compose runs MongoDB, the AI service, the API, and the web client. The local database uses a MongoDB replica set for transactions.

## Run locally with Docker

Requirements: Docker Desktop with Compose support.

From the repository root:

```sh
docker compose up --build
```

When the services report healthy, open:

- Web app: <http://localhost:3000>
- API liveness: <http://localhost:3001/api/health>
- API readiness: <http://localhost:3001/api/health/ready>

Compose binds the web client, API, and MongoDB ports to `127.0.0.1`. Its default database is local to the Compose volume. Do not point local development at a production database. The Compose fallback secrets are for local development only; configure private, persistent secrets for any deployed environment.

To stop the services, press `Ctrl+C` if running in the foreground, or run:

```sh
docker compose down
```

`docker compose down` preserves the database volume. Do not run `docker compose down -v` if you need to keep local QA data.

## Configuration

Docker Compose has local defaults and does not require a checked-in secrets file. For other local or deployment setups, use `.env.example` as a list of supported variables and provide values through your local environment or the hosting provider's secret manager. Never commit `.env` or put credentials in source control.

Important settings include:

- `MONGODB_URI` and `MONGODB_DB_NAME` for the API database.
- `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, and `ENCRYPTION_KEY` for authentication and field encryption.
- `AI_ENGINE_URL` and `AI_API_KEY` for the API-to-model connection.
- `API_ORIGIN` for the Next.js same-origin API proxy.
- `CORS_ORIGIN` for the browser origin allowed by the API.

Secrets and encryption keys must remain stable across restarts when persisted data depends on them. Use strong, unique values in deployment; do not use Compose fallback values in production.

## Development commands

Run commands from the relevant directory:

```sh
# Web client
cd client
npm install
npm run dev
npm run lint
npm run build
```

```sh
# API
cd server
npm install
npm test
```

```sh
# AI service tests
cd ai-engine
python -m pip install -r requirements.txt
python -m pytest test_logic.py test_api.py -q
```

The API's `start` and `dev` scripts initialize the MongoDB questionnaire before starting the server. Start MongoDB and the AI service first, and provide the API environment variables described above.

The client's Playwright end-to-end tests are run with:

```sh
cd client
npm test
```

End-to-end tests that exercise registration or submit assessments create synthetic records. Use an isolated local test database.

## Local clinician demo account

The demo seed script creates or updates the synthetic administrator `demo-admin@local.invalid`. It requires a private `DEMO_ADMIN_PASSWORD` of at least 16 characters and refuses to run when `NODE_ENV=production`.

```sh
cd server
npm run seed:demo
```

Use this only with a local, non-production database. The seed script does not print the password.

## Deployment notes

- **Frontend:** configure the Vercel project root directory as `client/` and set the server-only `API_ORIGIN` to the deployed API URL.
- **API and AI service:** the repository includes a Docker deployment configuration for Render. Set `MONGODB_URI`, `CORS_ORIGIN`, and persistent secrets in the Render environment settings.
- Verify API readiness and database/model connectivity after deploying. Do not treat a successful build or a live health endpoint as evidence of clinical validity.

## Data, privacy, and clinical limits

- The bundled symptom dataset consists of synthetic symptom profiles derived from a public dataset source; it is not a collection of patient records.
- The current evaluation profiles overlap with training profiles. The model has not been independently evaluated or clinically validated.
- Allergy and chronic-condition fields are application-level encrypted before database storage. This prototype does not claim HIPAA compliance or that every stored field is encrypted.
- Clinician accounts and qualifications are not independently verified by this prototype. Review feedback is stored separately and is not used to retrain the model.
- Do not enter real patient information into this research prototype.

## License

No license file is currently included. Contact the repository owner before redistributing or reusing this project.
