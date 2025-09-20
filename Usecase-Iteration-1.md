# Use Case 1: Send a Skin Complaint (Text)
**Objective:** Patient sends a skin complaint by text.

**Actor:** Patient

**Inputs:**

Text description of the skin condition (location, duration, pain/itch scale, recent changes).

**System Actions:**

Validate the input (required fields, length, profanity/privacy filters).

Store the report securely (edge-only by default; upload only with permission).

Perform severity/triage analysis on the text (edge model + red-flag rules).

**Outputs:**

Confirmation message to the patient.

Initial triage advice (e.g., self-care vs. seek care) with confidence.