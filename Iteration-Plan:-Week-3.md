# Iteration Plan – Week 3

## 1. Status of Previous Iteration

All tasks from the previous iteration have been **successfully completed**.

### Completed Tasks
- Authentication routes (register, login)
- JWT lifecycle with refresh token rotation
- Role-Based Access Control (RBAC) middleware
- Postman collections with positive and negative test cases

### Verification
- Live API demonstrations using Postman
- Database verification for hashed passwords and refresh token storage
- Wiki documentation updated with results

---

## 2. Tasks Moved from Previous Iteration

**None.**  
All tasks from the previous iteration were completed and verified successfully.

---

## 3. Task Assignments – Current Iteration

| Student Name | Task | Verification |
|--------------|------|--------------|
| **Himaja Kaishetty** | - Implement Create Case API<br>- Integrate Case DB model<br>- Add Zod schema validation for Create Case | - Case created successfully<br>- Invalid payload rejected (400)<br>- DB record verified |
| **Tharun Guda** | - Implement View Case APIs (get by ID, list cases by role)<br>- Implement Delete Case API<br>- Enforce RBAC (Patient / Doctor / Admin) on view and delete | - Authorized users can view/delete<br>- Unauthorized role denied (403)<br>- Deleted case not retrievable |
| **Vamshi Krishna** | - Implement Edit/Update Case API<br>- Add Zod schema for Update Case<br>- Handle partial updates safely | - Case updated correctly<br>- Invalid fields rejected<br>- DB update verified |
| **Viswas Setty** | - Create Postman collection for Case APIs<br>- Add positive & negative test cases (RBAC + validation)<br>- Validate create, view, edit, delete flows | - Postman runner executed<br>- Collection linked on wiki |

---

## 4. Verification & Demonstration Plan

Task completion will be demonstrated using the following methods:

- Live API demonstrations using Postman
- Validation of correct HTTP status codes (200, 201, 400, 403, 404)
- Database verification of create, update, and delete operations
- Successful execution of Postman collection tests
- Wiki documentation updated with results and links

---

## 5. Deliverables

- Fully functional Case Management CRUD APIs
- Zod validation schemas for create and update flows
- RBAC enforced across all Case APIs
- Postman collection with positive and negative test cases
- Updated wiki documentation

---
