# EdgeCare-Triage

### Team Members: Himaja Kaishetty, Tharun Guda, Viswas Setty, Vamshi Krishna Balupari

# Functional Requirements


## The System SHALL:

### Permit Patient Profile Updates:
The system SHALL allow patients to update or correct demographic information such as gender, age, allergies, and known medical conditions.

### Acknowledge Successful Submissions:
The system SHALL display confirmation messages immediately after successful transmission of symptom information or image uploads.

### Preserve Recent Results:
The system SHALL enable patients to view their most recent triage results before closing the application or web session.

### Provide Emergency Contact Access:
The system SHALL offer immediate access to emergency contact numbers (e.g., 911) whenever critical or high-risk symptoms are detected by the AI engine.

### Maintain Session Security:
The system SHALL implement automatic session timeouts and force log-off to preserve patient privacy if the application remains idle.

## The System SHOULD:

### Adapt Questionnaires Dynamically:
The system SHOULD present a structured symptom input form that captures key patient details such as duration, severity, and additional notes. Future versions MAY introduce conditional follow-up questions based on patient responses to improve diagnostic accuracy.

### Provide Personalized Health Reports:
The system SHOULD display structured triage reports that summarize AI analysis results, doctor feedback, and follow-up recommendations in a clear and organized format.

### Enable Selective Data Exports:
The system SHOULD allow patients to export specific data segments, for example, only the previous month’s results or AI-generated versus doctor-approved reports, rather than a complete backup, just a few recent queries.

### Support Regional Skin Condition Customization:
The system SHOULD allow customization of rash-related questionnaires and diagnostic parameters based on regional environmental factors (e.g., humidity, temperature, common local allergens) that may influence skin conditions.

## The System MAY:

### Integrate with Pharmacy Systems:
The system MAY interoperate with pharmacy platforms to enable patients to directly order doctor-prescribed medication.

### Include AI-Powered Chatbots:
The system MAY employ AI-driven chatbots as an initial triage support layer to guide patients before a full doctor review.

### Offer Predictive Health Analysis:
The system MAY leverage predictive analytics to identify recurring patterns of abnormal health behavior that may indicate chronic conditions.

### Support Family or Guardian Accounts:
The system MAY provide multi-patient family accounts, allowing guardians to manage and monitor dependents such as children or elderly family members.