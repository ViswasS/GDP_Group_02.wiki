# **Deployment Guide**

Production deployment should be treated as a multi-service rollout. Each service has its own runtime requirements, environment variables, and health checks. A deployment is not complete until all service-to-service connections and external integrations have been verified.

## **Production deployment requirements**

**•** A Node.js runtime compatible with Prisma and the current backend dependency tree

**•** A reachable MySQL database for the Node backend

**•** A Python runtime of 3.10 or higher for the ML service

**•** All required model files present on the ML host

**•** Environment variables configured for backend auth, mail, AI integrations, and allowed origins

**•** Network access that permits the backend and client applications to reach the ML service, SMTP provider, Groq, Gemini, and any image-upload provider in use

**•** WebSocket support on the Node deployment target because Socket.IO is part of the application runtime

## Recommended deployment order

**1\.** Provision the MySQL database and create the production database user and credentials.

**2\.** Deploy the Node backend and web service with its production environment variables, but do not yet consider the deployment complete until database migrations and health verification succeed.

**3\.** Run Prisma client generation and apply schema changes to the production database.

**4\.** Deploy the Python ML service with the required model artifacts and Gemini configuration.

**5\.** Update backend and client configuration so the correct production ML service URL is used.

**6\.** Update the Android application configuration so production BASE_URL, ML_BASE_URL, and any Cloudinary values point to live services.

**7\.** Run post-deployment smoke tests across health routes, login flows, case flows, and at least one ML-backed inference flow.

## Detailed Node backend deployment steps

**1\.** Create the production environment file or deployment-platform variables for DATABASE_URL, JWT_ACCESS_SECRET, JWT_REFRESH_SECRET, SMTP settings, APP_BASE_URL, CORS_ORIGINS, and optional AI-related values such as GROQ_API_KEY and ML_BASE_URL.

**2\.** Install dependencies with npm install on the target host or through the platform build process.

**3\.** Run npm run prisma:generate so Prisma Client matches the deployed schema.

**4\.** Apply schema changes to the production database. The repository scripts expose prisma migrate dev and prisma db push; choose the method consistent with the team's migration practice, and verify the resulting schema before going live.

**5\.** Start the service with npm start so node src/index.js serves the API, static web assets, health endpoint, and Socket.IO connections on the configured port.

**6\.** Open the production health endpoint and the database test endpoint to verify application and database availability.

**7\.** Confirm that role-based login, JWT issuance, and a protected endpoint are all working before declaring deployment successful.

## Detailed ML service deployment steps

**1\.** Prepare the host environment with Python 3.10 or higher and install the requirements file.

**2\.** Copy the required model artifacts to the exact file paths expected by the current source implementation.

**3\.** Set GEMINI_API_KEY and any other required gate-related environment values.

**4\.** Start the service with an ASGI-compatible command such as uvicorn app.main:app bound to the deployment host and port, or use a platform-native FastAPI deployment process if the provider supports it.

**5\.** Verify the root path, /ml/health, and at least one JSON-based inference endpoint.

**6\.** Verify /ml/analyze-image using a real file upload after confirming model access on the server.

**7\.** If /ml/model-metrics is part of the production requirement, generate and deploy the expected metrics JSON files as well.

## Android release preparation notes

The Android application is deployed differently from the web and ML services because it is distributed as an app build rather than a continuously running server. Before producing a release build, the team should verify that the BuildConfig values point to production endpoints, that the image upload account settings are correct, and that any signing material required for release distribution is available on the build machine. The audited repository does not include release keystore material in source control, so signing must be handled with the team's own secure release process.

# Post-Deployment Verification Checklist

| Verification item                    | Expected result                                                            |
| ------------------------------------ | -------------------------------------------------------------------------- |
| Backend health route                 | Returns a successful health response                                       |
| Backend database test                | Confirms production database connectivity                                  |
| JWT login flow                       | Returns valid access and refresh tokens                                    |
| Protected backend route              | Succeeds with a valid bearer token                                         |
| ML root and health routes            | Return successful responses                                                |
| ML JSON inference routes             | Return successful inference or structured output                           |
| Image-analysis route                 | Accepts file upload and returns a valid response                           |
| Android app login against production | Succeeds using live endpoints                                              |
| Android or web case flow             | Can create or retrieve live case data successfully                         |
| Mail flow                            | Password-reset or equivalent outbound mail arrives through configured SMTP |

# Conclusion

A new developer can successfully begin work on the current EdgeCare project only if the system is treated as a three-part architecture. The Android app, the Node backend, and the Python ML service each have their own setup requirements and account-bound configuration. Once those services are configured in the correct order, the project can be tested locally using health checks, Postman collections, manual mobile verification, and endpoint-level ML validation. Production deployment follows the same principle: deploy each service carefully, verify each dependency, and then confirm the full integrated workflow.