# Iteration Plan – Week 6

## 1. Status of Previous Iteration  
All tasks planned for the previous Iteration were completed and verified.

### Completed Tasks  
- Developed backend real-time chat system using Socket.IO with secure authentication and message persistence  
- Implemented patient-side chat interface with real-time messaging and reconnect handling  
- Implemented doctor-side chat interface with case-based conversation switching  
- Developed patient profile page with view and update functionality  
- Verified authentication and RBAC enforcement for real-time chat access  
- Completed end-to-end workflow: case creation → doctor assignment → doctor–patient real-time chat  

No pending or incomplete tasks remain from Iteration 5.

---

## 2. Tasks Moved from Previous Iteration  
None.  
All Iteration 5 tasks were completed within the planned timeline and validated through UI demonstrations, socket connection inspection, RBAC checks, and end-to-end testing.

---

## 3. Tasks Moved to Current Iteration  
None.  
Iteration 6 focuses on Android mobile application setup and core authentication flows.

---

## 4. Task Assignments – Current Iteration (Week 6)

| Student Name | Task | Verification |
|-------------|------|-------------|
| **Himaja Kaishetty** | Set up Android Studio project structure and core configuration, including Gradle build files, dependencies, package structure, themes, basic networking setup (base URL/constants), and AndroidManifest configuration for required permissions and launch activities. | Project builds successfully without errors; dependencies sync correctly; AndroidManifest contains correct permissions and launcher activity; app runs on emulator/physical device with clean launch. |
| **Tharun Guda** | Implement the patient login screen UI and develop the Login Activity with validation, API integration, loading/error handling, token/session storage, and successful navigation to the dashboard. | Login screen renders correctly with validations; correct credentials log in and navigate to dashboard; wrong credentials show clear error messages; session/token stored and reused properly. |
| **Vamshi Krishna** | Develop the patient registration screen UI and Registration Activity with validations, API integration, error handling, and role-safe patient registration flow, including navigation back to login after success. | Registration screen renders with validation errors; successful registration creates a patient user via API; duplicate/invalid inputs show backend errors; after success user can log in with new account. |
| **Viswas Setty** | Implement the forgot password and reset password flow (layouts + activities) and develop the dashboard layout with bottom navigation using fragments, including fragment container setup, navigation logic, and protected entry after login. | Forgot/reset password works end-to-end; reset password succeeds and user can log in with new password; dashboard loads after login with bottom navigation; logout/session clearing blocks dashboard access. |

---

## 5. Verification & Demonstration Plan  

### Android App Setup Validation  
- Android project builds and runs on emulator/device  
- Gradle dependencies and configuration verified  
- AndroidManifest permissions and launcher activity validated  

### Authentication Flow Demonstration  
- Patient registration → login → dashboard navigation  
- Forgot password → reset password → login with new password  
- Invalid login and registration cases handled correctly  

### Session & Navigation Validation  
- Token/session persists after login  
- Dashboard accessible only when authenticated  
- Logout clears session and prevents dashboard access  

### UI & Integration Checks  
- All authentication screens render correctly on device  
- API requests verified via network inspection/logs  
- Navigation between login, registration, and dashboard confirmed  

---

## 6. Deliverables  
- Configured Android project with Gradle, dependencies, themes, and manifest  
- Patient Login screen with API integration and session handling  
- Patient Registration screen with validation and backend integration  
- Forgot Password and Reset Password flows  
- Dashboard layout with bottom navigation and protected access  
- End-to-end mobile authentication workflow connected to backend APIs  
