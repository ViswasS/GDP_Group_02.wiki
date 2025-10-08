## Investigation: Requirements Engineering

The EdgeCare Triage project requires a structured approach to ensure that both patient needs and clinical expectations are met. The goal is to clearly define the functional and non-functional requirements that guide the system’s development, while also identifying constraints such as dataset availability, ethical use of medical data, and technical feasibility.

**1. Problem Understanding**

Patients often experience uncertainty when deciding whether to seek medical care. This results in:

Delayed consultations and worsening conditions.

Unnecessary clinic visits that burden healthcare providers.

Lack of awareness about precautionary measures or self-care.

Doctors, on the other hand, lack structured pre-screening data that could streamline decision-making.

**2. Stakeholder Goals**

Patients: Gain an initial understanding of their condition, receive self-care guidance, and know when to seek professional care.

Doctors: Access structured triage reports with severity classification to save time in consultations.

Healthcare Systems: Reduce unnecessary visits and optimize resources.

**3. Functional Requirements**

Ability to upload images of skin conditions.

Symptom input form (itchiness, duration, severity, etc.).

AI-based disease classification (e.g., acne, eczema, psoriasis).

Severity prediction and precautionary steps.

Generation of structured triage reports for doctors.

Doctor dashboard for reviewing patient cases and analytics.

**4. Non-Functional Requirements**

Accuracy: Reliable predictions with explainability support.

Scalability: Ability to expand to more diseases in the future.

Security & Privacy: Patient data must be encrypted and anonymized.

Usability: Simple, intuitive interface accessible to non-technical users.

Performance: Quick predictions for real-time triage use.

**5. Constraints**

Limited access to high-quality medical datasets.

Requirement for refined and well-labeled images.

Ethical and regulatory considerations (HIPAA/GDPR compliance).

Limited compute power for deployment on mobile/edge devices.

**6. Success Criteria**

Early prototype successfully classifies at least 3 common skin conditions.

Provides actionable precautionary measures and clear next steps.

Generates structured reports that doctors can validate and trust.

Achieves explainability through Grad-CAM/SHAP visualizations.