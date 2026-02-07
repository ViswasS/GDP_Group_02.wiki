**1.Who Was Present**

* Viswas Setty
* Himaja Kaishetty
* Vamshi Krishna Balupari
* Tharun Guda
* Professor Mark Chai

***
**2. Meeting Agenda**
* Review progress on frontend development across Patient, Doctor, and Admin roles.
* Discuss authentication UI flows and role-based navigation.
* Validate end-to-end case workflow implementation.
* Clarify expectations for UI validation, error handling, and RBAC enforcement.

***
**3. Specific Questions Asked (and By Whom)**
| Asked By | Question |
|--------|----------|
| Professor Mark Chai | What core UI features are complete for Patient, Doctor, and Admin roles? |
| Professor Mark Chai | How is role-based access control enforced on the frontend? |
| Professor Mark Chai | How are authentication flows (login, logout, password reset) handled in the UI? |
| Professor Mark Chai | How are validation errors and API failures shown to the user? |

## 4. Specific Answers Given (and By Whom)
| Answered By | Response |
|------------|----------|
| Himaja Kaishetty | Patient dashboard is complete with Create Case form, validations, API integration, and case list updates after creation. |
| Tharun Guda | Complete authentication UI is implemented including Login, Registration, Forgot/Reset Password, Logout, and role-based redirection with protected routes. |
| Viswas Setty | Doctor dashboard displays assigned cases, case details view, profile page, and profile update functionality with validations. |
| Vamshi Krishna Balupari | Admin dashboard allows viewing all cases, assigning doctors, and blocks unauthorized roles with clear error messages. |

## 5. Action Items (What Will Be Shown to the Client Next)
- Live UI demo of Patient Dashboard with Create Case flow and validations  
- Demonstration of Authentication UI flows  
  - Login with role-based redirection  
  - Registration  
  - Forgot & Reset Password  
  - View all cases  
  - Assign doctor to a case  
  - Unauthorized access denial  
  - Case details view  
- End-to-end workflow demo:  
  - Patient creates case → Admin assigns doctor → Doctor views and updates case 
---
## 6. Next Meeting
- **Timeline:** Within the next week  