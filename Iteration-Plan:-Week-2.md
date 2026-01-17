## 1. Incomplete Tasks from Previous Iteration

| Task | Reason Not Completed |
|----|----|
| Role-based middleware | Dependency on finalized JWT utilities |
| Refresh token rotation | Pending DB schema decision |

---

## 2. Tasks Moved to Current Iteration

- Complete RBAC middleware after JWT utilities are finalized
- Implement refresh token storage and revocation logic

---

## 3. Task Assignments (Current Iteration)

| Student | Task | Verification |
|------|------|-------------|
| Himaja Kaishetty | Implement auth routes (register, login, me) | Postman demo + DB records |
| Tharun Guda | RBAC middleware (PATIENT/DOCTOR) | Access denied tests |
| Viswas Setty | Postman collection + negative tests | Collection shared on wiki |
| vamshi Krishna | JWT lifecycle + refresh token logic | Token expiry + rotation demo |

---

## 4. Verification & Demonstration Plan

- Live API demo using Postman
- Screenshots of successful & failed requests
- Database evidence of hashed passwords and token storage
- Wiki documentation updated with results