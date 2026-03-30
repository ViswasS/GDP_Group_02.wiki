# Test Plan  
**Group #2**  
**Project Title:** EdgeCare-Triage  
**Team Members:** Himaja Kaishetty, Vamshi Krishna Balupari, Tharun Guda, Viswas Setty  
**Date:** 03/22/2026   

---

## 1. Purpose of the Document

This document outlines the testing strategy for the EdgeCare-Triage application (Web and Mobile). Its goal is to validate functionality, usability, AI predictions, chat interactions, and real-time data synchronization for both patients and doctors. :contentReference[oaicite:0]{index=0}  

### Current Testing Scope
- All testing described in this plan will be performed manually.  
- Manual testing will cover functional flows, UI, integration, security, and cross-platform validation.  

### Future Plans
- Automation testing will be implemented later to:
  - Speed up regression testing  
  - Improve coverage  
  - Ensure consistent quality  

### Summary of Goals
- Validate core features for both Patients and Doctors  
- Ensure cross-platform functionality (Web + Mobile)  
- Verify AI triage, emergency detection, and chat workflows  
- Test end-to-end interactions between Patients and Doctors  

### Constraints
- Focus on:
  - Unit testing  
  - Integration testing  
  - Real-time data validation  
- AI medical accuracy is **functionally tested only**, not clinically validated  

### Platform Coverage
- **Web:** Chrome / Edge / Safari  
- **Mobile:** Android / iOS (Emulators or real devices)  

---

## 2. Features to be Tested

| Feature | Description | Requirements | Test Cases |
|--------|------------|-------------|------------|
| User Authentication (Patient) | Signup, login, logout | FR 1.1 – 1.3 | TC_01, TC_02, TC_03, TC_05 |
| User Authentication (Doctor) | Signup, login, logout | FR D1 – D3 | TC_18, TC_19, TC_20, TC_22 |
| User Profile | View/update profile | FR 1.4 | TC_04, TC_21 |
| Case Management (Patient) | Create, submit, view cases | FR 2.1 – 2.4 | TC_06, TC_07, TC_08, TC_12, TC_13 |
| Case Form | Input details, upload image | FR 2.2 | TC_06, TC_11 |
| AI Triage | AI analyzes case | FR 3.1 | TC_06 |
| Emergency Detection | User-marked vs AI-predicted | FR 3.2 | TC_09, TC_10 |
| Chat System | Chat with AI / Doctor | FR 4.1, 4.2 | TC_14, TC_15, TC_25, TC_28 |
| Doctor Case Handling | View & respond to cases | FR D4 – D6 | TC_23, TC_24, TC_26, TC_27 |
| Cross-Platform Sync | Data consistency | FR 5.1 | TC_16, TC_17, TC_28 |

---

## 3. Features Not to be Tested

| Feature | Description | Rationale |
|--------|------------|-----------|
| AI Medical Accuracy | Clinical correctness | Requires certified medical experts |
| UI/UX Design | Visual layout | Subjective evaluation |
| Performance/Load | Scalability | Needs dedicated tools |

---

## 4. Approach / Methods (Manual Testing)

### i) Functional Testing
- Patient Flow:
  - Login → Create Case → AI Output → Chat → Doctor  
- Doctor Flow:
  - Login → View Cases → Chat → Update Status  

### ii) UI Testing
- Verify:
  - Buttons  
  - Forms  
  - Navigation  
  - Error messages  

### iii) Integration Testing
- Validate:
  - Patient ↔ AI ↔ Doctor workflows  

### iv) Exploratory Testing
- Test:
  - Edge cases  
  - Invalid inputs  

### v) Future Automation
- Tools:
  - Selenium  
  - Jest  
  - Testify  

### Tools Used
- Browsers: Chrome, Edge, Safari  
- Mobile: Android/iOS devices/emulators  
- Excel: Test case tracking  
- Postman: API validation  

---

## 5. Test Deliverables

- Manual test cases with scenarios and expected outcomes  
- Execution results documentation  
- Pass/Fail reports  
- Foundation for future automation  

---

## 6. Test Case Template

| TC_ID | Description | Steps | Expected Result | Platform | Test Type | Status |
|------|------------|-------|----------------|----------|-----------|--------|

---

## 7. Test Cases

### 7a) Patient Workflow

#### Authentication Tests

| TC_ID | Description | Steps | Expected Result | Platform | Type | Status |
|------|------------|-------|----------------|----------|------|--------|
| TC_01 | Valid Login | Enter valid credentials | Dashboard displayed | Web/Mobile | Functional | Done |
| TC_02 | Invalid Password | Enter wrong password | Error message | Web/Mobile | Functional | Done |
| TC_03 | Signup | Submit signup form | Account created | Web/Mobile | Functional | Done |
| TC_04 | Update Profile | Edit & save | Updated info | Web/Mobile | UI | Done |
| TC_05 | Logout | Click logout | Redirect to login | Web/Mobile | Functional | Done |

