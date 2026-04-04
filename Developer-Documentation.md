**EdgeCare  
Developer Guide**

| Project        | EdgeCare                                                                                     |
| -------------- | -------------------------------------------------------------------------------------------- |
| Document scope | Developer environment setup, local testing, production deployment, and service configuration |
| Architecture   | Android mobile app + Node.js / Express backend and web UI + FastAPI ML service               |
| Wiki URL       |                                                                                              |

# **Purpose of This Document**

This document is intended to help a new developer pick up the current EdgeCare project, prepare a working development environment from scratch, run the system locally for testing, and understand the requirements and steps needed to deploy it to production. The document is written for the actual current implementation rather than for an earlier single-backend architecture.

The current system is not a monolith. It is composed of three operational parts that must be understood separately and then connected together during local setup and deployment:

**•** an Android mobile application used by patients and end users

**•** a Node.js / Express service that serves the web interface, REST API, static assets, authentication, and Socket.IO connections

**•** a separate Python FastAPI machine-learning service that performs image analysis, symptom analysis, fusion, and report generation

Because these parts live in different folders or repositories, a developer should set up and verify each service independently before attempting full end-to-end integration.

# Current System Overview

| System part         | Primary technology                                    | Main responsibility                                                                                                        |
| ------------------- | ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Android mobile app  | Kotlin, XML UI, Retrofit, TensorFlow Lite             | Patient-side mobile experience, image intake, API calls, ML service calls, and Cloudinary-based image upload               |
| Web/backend service | Node.js, Express, Prisma, MySQL, Socket.IO            | Business logic, user authentication, REST API, static doctor/admin/patient web pages, e-mail flows, and web socket support |
| ML service          | FastAPI, TensorFlow Lite, scikit-learn, Gemini gating | Image analysis, symptom analysis, result fusion, report generation, and ML health endpoints                                |

# Tools and Services Used

## Android mobile application

**•** Kotlin with Gradle-based Android build tooling

**•** AndroidX libraries, Navigation, ViewBinding, Material Components, RecyclerView, SwipeRefreshLayout, and DataStore

**•** Retrofit, Gson converter, OkHttp, and logging interceptor for API communication

**•** TensorFlow Lite and TensorFlow Lite Support for on-device analysis support

**•** Cloudinary configuration values for unsigned image upload flows

## Web and backend service

**•** Node.js with npm package management

**•** Express as the HTTP server framework

**•** Prisma Client with MySQL as the persistent relational database

**•** Socket.IO for real-time communication

**•** jsonwebtoken for JWT-based authentication and refresh-token handling

**•** Zod for validation, bcrypt/bcryptjs for password hashing, Nodemailer for SMTP mail delivery, and Helmet/CORS/Morgan middleware for security and logging

## Python ML service

**•** FastAPI as the inference API framework

**•** Uvicorn and Gunicorn-compatible ASGI runtime support

**•** TensorFlow Lite / Keras, OpenCV, Pillow, NumPy, scikit-learn, and Requests

**•** Gemini-based image gating before selected local inference paths

## External services and accounts

**•** MySQL database hosting for the Node backend

**•** SMTP account for password-reset and other outbound mail

**•** Groq API for chat-related AI functionality in the web/backend service, where enabled

**•** Gemini API for image-gating logic in the ML service

**•** Cloudinary account or equivalent existing configuration for image upload paths used by the mobile/web flows

# Development Environment Setup

A new developer should prepare the environment in the order below. The recommended sequence is backend first, ML service second, and Android app last. This order makes integration easier because the mobile application depends on the network endpoints exposed by the other two services.

## General machine prerequisites

**•** Install Git and confirm that repository cloning works normally.

**•** Install Node.js version 18.18 or higher, because Prisma packages in the current backend lockfile require at least that baseline.

**•** Install Python 3.10 or higher for the ML service. Python 3.11 is the safest practical choice because the source audit verified a clean Python 3.11 run successfully.

**•** Install MySQL and create a database instance that the Node backend can connect to.

**•** Install Android Studio together with a local Android SDK, platform tools, and an emulator image or prepare a physical Android device for testing.

**•** Install Postman for API testing, because the current project workflow uses Postman collections rather than a complete automated test suite.

