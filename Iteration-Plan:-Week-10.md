# Iteration Plan – Week 10

## 1. Status of Previous Iteration

All tasks planned for **previous Iteration ** were completed and verified.

- Chat functionality between patient and doctor was fully implemented and tested.
- Case creation and case list workflows were verified with backend API integration.
- Navigation between Dashboard, Cases, Chat, and Profile sections was stabilized.
- Notifications for new messages and case updates were validated.
- Emulator testing confirmed correct UI rendering and API communication.
- No pending or incomplete tasks remain from the previous iteration.

---

## 2. Tasks Moved from Previous Iteration

None.

All tasks from the previous iteration were completed within the planned timeline and validated through emulator testing, API verification, UI interaction testing, and case workflow validation.

---

## 3. Tasks Moved to Current Iteration

None.

Iteration 10 focuses on implementing the **patient profile module**, integrating **ML-based rash image analysis**, extending **case creation fields**, and ensuring the same functionality is implemented consistently in the **web application**.

---

## 4. Task Assignments – Current Iteration

| Student Name | Task | Verification |
|---------------|------|--------------|
| **Tharun Guda** | Implement patient profile module in mobile app, including profile screen layout, API integration for fetching profile data, edit/update profile flow, and handling loading/error states. | Profile screen displays user data correctly; updates saved successfully; UI reflects updated information. |
| **THimaja Kaishetty** | Integrate ML image analysis in the mobile case creation workflow, including multipart image upload, API connection, parsing severity prediction, and displaying severity results in the UI. | Image upload works correctly; ML response parsed successfully; severity card displayed; retry works on failure. |
| **Vamshi Krishna** | Extend case creation fields in the mobile app, including additional symptom inputs (duration, triggers, itching, pain, spreading, fever, medication history) with updated validation and API payload mapping. | Form accepts new fields correctly; validation prevents invalid input; case submission sends updated payload successfully. |
| **Viswas Setty** | Apply same updates in the web application, including extended case creation fields, ML image upload integration, UI display of severity results, and validation handling. | Web case creation works correctly; image preview shown; ML severity result displayed; API responses handled properly. |

---

## 5. Verification & Demonstration Plan

- Patient profile screen loads and displays backend user information correctly.
- Profile edit functionality updates data successfully in the backend.
- Case creation includes the newly added symptom fields and validations.
- Rash image upload sends a multipart request and receives ML analysis response.
- ML severity prediction is displayed clearly in the UI.
- Web application supports the same case creation fields and ML image analysis workflow.

---

## 6. Deliverables

- Fully functional patient profile module in the mobile application.
- ML-based rash image severity analysis integrated with the mobile case creation workflow.
- Extended case creation fields implemented with updated validation and API mapping.
- Web application updated with the same case creation fields and ML integration.
- Consistent API usage and workflow between mobile and web platforms.