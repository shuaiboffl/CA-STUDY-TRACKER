Aethel Study Planner - AI Study Helper and Today's Portion Picker

Replace these files in the root of your existing GitHub repository:
- index.html
- app.js
- sw.js

Changes:
- Added a subject and ICAI chapter picker to Today's Focus. Students can add one or more chapters to today's portion checklist. Adding a chapter saves it in today's plan and changes its tracker status to Learning. Ticking it complete changes the tracker status to Revised.
- Added an AI Study Helper section after Notes & to-do. It follows the Money Coach interaction style: quick questions, saved conversation, typing cue, and answers based on the student's saved planner data.
- Preloaded questions cover today's focus, overall syllabus progress, remaining study time, subject priorities, the 16-day revision sweep, and the next action.
- The helper uses local planner rules and local browser data. It does not call an external AI service and does not upload study data.
- Removed the Practice exam page and its script loading from the website. The normal Practice section remains.
- Updated the service worker cache so installed copies load the new planner.

Repository cleanup:
- Delete exam.js from the repository if it is present.
- Delete the old paper PDF files used only by Practice exam if they are still in the repository.
- Keep practice-bank.js, calendar.html, and the app icons; other sections still use them.

Deploy:
1. Upload/replace index.html, app.js, and sw.js in your repository root.
2. Delete the obsolete exam.js and exam-only paper PDFs.
3. Commit the changes and let Vercel deploy.
4. Reopen or refresh the site. On an installed app, close and reopen it once so the new service worker can clear the old cached version.

Study ticks, syllabus status, selected portions, and helper chat are saved in the current browser on the current device.