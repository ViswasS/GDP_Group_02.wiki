## Investigation: Requirements Engineering

The EdgeCare Triage project requires a methodical process in ensuring patient needs and clinical expectations are met. The goal is to have clearly stated functional and non-functional requirements that guide the system development, as well as define constraints such as availability of datasets, ethical use of medical data, and technical viability.

**1. Problem Understanding**

Patients tend to feel ambiguous when they choose to seek medical care. This results in:

Delayed consultations and worsening conditions.

Useless clinic visits that burden healthcare practitioners.

Lack of awareness of precautionary procedures or self-management.

Physicians, on the other hand, lack pre-screening information with structured format that might ease decision-making.

**2. Stakeholder Goals**

Patients: Receive a preliminary assessment of their condition, receive referred to self-care, and know when to see a professional.

Physicians: Obtain structured triage reports with severity grading to reduce consultation time.

Healthcare Systems: Reduce unnecessary visits and maximize utilization.

**3. Functional Requirements**

Image upload feature for skin condition photos.

Symptom input form (itch, duration, severity, etc.).

Disease classification using AI (e.g., acne, eczema, psoriasis).

Severity prediction and precautionary measures.

Auto-generating structured triage report for physicians.

Physician's dashboard for case viewing of patients and analytics.

**4. Non-Functional Requirements**

Accuracy: Reliable predictions with explainability features.

Scalability: Scalable to other diseases in the future.

Security & Privacy: Patient information needs to be encrypted and anonymized.

Usability: Simple, intuitive interface for non-technical users.

Performance: High-speed predictions for real-time triage use.

**5. Constraints**

Limited datasets of high-quality medical images.

Requirement of high-quality and well-annotated images.

Ethical and regulatory compliance (HIPAA/GDPR).

Limited compute resources for mobile/edge deployment.

**6. Success Criteria**

Prototype correctly classifies at least 3 common skin ailments.

Provides actionable preventive steps with clear next actions.

Provides structured reports that are easily auditable by doctors and trustworthy.

Explainability is delivered through Grad-CAM/SHAP visualizations.