---

#### Case Management & AI Tests

| TC_ID | Description | Steps | Expected Result | Platform | Type | Status |
|------|------------|-------|----------------|----------|------|--------|
| TC_06 | Create Case | Submit form + image | AI output shown | Web/Mobile | Functional | Done |
| TC_07 | Missing Fields | Submit empty form | Validation errors | Web/Mobile | UI | Done |
| TC_08 | Optional Fields | Leave optional empty | Case processed | Web/Mobile | Functional | Done |
| TC_09 | Emergency Detection | Mark emergency | Case flagged | Web/Mobile | Functional | Done |
| TC_10 | AI Emergency | No mark | AI flags emergency | Web/Mobile | Integration | Done |
| TC_11 | Upload Image | Large image | No crash | Web/Mobile | UI | Done |
| TC_12 | View Cases | Open tab | Cases listed | Web/Mobile | Functional | Done |
| TC_13 | Sorting | Sort by date | Correct order | Web/Mobile | UI | Done |

---

#### Chat & Sync Tests

| TC_ID | Description | Steps | Expected Result | Platform | Type | Status |
|------|------------|-------|----------------|----------|------|--------|
| TC_14 | Chat with AI | Send message | AI responds | Web/Mobile | Integration | Done |
| TC_15 | Chat to Doctor | Switch chat | Doctor chat active | Web/Mobile | Integration | Done |
| TC_16 | Case Sync | Mobile → Web | Case visible | Web+Mobile | Cross-Platform | Done |
| TC_17 | Chat Sync | Web → Mobile | Messages synced | Web+Mobile | Cross-Platform | Done |

---

### 7b) Doctor Workflow

#### Authentication Tests

| TC_ID | Description | Steps | Expected Result | Platform | Type | Status |
|------|------------|-------|----------------|----------|------|--------|
| TC_18 | Valid Login | Enter credentials | Dashboard | Web/Mobile | Functional | Done |
| TC_19 | Invalid Password | Wrong password | Error message | Web/Mobile | Functional | Done |
| TC_20 | Signup | Submit form | Account created | Web/Mobile | Functional | Done |
| TC_21 | Update Profile | Edit profile | Updated | Web/Mobile | UI | Done |
| TC_22 | Logout | Click logout | Redirect | Web/Mobile | Functional | Done |

---

#### Case Handling Tests

| TC_ID | Description | Steps | Expected Result | Platform | Type | Status |
|------|------------|-------|----------------|----------|------|--------|
| TC_23 | View Cases | Open dashboard | Cases listed | Web/Mobile | Functional | Done |
| TC_24 | Case Details | Open case | Full details | Web/Mobile | Functional | Done |
| TC_25 | Chat | Send message | Messages sent | Web/Mobile | Integration | Done |
| TC_26 | Update Status | Mark resolved | Status updated | Web/Mobile | Functional | Done |
| TC_27 | Multiple Cases | Open multiple | Accessible | Web/Mobile | Functional | Done |
| TC_28 | Chat Sync | Mobile → Web | Synced | Web+Mobile | Cross-Platform | Done |

---

### Edge Case Tests

| TC_ID | Description | Steps | Expected Result | Platform | Type | Status |
|------|------------|-------|----------------|----------|------|--------|
| TC_29 | Navigation | Switch tabs | Works correctly | Web/Mobile | UI | Done |
| TC_30 | Invalid Data | Wrong input | Error shown | Web/Mobile | UI | Done |
| TC_31 | Empty Chat | Send empty | Error | Web/Mobile | UI | Done |
| TC_32 | Slow Network | Simulate lag | Stable behavior | Web/Mobile | Integration | Done |
| TC_33 | Resize | Rotate/resize | Layout adjusts | Web/Mobile | UI | Done |
| TC_34 | Delete Case | Delete case | Removed | Web/Mobile | Functional | Done |
| TC_35 | Unauthorized | Doctor access | Denied | Web/Mobile | Security | Done |

---

## 8. Pass/Fail Criteria

### Functional Testing
- Pass: Expected = Actual  
- Fail: Incorrect/missing functionality  

### UI Testing
- Pass: UI behaves correctly  
- Fail: Broken elements  

### Integration Testing
- Pass: End-to-end works  
- Fail: Flow breaks  

### AI & Chat Testing
- Pass: Proper responses  
- Fail: No response/errors  

### Cross-Platform Testing
- Pass: Data consistent  
- Fail: Missing/mismatched data  

---