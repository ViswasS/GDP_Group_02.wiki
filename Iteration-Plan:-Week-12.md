# Iteration Plan: Week 12

## 1. Status of Previous Iteration
All tasks planned for the previous iteration were completed and verified.

- ML-based image upload and severity prediction was fully implemented and tested.
- Case creation with extended fields was successfully integrated and validated.
- Patient profile module was completed with full functionality.
- Web and mobile applications were aligned with consistent workflows and API integration.

No pending or incomplete tasks remain from the previous iteration.

---

## 2. Tasks Moved from Previous Iteration
None.

All tasks from the previous iteration were completed on time and validated through testing, API verification, UI interaction checks, and workflow validation.

---

## 3. Tasks Moved to Current Iteration
None.

Iteration 12 focuses on enhancing the system with AI chat automation, advanced image analysis, suppression logic, and admin/doctor workflow features.

---

## 4. Task Assignments – Current Iteration

| Student Name        | Task | Verification |
|--------------------|------|--------------|
| Tharun Guda | Integrate Groq API into chat system, create system prompt for skin-related queries, implement message filtering (case vs non-case), handle fallback responses and API failures, and store AI responses in database. | Chat responds only to skin-related queries; unrelated queries return safe fallback; API failures handled; responses stored with metadata. |
| Himaja Kaishetty | Integrate Gemini Vision API, classify images (rash, clear skin, non-skin), generate disease reasoning, extract severity and confidence, normalize output format, and store responses in database. | Image classification works correctly; severity & confidence extracted; normalized response stored; tested with multiple image types. |
| Vamshi Krishna | Implement clear skin vs rash suppression logic, handle non-skin detection, prevent incorrect severity display, and apply priority logic (urgent > suppression > disease). | Clear skin shows "Uncertain"; non-skin prompts retake; no false severity shown; priority logic validated. |
| Viswas Setty | Implement doctor assignment from chat (button, backend trigger, case status update), and develop admin insights dashboard (counts, workload, case activity). | Doctor assignment updates case status; visible in chat; dashboard displays correct metrics and updates dynamically. |

---

## 5. Verification & Demonstration Plan

- AI chat restricts responses to skin-related queries only.
- Gemini API correctly analyzes and classifies uploaded images.
- Disease reasoning, severity, and confidence are displayed accurately.
- Clear skin images do not produce false disease outputs.
- Non-skin images trigger retake prompts.
- Doctor assignment can be initiated from chat and updates case status correctly.
- Admin dashboard displays:
  - Total patients, doctors, and cases  
  - Assigned vs unassigned cases  
  - Cases requiring review  
  - Doctor workload summary  
  - Recent case activity  
- All features tested with multiple scenarios and edge cases.

---

## 6. Deliverables

- AI chat automation using Groq API with restricted domain responses  
- Gemini Vision-based image analysis with structured outputs  
- Clear skin suppression logic to avoid false diagnoses  
- Doctor assignment workflow integrated within chat  
- Admin dashboard with actionable insights  
- Consistent backend storage of AI/ML responses with metadata  