# Iteration Plan – Week 4

## 1. Status of Previous Iteration

All tasks from the previous iteration have been **successfully completed**.

### Completed Tasks
All tasks from the previous iteration were completed successfully.
- 	Case Create, View, Update, and Delete APIs were implemented
- 	RBAC enforcement was verified
- 	Zod validation was added and tested
- 	Postman collection with positive and negative test cases was completed

No tasks were carried forward from the previous iteration.

---

## 2. Tasks Moved from Previous Iteration

**None.**  
All planned tasks were completed within the iteration timeline, verified through API testing, database validation, RBAC checks, and Postman test execution.

---

## 3. Tasks Moved to Current Iteration

None. Since all tasks were completed, this iteration focuses on enhancements, testing depth, documentation, and integration readiness.

---
## 4. Task Assignments – Current Iteration

| Student Name | Task | Verification |
|--------------|------|--------------|
| **Himaja Kaishetty** | - Develop patient dashboard interface<br>- Implement create case functionality in the UI<br>- Design create case form based on backend API requirements<br>-Integrate create case API and handle success and error responses | - Patient can create a case successfully<br>- Invalid inputs show validation errors <br>-After create, case appears in patient case list / dashboard |
| **Tharun Guda** | - Implement login user interface with validation and error handling<br>-Implement registration user interface<br>- Develop forgot password and reset password flow<br>- Add logout functionality with proper session clearing| - Login works with correct role-based redirection<br>- Registration creates user successfully<br>-Forgot and reset password flow works correctly<br>- Logout clears session and blocks protected routes |
| **Vamshi Krishna** | -Develop admin dashboard to view all cases<br>-Implement user interface to assign a case to a doctor<br>- Integrate backend APIs for viewing cases and assigning doctors<br>-Enforce role-based access handling on the frontend | -Admin can view all cases<br>- Admin can assign a doctor and assignment persists<br>- Unauthorized roles blocked from admin actions with proper error message |
| **Viswas Setty** | - Develop doctor dashboard to view assigned cases<br>- Implement case details view for doctors<br>- Develop doctor profile page<br>-  Integrate profile update functionality with backend APIs | -Doctor can view assigned cases and open case details<br>- Profile data loads correctly and updates are saved<br>- Validation errors are displayed clearly in the UI |

---

## 5. Verification & Demonstration Plan

Each task will be demonstrated using the following methods:

### UI Demonstration
- Live walkthrough of Patient, Doctor, and Admin dashboards  
- Role-based navigation and access control shown  

### API Integration Validation
- Network requests inspected using browser developer tools  
- Successful and failed API responses handled correctly in the UI  

### Authentication & Authorization
- Login and logout flows demonstrated  
- Protected routes blocked after logout  
- Unauthorized roles prevented from restricted actions  

### End-to-End Flow
- Patient creates a case → Admin assigns doctor → Doctor views and updates case  
- All state changes reflected correctly in the UI  


---

## 6. Deliverables

- Fully functional Patient Dashboard with Create Case form and backend API integration  
- Complete Authentication UI flow (Login, Registration, Forgot Password, Reset Password, Logout) with role-based redirection  
- Admin Dashboard to view all cases and assign cases to doctors with frontend RBAC enforcement  
- Doctor Dashboard to view assigned cases, access case details, and manage profile information  
- Frontend role-based access control and protected routes with proper error handling  
- Successful end-to-end case workflow: Patient creates case → Admin assigns doctor → Doctor views and updates case  


---