## Backend setup from a clean machine

**1\.** Clone the Node backend and web service repository, then open a terminal in the project root.

**2\.** Run npm install to download all project dependencies declared in package.json.

**3\.** Create or update the environment file used by the backend. The values a new developer must replace with their own accounts include DATABASE_URL, JWT_ACCESS_SECRET, JWT_REFRESH_SECRET, SMTP_USER, SMTP_PASS, SMTP_FROM, and usually APP_BASE_URL. If AI chat is required, also set GROQ_API_KEY and confirm GROQ_MODEL. If custom origins are required, set CORS_ORIGINS. If a custom ML deployment is used, set ML_BASE_URL.

**4\.** Run npm run prisma:generate so that Prisma Client is generated for the current schema.

**5\.** Run npm run prisma:migrate to apply schema changes to the target MySQL database. The repository also contains npm run prisma:push, but migrate is the clearer choice when working from a clean developer environment.

**6\.** If demo content is needed, run npm run seed. The current seed script inserts demo patient data and cases, but it does not create full doctor or admin seed coverage, so a developer may still need to register or insert those accounts separately for broader testing.

**7\.** Start the backend in development mode with npm run dev. This launches nodemon against src/index.js.

**8\.** Verify that the service is listening correctly by opening the health endpoint and the database test endpoint before moving on to other services.

Important local-behavior note: the shipped browser-side doctor and admin JavaScript defaults do not always point to localhost during local browser testing. In some flows, localhost is rewritten to the deployed production origin unless a custom API base is injected. Postman local testing still works correctly, but browser-based local verification should be done carefully after confirming the frontend API base behavior for that page.

## ML service setup from a clean machine

**1\.** Clone the ML service repository or open its folder in a separate terminal.

**2\.** Create a fresh Python virtual environment using Python 3.10 or higher. Python 3.11 is recommended because it was already verified against the current route set.

**3\.** Install dependencies with pip install -r requirements.txt.

**4\.** Review environment-controlled behavior before startup. The image pipeline can be affected by CLEAR_SKIN_SUPPRESSION_THRESHOLD, RUN_SUPPRESSED_IMAGE_MODELS, DISEASE_TFLITE_NORMALIZE, DISEASE_TFLITE_DEBUG, GEMINI_GATE_ENABLED, GEMINI_API_KEY, GEMINI_MODEL, GEMINI_GATE_TIMEOUT, GEMINI_GATE_CONNECT_TIMEOUT, GEMINI_GATE_READ_TIMEOUT, GEMINI_GATE_MAX_RETRIES, GEMINI_GATE_FAIL_OPEN, and GEMINI_GATE_DEBUG.

**5\.** Confirm that the required model artifacts exist in the paths expected by the service. At minimum, the current code expects a severity model under model/skin_model.tflite and disease-model artifacts under the exported six-class model path used by the active image model implementation.

**6\.** Start the service locally with python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload.

**7\.** Verify the service by testing the root endpoint and the ML health endpoint. Then confirm that the analyze-symptoms, fuse-results, generate-report, and analyze-image routes respond as expected.

**8\.** If the model-metrics endpoint is needed, make sure the JSON metric files have been generated and placed in the expected model directory; otherwise that route will return an error payload rather than a successful metrics response.

## Android app setup from a clean machine

**1\.** Clone the Android project and open it in Android Studio.

**2\.** Allow Gradle to sync, then create or update the local.properties file so sdk.dir points to the Android SDK on the current machine. This file is machine-specific and must be replaced locally.

**3\.** Confirm that the project is compiling against Android SDK 35 with minimum SDK 29 and target SDK 35, as defined in the audited build configuration.

**4\.** Review the current BuildConfig constants in app/build.gradle.kts. A new developer must replace or confirm BASE_URL, ML_BASE_URL, CLOUDINARY_CLOUD_NAME, and CLOUDINARY_UPLOAD_PRESET if they are not using the existing hosted services and Cloudinary account.

**5\.** Build the debug app using the Gradle wrapper. The typical command-line flow is gradlew assembleDebug followed by gradlew installDebug, although Android Studio run actions may also be used.

**6\.** Connect a device or start an emulator that meets the minimum supported Android version.

