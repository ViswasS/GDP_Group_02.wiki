## Non-Functional Requirements

## 1. Performance

The Edge AI device must analyze posture and provide feedback quickly to support real-time therapy adjustments.

The mobile application should load promptly and feel responsive for smooth user interactions.

Reminders for exercises and therapy sessions must be delivered reliably and on schedule.

## 2. Security

All data captured by the Edge AI device, including video and posture information, must be encrypted before transmission to the app or server.

Patient accounts must be secured with strong authentication mechanisms to prevent unauthorized access.

## 3. Stability & Reliability

The Edge AI device should continue functioning offline if internet connectivity is lost, syncing results once connection is restored.

The mobile application should recover gracefully from crashes, network interruptions, or unexpected shutdowns.

Daily reminders and notifications must be sent consistently without failure.

## 4. Availability

The doctor dashboard must remain accessible whenever required.

Patients should still be able to perform exercises and store results locally, even if the server is temporarily unavailable.

## 5. Usability

The mobile app should be easy to use for elderly patients, with clear buttons, readable fonts, and intuitive voice/text instructions.

Feedback should be displayed in simple, actionable terms (e.g., “straighten your back”) rather than technical scores alone.

## 6. Scalability

The platform should support a growing number of patients and doctors without performance degradation.

Cloud services should automatically scale to handle peak usage periods, such as mornings when multiple patients perform exercises simultaneously.

## 7. Maintainability

AI models on the Edge device should be updateable independently, without requiring a full system reinstall.

The system code should be modular to allow easy addition of new features, such as new exercise types or monitoring metrics.

## 8. Privacy & Compliance

Only authorized doctors should have access to patient exercise data.

Patients must retain control over their personal data, including the ability to delete or download it as needed, in compliance with privacy regulations.