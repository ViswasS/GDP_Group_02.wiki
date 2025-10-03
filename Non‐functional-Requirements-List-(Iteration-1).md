## Requirements
**Performance**

The system must provide image-based triage results within a reasonable time (e.g. triage inference end-to-end ≤ 10 seconds).

The system must load pages in the doctor portal (patient history, triage results) in under ~3 seconds under nominal load.

**Security & Privacy**

All communication between app and server (if used) must be encrypted (HTTPS / TLS).

Stored patient data and images must be encrypted at rest.

Access control must limit data visibility: patients can view only their own data; doctors only their assigned patients.

The system must not expose sensitive APIs or raw patient images to unauthorized parties.

**Usability**

UI forms and symptom questionnaires must be simple and intuitive, enabling users to finish input in under ~2 minutes.

Error and feedback messages must be clear, instructive, and non-technical.

**Reliability & Availability**

The system should support offline capture and deferred syncing when connection is available.

The system should maintain uptime in the doctor portal (i.e. low downtime).

**Maintainability & Logging**

Actions (triage generation, override, edits) must be logged with timestamps for traceability.

The codebase should be modular and documented to allow future updates (e.g. swapping AI model).

**Portability / Platform Support**

The prototype should run on Android mobile devices (for patient app) and modern web browsers for the doctor portal.

The system should be deployable in web environments (e.g. cloud, server or hosting service) without heavy platform dependencies.

**Compliance / Disclosure**

The app must display a disclaimer that it is a preliminary triage tool and does not replace medical diagnosis.