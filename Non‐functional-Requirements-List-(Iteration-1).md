## Non-Functional Requirements

## 1. Performance

The EdgeCare AI system must process uploaded images and symptom data quickly to provide near real-time triage feedback.

The application should load interfaces and display results promptly, ensuring smooth user interaction for patients and doctors.

Notifications and alerts regarding precautionary measures or severity assessments must be delivered reliably without delays.

## 2. Security

All patient data, including images, symptom inputs, and generated reports, must be encrypted during storage and transmission.

User accounts (patients and physicians) must be protected with strong authentication mechanisms to prevent unauthorized access.

## 3. Stability & Reliability

The application must handle crashes, network interruptions, or unexpected shutdowns gracefully without data loss.

Generated triage reports and notifications should remain consistent and accurate under variable workloads.

## 4. Availability

Patients should be able to use the app to check preliminary assessments and view precautionary measures even if the central server is temporarily unavailable.

## 5. Usability

The interface should be simple, intuitive, and user-friendly for non-technical patients.

Results, alerts, and guidance must be displayed in clear, actionable language (e.g., “apply topical care” or “schedule a doctor visit”), avoiding technical errors or faults.

## 6. Scalability

The platform should efficiently handle a growing number of patients, doctors, and triage cases without performance degradation.

The backend should allow easy integration of additional diseases or conditions, ensuring future expansion of the system.

## 7. Maintainability

AI models and classification algorithms should be updateable independently without requiring a complete system reinstall.

The codebase must remain modular, allowing seamless addition of new disease categories, reporting features, or analytics tools.

## 8 Explainability

AI predictions must be interpretable for both patients and doctors, providing visual explanations (e.g., Grad-CAM or SHAP) that highlight why a certain condition was identified.

Explainable outputs help build trust in AI decisions and support informed clinical action.

## 9 Interoperability

The AI-generated outputs should be easily understandable by all types of users doctors, patients, and caregivers.

Each triage result must include step-by-step instructions and clear precautionary measures, ensuring users can confidently follow the suggested next steps without medical or technical expertise.

## 10. Privacy & Compliance

Only authorized physicians should access patient data and generated triage reports.

Patients must retain full control over their personal data, including options to download or delete information, ensuring strict compliance with healthcare regulations.