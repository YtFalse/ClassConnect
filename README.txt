CAMPUSMATE STARTER — WINDOWS 7 FRIENDLY

Files:
- index.html: single-page website (HTML/CSS/JavaScript + Firebase compat SDK)
- firestore.rules: starter Firestore security rules
- README.txt: setup guide

IMPORTANT
1. Replace the Firebase config placeholders in index.html with your Firebase Web App config.
2. This starter uses Firebase Authentication + Cloud Firestore. No React, Node, npm, or build step is required.
3. Use an up-to-date browser that still runs on your Windows 7 machine if available. Windows 7 and old browsers are unsupported by many current services; test the Firebase CDN scripts before relying on this setup.
4. This is a starter implementation. Before real student data is used, test every role and tighten the rules to your college's exact workflow.

GITHUB PAGES
1. Sign in to GitHub and create a new PUBLIC repository, e.g. campusmate.
2. Upload index.html to the repository root (top level, not inside another folder).
3. Open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for the Pages URL to appear. Open it using HTTPS.

FIREBASE
1. Open Firebase Console and create a project.
2. Add a Web App (</> icon). Copy its firebaseConfig values.
3. In index.html, replace PASTE_API_KEY, PASTE_PROJECT_ID, PASTE_MESSAGING_SENDER_ID, and PASTE_APP_ID with the exact values.
4. In Firebase Authentication > Sign-in method, enable Email/Password.
5. In Firestore Database, create a database.
6. Open Firestore > Rules, replace the rules with firestore.rules, and Publish.
7. Authentication > Settings > Authorized domains: add your GitHub Pages hostname (e.g. yourname.github.io). Do not add https:// or a path.

CREATE FIRST ADMIN (IMPORTANT)
The first admin cannot be approved by another admin, so create it manually:
1. In Authentication > Users, add a user with an email and password.
2. Copy that user's UID.
3. In Firestore Data, create collection users and a document whose document ID is exactly that UID.
4. Add fields:
   uid (string) = same UID
   name (string) = Administrator
   email (string) = admin email
   role (string) = admin
   status (string) = active
5. Log in through the website using this admin account.

HOW ACCESS WORKS
- A visitor submits Request Access. Firebase Auth creates the account and the website adds a pending accessRequests/{uid} document.
- The visitor is signed out and cannot use the portal until admin approval.
- Admin opens Access Requests and approves/rejects.
- Approval creates users/{uid}. Teacher and student profiles are stored separately by role.
- Admin can appoint one of the approved students as CR from Students / Make CR.

CURRENT STARTER SCOPE
- Admin: approve/reject requests, list students, filter branch, appoint CR, disable/restore accounts, teacher list, publish notices.
- Teacher: select a branch, mark attendance by date, mark five assignment items and one practical completion item per student.
- Student: attendance month calendar, present/absent totals and percentage, assignment status, notes and notices.
- CR: add subject notes by entering a shareable HTTPS URL.
- Teacher branch is not requested during registration; teacher selects a branch while taking attendance.

LIMITATIONS / NEXT DEVELOPMENT
- Assignment/practical tracking is currently a single completion status per student and item, not semester/subject-specific.
- Attendance percentage currently counts records available in Firestore; academic holidays/working-day calendar is not yet configured.
- Notes currently use a shareable URL. Direct Firebase Storage uploads, file validation and access-controlled downloads are not implemented.
- Admin restore/disable changes the Firestore profile status. It does not disable the Firebase Authentication account itself.
- Current rules are a baseline. Firestore rules do not filter query results; query shapes must be compatible with the rules. Test with Firebase Rules Playground and separate test accounts.
- Before production, validate role changes, CR branch restrictions, teacher branch permissions, input validation, and prevent users from changing their own role/profile.
