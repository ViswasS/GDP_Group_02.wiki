# Iteration Plan – Week 5

---

## 1. Status of Previous Iteration
All tasks planned for the previous Iteration were completed and verified.

### Completed Tasks
- Implemented Case Create, View, Update, and Delete (CRUD) APIs  
- Verified Role-Based Access Control (RBAC) for Patient, Doctor, and Admin roles  
- Added and tested Zod-based request validation for backend APIs  
- Completed Postman collection with positive and negative test cases  
- Developed Patient Dashboard with Create Case UI and backend API integration  
- Implemented complete Authentication UI flows:
  - Login with role-based redirection  
  - User Registration  
  - Forgot Password and Reset Password  

* No pending or incomplete tasks remain from Iteration 4.

---

## 2. Tasks Moved from Previous Iteration
**None.**  
All Iteration 4 tasks were completed within the planned timeline and validated through UI demos, API inspection, RBAC checks, and end-to-end testing.

---

## 3. Tasks Moved to Current Iteration
**None.**  
Iteration 5 focuses on **real-time communication, profile enhancements, integration stability, and UX robustness**.

---

## 4. Task Assignments – Current Iteration (Week 5)

| Student Name | Task | Verification |
|-------------|------|--------------|
| **Himaja Kaishetty** | - Develop backend real-time chat system using Socket.IO<br>- Implement secure socket authentication<br>- Manage chat rooms based on case or doctor–patient mapping<br>- Implement message persistence | - Doctor and patient can connect to chat only after authentication<br>- Messages are delivered in real time between doctor and patient<br>- Unauthorized users cannot access chat rooms |
| **Tharun Guda** | - Design and implement patient-side chat interface in the patient web portal<br>- Integrate Socket.IO with backend APIs<br>- Handle real-time messaging, chat UI, and basic states (loading, reconnect) | - Patient can send and receive messages in real time<br>- Messages display with correct alignment and timestamps<br>- Chat remains functional after refresh or reconnect |
| **Vamshi Krishna** | - Develop doctor-side chat interface in the doctor web portal<br>- Integrate Socket.IO and backend chat APIs<br>- Enable case-based chat switching for doctors | - Doctor can open chat for an assigned case<br>- Messages are delivered instantly to the patient<br>- Switching between cases loads the correct conversation<br>- Chat UI reflects correct sender role and message order |
| **Viswas Setty** | - Develop patient profile page in the patient web portal<br>- Integrate profile view and update APIs<br>- Add form validation and protected access | - Patient profile details load correctly from backend<br>- Profile updates persist after refresh<br>- Invalid inputs show clear validation errors |

---

## 5. Verification & Demonstration Plan

### Real-Time Chat Demonstration
- Patient and Doctor login and establish authenticated socket connection  
- Live message exchange shown in real time  
- Unauthorized access attempts blocked  

### UI & Integration Validation
- Chat messages rendered with timestamps and sender alignment  
- Case-based chat switching for doctors demonstrated  
- Network activity inspected to verify Socket.IO and API calls  

### Authentication & Authorization
- Socket connections are allowed only for authenticated users  
- Role-based restrictions enforced on chat access  

### End-to-End Workflow
- Patient creates case  
- Admin assigns doctor  
- Doctor and Patient communicate via real-time chat for the assigned case  

---

## 6. Deliverables
- Secure backend real-time chat system with Socket.IO and message persistence  
- Patient-side chat UI with real-time messaging and reconnect support  
- Doctor-side chat UI with case-based conversation handling  
- Patient Profile page with view and update functionality  
- Frontend and backend enforcement of authentication and RBAC for chat  
- Fully integrated end-to-end workflow including real-time communication  