**7\.** Launch the application and confirm that the login activity starts correctly.

**8\.** Test the full mobile integration only after both the backend service and the ML service are already reachable, because the mobile app depends on those external endpoints for major functionality.

# How to Run the Code for Testing

Testing should be performed service by service first, then as an integrated workflow. This prevents false failures caused by a missing dependency in another part of the stack.

## Backend runtime verification

**•** Start the backend with npm run dev for development or npm start for a production-like local run.

**•** Open GET /health to verify that the application process is alive.

**•** Open GET /api/v1/db-test to verify database connectivity.

**•** Log in through the API or web UI and test an authenticated endpoint such as GET /api/v1/users/me.

## ML service runtime verification

**•** Open GET / to confirm the FastAPI service is reachable.

**•** Open GET /ml/health to confirm health status.

**•** Test POST /ml/analyze-symptoms with a valid JSON body.

**•** Test POST /ml/fuse-results with valid image and symptom score inputs.

**•** Test POST /ml/generate-report with the expected JSON structure.

**•** Test POST /ml/analyze-image using multipart file upload once the required model files are confirmed present.

## Android runtime verification

**•** Build and install the debug APK on an emulator or device.

**•** Verify login, registration, and core navigation.

**•** Verify that image selection works through the content picker.

**•** Verify that API-backed screens communicate with the backend successfully.

**•** Verify that ML-backed flows reach the configured ML service successfully.

**•** Verify that Cloudinary-linked image upload flows succeed with the current configured account and preset.

## Postman API testing workflow

The current project testing approach relies heavily on Postman collections rather than a fully complete automated test pipeline. A new developer should therefore include Postman verification as part of normal local setup.

**1\.** Import the available Postman collections and environments from the repository, including the authentication and case-flow collections.

**2\.** Set the environment base URL to the local backend origin that is currently running on the machine.

**3\.** Run the authentication requests first so that valid access and refresh tokens are generated.

**4\.** Run user, case, and role-protected endpoints in the expected order so authorization-dependent tests do not fail for unrelated reasons.

**5\.** Record any required bearer tokens and refresh tokens in the environment variables used by the collection.

**6\.** Use Postman again after every major configuration change, especially when database credentials, JWT secrets, or CORS settings are changed.

## Automated testing limitations a new developer should know

The current repositories do not provide a single clean, end-to-end automated test command for the full platform. The backend repository contains test files, but package.json does not expose a complete test script and one test imports a dependency that is not declared in the package manifest. The Android project contains only basic example unit and instrumented tests. The ML service can be tested successfully by route verification, but the route behavior depends on the presence of model files and, in some paths, Gemini configuration. For that reason, manual service verification plus Postman testing is still a required part of the current developer workflow.

# How a New Developer Can Use Their Own Service Accounts

The project intentionally should not include private passwords or production secrets. However, a new developer still needs to know exactly where to replace account-bound configuration values.

| Service area                  | What to replace                                                        | Why it matters                                                                        |
| ----------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Node backend / database       | DATABASE_URL                                                           | Points Prisma to the developer's own MySQL instance                                   |
| Node backend / auth           | JWT_ACCESS_SECRET, JWT_REFRESH_SECRET                                  | Required for issuing and validating access and refresh tokens                         |
| Node backend / mail           | SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS, SMTP_FROM                  | Required for password reset and other outbound mail flows                             |
| Node backend / AI chat        | GROQ_API_KEY and optionally GROQ_MODEL                                 | Required if Groq-backed chat behavior is enabled                                      |
| Node backend / public app URL | APP_BASE_URL and CORS_ORIGINS                                          | Required for correct origin handling, password-reset links, and browser access        |
| ML service / Gemini           | GEMINI_API_KEY and optionally GEMINI_MODEL                             | Required for image-gating behavior used by the current inference logic                |
| ML service / model artifacts  | Model files under model/ and exports/                                  | Required so local inference routes can load actual artifacts                          |
| Android app                   | BASE_URL, ML_BASE_URL, CLOUDINARY_CLOUD_NAME, CLOUDINARY_UPLOAD_PRESET | Required so the app points to the developer's own API, ML service, and upload account |