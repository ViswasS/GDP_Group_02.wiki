<html>
<body>
<!--StartFragment--><h2 data-start="360" data-end="394">Status of Previous Iteration</h2>
<p data-start="396" data-end="462">All tasks from the previous iteration were completed successfully.</p>
<ul data-start="464" data-end="676">
<li data-start="464" data-end="527">
<p data-start="466" data-end="527">Case Create, View, Update, and Delete APIs were implemented</p>
</li>
<li data-start="528" data-end="561">
<p data-start="530" data-end="561">RBAC enforcement was verified</p>
</li>
<li data-start="562" data-end="601">
<p data-start="564" data-end="601">Zod validation was added and tested</p>
</li>
<li data-start="602" data-end="676">
<p data-start="604" data-end="676">Postman collection with positive and negative test cases was completed</p>
</li>
</ul>
<p data-start="678" data-end="740"><strong data-start="678" data-end="740">No tasks were carried forward from the previous iteration.</strong></p>
<hr data-start="742" data-end="745">
<h2 data-start="747" data-end="793">2. Incomplete Tasks from Previous Iteration</h2>
<p data-start="795" data-end="803"><strong data-start="795" data-end="803">None</strong></p>
<p data-start="805" data-end="974"><strong data-start="805" data-end="816">Reason:</strong><br data-start="816" data-end="819">
All planned tasks were completed within the iteration timeline, verified through API testing, database validation, RBAC checks, and Postman test execution.</p>
<hr data-start="976" data-end="979">
<h2 data-start="981" data-end="1019">3. Tasks Moved to Current Iteration</h2>
<p data-start="1021" data-end="1029"><strong data-start="1021" data-end="1029">None</strong></p>
<p data-start="1031" data-end="1159">Since all tasks were completed, this iteration focuses on enhancements, testing depth, documentation, and integration readiness.</p>
<hr data-start="1161" data-end="1164">
<h2 data-start="1166" data-end="1188">4. Task Assignments</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Student Name | Tasks | Verification
-- | -- | --
Himaja Kaishetty | - Develop patient dashboard interface- Implement Create Case functionality in the UI- Design Create Case form based on backend API requirements- Integrate Create Case API and handle success and error responses | - Patient can create a case successfully- Invalid inputs show validation errors- After creation, case appears in patient case list/dashboard
Tharun Guda | - Implement login UI with validation and error handling- Implement registration UI- Develop forgot password and reset password flow- Add logout functionality with proper session clearing | - Login works with correct role-based redirection- Registration creates user successfully- Forgot and reset password flow works correctly- Logout clears session and blocks protected routes
Vamshi Krishna | - Develop admin dashboard to view all cases- Implement UI to assign a case to a doctor- Integrate backend APIs for viewing cases and assigning doctors- Enforce role-based access handling on the frontend | - Admin can view all cases- Admin can assign a doctor and assignment persists- Unauthorized roles blocked from admin actions with proper error messages
Viswas Setty | - Develop doctor dashboard to view assigned cases- Implement case details view for doctors- Develop doctor profile page- Integrate profile update functionality with backend APIs | - Doctor can view assigned cases and open case details- Profile data loads correctly and updates are saved- Validation errors are displayed clearly in the UI

</div></div>
<hr data-start="2877" data-end="2880">
<h2 data-start="2882" data-end="2921">5. Verification &amp; Demonstration Plan</h2>
<p data-start="2923" data-end="2982">Each task will be demonstrated using the following methods:</p>
<h3 data-start="2984" data-end="3004">UI Demonstration</h3>
<ul data-start="3005" data-end="3117">
<li data-start="3005" data-end="3066">
<p data-start="3007" data-end="3066">Live walkthrough of Patient, Doctor, and Admin dashboards</p>
</li>
<li data-start="3067" data-end="3117">
<p data-start="3069" data-end="3117">Role-based navigation and access control shown</p>
</li>
</ul>
<h3 data-start="3119" data-end="3149">API Integration Validation</h3>
<ul data-start="3150" data-end="3278">
<li data-start="3150" data-end="3210">
<p data-start="3152" data-end="3210">Network requests inspected using browser developer tools</p>
</li>
<li data-start="3211" data-end="3278">
<p data-start="3213" data-end="3278">Successful and failed API responses handled correctly in the UI</p>
</li>
</ul>
<h3 data-start="3280" data-end="3314">Authentication &amp; Authorization</h3>
<ul data-start="3315" data-end="3453">
<li data-start="3315" data-end="3354">
<p data-start="3317" data-end="3354">Login and logout flows demonstrated</p>
</li>
<li data-start="3355" data-end="3396">
<p data-start="3357" data-end="3396">Protected routes blocked after logout</p>
</li>
<li data-start="3397" data-end="3453">
<p data-start="3399" data-end="3453">Unauthorized roles prevented from restricted actions</p>
</li>
</ul>
<h3 data-start="3455" data-end="3474">End-to-End Flow</h3>
<ul data-start="3475" data-end="3608">
<li data-start="3475" data-end="3556">
<p data-start="3477" data-end="3556">Patient creates a case → Admin assigns doctor → Doctor views and updates case</p>
</li>
<li data-start="3557" data-end="3608">
<p data-start="3559" data-end="3608">All state changes reflected correctly in the UI</p></li></ul><!--EndFragment-->
</body>
</html>