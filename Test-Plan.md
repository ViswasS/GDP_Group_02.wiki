## Test Plan

## 1. Purpose of the Document
This document outlines the testing strategy for the EdgeCare-Triage application (Web and Mobile).

### Goals
- Validate core features for Patients and Doctors  
- Ensure cross-platform functionality  
- Verify AI triage, emergency detection, and chat workflows  
- Test end-to-end interactions between Patients and Doctors  

---

## Current Testing Scope
- All testing is manual  
- Covers:
  - Functional testing  
  - UI testing  
  - Integration testing  
  - Security validation  
  - Cross-platform testing  

---

##  Future Plans
- Automation using:
  - Selenium  
  - Jest  
  - Testify  

---

##  Constraints
- AI medical accuracy is functionally tested (not clinically validated)  
- Focus:
  - Unit testing  
  - Integration testing  
  - Real-time data validation  

---

##  Platform Coverage
- **Web:** Chrome, Edge, Safari  
- **Mobile:** Android / iOS  

---

## 2.  Features to be Tested

| Feature | Description | Requirements | Test Cases |
|--------|------------|-------------|-----------|
| User Authentication (Patient) | Signup, login, logout | FR 1.1–1.3 | TC_01–TC_05 |
| User Authentication (Doctor) | Signup, login, logout | FR D1–D3 | TC_18–TC_22 |
| User Profile | View/update profile | FR 1.4 | TC_04, TC_21 |
| Case Management | Create, submit, view | FR 2.1–2.4 | TC_06–TC_13 |
| Case Form | Input + image upload | FR 2.2 | TC_06, TC_11 |
| AI Triage | AI analysis | FR 3.1 | TC_06 |
| Emergency Detection | AI vs User | FR 3.2 | TC_09, TC_10 |
| Chat System | Chat with AI/Doctor | FR 4.1, 4.2 | TC_14, TC_15, TC_25, TC_28 |
| Doctor Case Handling | View/respond | FR D4–D6 | TC_23–TC_27 |
| Cross-Platform Sync | Data sync | FR 5.1 | TC_16, TC_17, TC_28 |

---

## 3.  Features Not to be Tested

| Feature | Description | Reason |
|--------|------------|--------|
| AI Medical Accuracy | Clinical correctness | Needs medical validation |
| UI/UX Design | Visual design | Subjective |
| Performance/Load | Stress testing | Needs tools |

---

## 4.  Testing Approach

### Functional Testing
- Patient Flow:  
  `Login → Create Case → AI → Chat → Doctor`

- Doctor Flow:  
  `Login → View Cases → Chat → Update Status`

---

### UI Testing
- Forms, buttons, navigation  
- Error messages  

---

### Integration Testing
- Patient ↔ AI ↔ Doctor  

---

### Exploratory Testing
- Edge cases  
- Invalid inputs  

---

### Tools
- Browsers (Chrome, Edge, Safari)  
- Mobile emulators/devices  
- Excel (tracking)  
- Postman (optional)  

---

## 5.  Test Deliverables
- Manual test cases  
- Execution results  
- Pass/Fail report  

---

## 6.  Test Cases

###  Patient Authentication

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_01 | Valid Login | Dashboard displayed | Done |
| TC_02 | Invalid Password | Error shown | Done |
| TC_03 | Signup | Account created | Done |
| TC_04 | Update Profile | Info updated | Done |
| TC_05 | Logout | Redirect to login | Done |

---

###  Case & AI

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_06 | Create Case | AI output shown | Done |
| TC_07 | Missing Fields | Validation errors | Done |
| TC_08 | Optional Fields | Case processed | Done |
| TC_09 | Emergency (User) | Case flagged | Done |
| TC_10 | Emergency (AI) | AI flags case | Done |
| TC_11 | Upload Image | No crash | Done |
| TC_12 | View Cases | Cases listed | Done |
| TC_13 | Sorting | Correct order | Done |

---

###  Chat & Sync

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_14 | Chat with AI | AI responds | Done |
| TC_15 | Redirect to Doctor | Chat switches | Done |
| TC_16 | Case Sync | Visible across devices | Done |
| TC_17 | Chat Sync | Messages synced | Done |

---

###  Doctor Workflow

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_18 | Login | Dashboard | Done |
| TC_19 | Invalid Login | Error | Done |
| TC_20 | Signup | Account created | Done |
| TC_21 | Update Profile | Updated | Done |
| TC_22 | Logout | Redirect | Done |
| TC_23 | View Cases | Cases displayed | Done |
| TC_24 | Open Case | Details shown | Done |
| TC_25 | Chat | Messages sent | Done |
| TC_26 | Update Status | Status updated | Done |
| TC_27 | Multiple Cases | Accessible | Done |
| TC_28 | Sync | Synced | Done |

---

###  Edge Cases

| TC_ID | Description | Expected Result | Status |
|------|------------|----------------|--------|
| TC_29 | Navigation | Tabs work | Done |
| TC_30 | Invalid Data | Errors shown | Not Done |
| TC_31 | Empty Chat | Cannot send | Not Done |
| TC_32 | Slow Network | Handles gracefully | Not Done |
| TC_33 | Resize UI | Layout adjusts | Not Done |
| TC_34 | Delete Case | Removed | Not Done |
| TC_35 | Unauthorized Access | Access denied | Not Done |

---

## 7.  Pass/Fail Criteria

### Functional
- Pass: Expected output matches  
- Fail: Incorrect/missing  

### UI
- Pass: Proper behavior  
- Fail: Broken UI  

### Integration
- Pass: End-to-end works  
- Fail: Flow breaks  

### AI & Chat
- Pass: Responses correct  
- Fail: No/incorrect response  

### Cross-Platform
- Pass: Data consistent  
- Fail: Mismatch/errors  