# Iteration Plan – Week 7

## 1. Status of Previous Iteration

All tasks planned for Iteration 6 were completed and verified.

### Completed Tasks

- Configured Android Studio project with Gradle build files, dependencies, themes, and AndroidManifest setup  
- Implemented Patient Login screen with API integration, validation, loading/error handling, and session storage  
- Developed Patient Registration screen with backend integration and role-safe patient creation  
- Implemented Forgot Password and Reset Password flows  
- Implemented protected Dashboard entry with bottom navigation structure  

No pending or incomplete tasks remain from Iteration 6.

---

## 2. Tasks Moved from Previous Iteration

None.  
All Iteration 6 tasks were completed within the planned timeline and validated through emulator testing, API log inspection, authentication verification, and navigation testing.

---

## 3. Tasks Moved to Current Iteration

None.  
Iteration 7 focuses on completing the core application shell, full case management functionality, and production-ready chat UI foundation.

---

## 4. Task Assignments – Current Iteration (Week 7)

| Student Name | Task | Verification |
|--------------|------|--------------|
| Himaja Kaishetty | **Core Application Shell**<br>• Finalize App Theme (colors, typography, consistent toolbar styling)<br>• Implement Dashboard Activity<br>• Setup BottomNavigationView + Fragment container<br>• Handle navigation stack correctly (Dashboard → Case → Chat → Back)<br>• Provide shared UI styles/components<br><br>**Chat Notifications**<br>• Notification channel setup<br>• Runtime permission handling (Android 13+) | Bottom navigation switches tabs correctly without fragment duplication<br>Back navigation behaves properly<br>UI consistent across all screens<br>Notification opens correct chat screen |
| Vamshi Krishna | **Full Cases Flow**<br>• Case List (RecyclerView + Adapter)<br>• Empty/loading/error states<br>• Case Details screen<br>• Proper API model mapping<br>• Clean UI (status chips, formatted dates, doctor name) | Case list renders properly<br>Empty state shown if no cases<br>Clicking case opens correct details<br>Back navigation works correctly |
| Viswas Setty | **Create Case Flow**<br>• Create Case screen with validation<br>• API integration (POST case)<br>• Loading/error states<br>• Refresh case list on success<br>• Maintain navigation flow | Validation blocks invalid input<br>Created case appears immediately<br>Errors handled clearly |
| Tharun Guda | **Chat Functionality**<br>• Chat Activity/Fragment<br>• RecyclerView + Chat Adapter (doctor/patient view types)<br>• ChatMessage model<br>• Send/receive UI logic<br>• Scroll-to-bottom behavior<br>• Timestamp formatting<br>• Unread badge handling | Messages aligned correctly<br>Sending message updates UI immediately<br>Unread badge clears when chat opened |

---

## 5. Verification & Demonstration Plan

### Core App Shell Validation
- Dashboard renders with BottomNavigationView  
- Fragment switching without duplication  
- Back navigation behaves correctly  
- Shared UI styles consistent  

### Cases Flow Demonstration
- Case list displays backend data  
- Empty/loading/error states shown properly  
- Case Details opens correctly  
- Back navigation returns properly  

### Create Case Flow Validation
- Validation prevents invalid submission  
- Successful POST creates case  
- Case list refreshes automatically  
- Navigation flow maintained  

### Chat UI Validation
- Messages render correctly (doctor/patient alignment)  
- Scroll-to-bottom works after sending  
- Timestamp formatting consistent  
- Unread indicator clears on open  

### Notification Validation
- Notification channel created properly  
- Runtime permission handled (Android 13+)  
- Clicking notification opens correct chat  

---

## 6. Deliverables

- Finalized application theme with consistent UI styling  
- Dashboard Activity with BottomNavigationView and fragment architecture  
- Fully functional Case List and Case Details flow  
- Create Case screen with backend integration  
- Production-ready Chat UI foundation (RecyclerView-based)  
- Notification channel and runtime permission implementation  
- Clean navigation stack and protected dashboard access  
- End-to-end mobile case and chat workflow connected to backend APIs  