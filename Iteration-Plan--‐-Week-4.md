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

## 3. Task Assignments – Current Iteration

| Student Name | Task | Verification |
|--------------|------|--------------|
| **Himaja Kaishetty** | - Develop patient dashboard interface<br>- Implement create case functionality in the UI<br>- Design create case form based on backend API requirements | - Case created successfully<br>- Invalid payload rejected (400)<br>- DB record verified |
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

---

## 5. Deliverables

- Fully functional Case Management CRUD APIs
- Zod validation schemas for create and update flows
- RBAC enforced across all Case APIs
- Postman collection with positive and negative test cases

---
