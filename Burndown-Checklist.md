# EdgeCare – Burndown Checklist (Unit Testing Only)
 
---
 
##  Completed (Completely tested and working)
 
| Requirement | Test Case Description | Test Type | Test Source |
|---|---|---|---|
| Allow updating of Patient Profiles | Validates profile updates, enforces authorization, and persists correct fields | Unit Testing | TC 1.1 https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
| Acknowledge Successful Submissions | Returns valid case ID and correct processing state after submission | Unit Testing | TC 2.1 https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
| Preserve Recent Results | Retrieves recent analyzed results in correct order with normalized output | Unit Testing | TC 3.1 https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
| Maintain Session Security | Validates hashed passwords, tokens, and enforces role-based access | Unit Testing | TC 4.1 https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
| Dynamically adapt questionnaires | Generates correct follow-up questions based on prior answers | Unit Testing | TC 5.1 https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
| Provide Personalized Health Reports | Builds normalized patient report from AI output | Unit Testing | TC 6.1  https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
| Enable Selective Data Exports | Exports only permitted fields with validation | Unit Testing | TC 7.1 
https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
| Display patient history in the doctor portal | Retrieves patient case history with correct authorization and filtering | Unit Testing | TC 8.1 
https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
 
---
 
##  Completed (Has tests but needs more tests or fixes)
 
| Requirement | Test Case Description | Test Type | Test Source |
|---|---|---|---|
| Allow editing within the doctor portal | Needs more coverage for audit logs, repeated edits, and edge cases | Unit Testing | TC 9.1 
https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
| Provide Access to Emergency Contacts | Needs UI + integration test | Unit Testing | TC 10.1 
https://github.com/ViswasS/GDP_Group_02/blob/main/EdgecareTestcasesupdated.xlsx |
 
---
 
##  Completed (Untestable)
 
| Requirement | Test Case Description | Reason |
|---|---|---|
| None | — | — |
 
---
 
##  Completed (Untested)
 
| Requirement | Reason |
|---|---|
| Provide Web Applications | Requires integration and frontend validation |
| Take Advantage of Edge AI | Depends on end-to-end AI pipeline integration |
| Show Triage Results Within 30 Seconds | Performance requirement requiring load testing |
| Support Regional Skin Condition Customization | Need to perform UI test |
 
---
 
## Uncompleted
 
| Requirement | Test Case Description |
|---|---|
| — | — |