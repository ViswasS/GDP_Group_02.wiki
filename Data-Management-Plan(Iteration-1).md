Data Management Plan — EdgeCare Triage
1) Summary of Data to Be Stored (field-level, non-technical friendly)
A. User & Access

User (all app accounts)

user_id (UUID)

role (Patient | Doctor | Admin)

name_first, name_last

email (unique)

phone (optional)

password_hash (never store raw passwords)

mfa_enabled (boolean)

status (active, suspended)

created_at, updated_at

Patient Profile

patient_id (FK → User.user_id)

dob, sex (optional), primary_language

consent_status (granted | revoked | pending)

consent_timestamp

Doctor Profile

doctor_id (FK → User.user_id)

license_number, specialty

clinic_name

Admin Profile

admin_id (FK → User.user_id)

admin_level (super, standard)

B. Questionnaires & Responses

Questionnaire (versioned set of questions)

questionnaire_id

title (e.g., “Skin Rash Intake v1.2”)

version

is_active

created_by (Admin)

created_at

Question

question_id

questionnaire_id (FK)

text

type (scale, boolean, text, select)

required (boolean)

order_index

Case (TriageCase) — one patient submission session

case_id

patient_id (FK)

questionnaire_id (FK)

submitted_at

status (open | triaged | doctor_reviewed | closed)

Response

response_id

case_id (FK)

question_id (FK)

answer_text (normalized text value)

answer_numeric (optional)

answer_choice (optional)

C. Images & AI Inference

Image

image_id

case_id (FK)

storage_uri (object storage path; images are not stored inside DB)

thumbnail_uri (optional)

captured_at

quality_flags (e.g., blurry=true, low_light=true)

hash (for deduplication)

AI Model Registry

model_id

name, version

framework (TF Lite, etc.)

quantization (int8, fp16)

deployed_at

AI Inference

inference_id

case_id (FK)

model_id (FK)

predicted_condition (text label)

severity (low | moderate | high)

confidence (0–1)

latency_ms

ran_on_device (boolean)

inferred_at

D. Triage Results, Doctor Actions & Guidance

Triage Result

result_id

case_id (FK)

recommendation (“Monitor at home”, “Seek care”)

self_care_advice (text)

follow_up_window (e.g., “48h”)

generated_at

Doctor Review / Override

review_id

case_id (FK)

doctor_id (FK)

action (confirmed | overridden)

final_diagnosis (optional)

notes

reviewed_at

E. Notifications, Tele-consult, Audit

Notification

notification_id

user_id (FK)

channel (app, email, sms)

message

sent_at

delivery_status

Teleconsult (optional, if prototyped)

tele_id

case_id (FK)

doctor_id (FK)

scheduled_start, scheduled_end

join_link (if external provider)

status

Audit Log

audit_id

actor_user_id (FK)

action (view_case, edit_result, override, export_pdf, login, etc.)

resource_type (Case, Image, Result, User, etc.)

resource_id

ip_address, user_agent

timestamp

F. Security, Session & Keys

Session

session_id

user_id (FK)

created_at, expires_at

ip_address

revoked (boolean)

KeyStore / Secrets (stored in a secure secrets manager; only references in DB)

key_id

purpose (encryption_at_rest, signing, etc.)

rotation_date



Add: 
doctors profile : experience
Question: itching level or pain level, duration(from how many days), medications taken till now for that rash, had this had previously,part of the body??
emergency case: also add doctor option in emergency case


Remove: teleconsult,