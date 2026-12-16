# EDUCONNECT SA

A South African learning platform for CAPS Grades 1–12, university study, TVET programmes and skills development.

## Current milestone

The repository starts with a responsive, installable Progressive Web App (PWA) frontend. It includes a learning-resource catalogue, grade and subject filters, university/TVET course discovery, a sample practice quiz, learner dashboard and a teacher resource-submission interface.

## Important content and privacy notes

- The current app is an MVP/demo frontend. Sign-in, accounts, file storage, synchronisation, secure role permissions and real exam records require a backend and are not represented as production-ready.
- Demo resources are clearly labelled. Do not upload or distribute copyrighted textbooks, examination papers, memorandums or teachers' guides unless EDUCONNECT SA has permission or a licence.
- University and TVET course descriptions are illustrative catalogue entries, not admissions or accreditation guarantees. Verify programme details with the institution.
- Do not enter real learner personal information into this demo.

## Run locally

Open `index.html` in a browser. For PWA installation and service-worker testing, serve the repository over HTTPS or localhost (for example, using GitHub Pages).

## Deploy with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. GitHub will provide the published URL after deployment completes.

## Next production milestones

1. Add a backend API, managed database and secure authentication.
2. Implement role-based access for learners, parents, teachers, schools and administrators.
3. Add licensed resource storage, moderation and copyright/permission records.
4. Add server-side exam attempts, marking, assignments and progress tracking.
5. Add secure offline downloads and synchronisation.
6. Package the PWA for Android or build a native Android client against the same API.
