![alt](url)# Use Case 1: Send a Skin Complaint (Text)
**Objective:** Patient sends a skin complaint by text.

**Actor:** Patient

**Inputs:**

Text description of the skin condition (location, duration, pain/itch scale, recent changes).

**System Actions:**

Validate input (required fields, length, image quality checks).

Store report securely (edge-only by default; upload to server only with patient's permission).

Conduct on-device pre-screening:

Run an edge AI model on text + image.

Apply red-flag detection rules for urgent cases.

Generate triage advice (e.g., "self-care" vs. "seek medical attention").

Allow sharing with the doctor (with the patient's consent).

Log entry in patient's history.

![WhatsApp Image 2025-09-19 at 20 21 01_8bb81fdd](https://github.com/user-attachments/assets/a0e054d2-f24e-4360-b5dc-9ee561dd42c7)
