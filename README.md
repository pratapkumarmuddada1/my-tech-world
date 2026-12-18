# MY TECH WORLD — Version 1

A visual, hearing-accessible starter coding academy for a young learner. Built with HTML, CSS and vanilla JavaScript.

## Included in Version 1
- Responsive student dashboard
- Eight-level learning roadmap
- Starter set of visual, text-based lessons
- Daily lesson list with read / see / try / challenge / quick-check structure
- HTML, CSS and JavaScript playground using a sandboxed iframe
- Coding resource directory with search and category filters
- Video learning directory with written summaries
- Parent area to add coding tools and YouTube resources
- Project gallery
- Progress, points and achievement badges
- Larger-text toggle
- Browser LocalStorage persistence

## Run locally for testing
Open `index.html` in a current desktop browser. Internet is needed for external resources and the Google Fonts stylesheet. The core application itself is static.

## Deploy online using GitHub Pages
1. Create or sign in to a GitHub account with a parent.
2. Create a new repository, for example `my-tech-world`.
3. Upload `index.html`, `style.css`, `script.js` and the `data` folder.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**.
6. Select `main` and `/ (root)`, then Save.
7. Wait for GitHub Pages to publish the site. Open the generated HTTPS address.

## Deploy online using Firebase Hosting
1. Install Node.js and Firebase CLI on a parent-managed computer.
2. Run `npm install -g firebase-tools`.
3. Run `firebase login`.
4. In this project folder, run `firebase init hosting`.
5. Choose the Firebase project, set the public directory to `.`, configure as a single-page app: No, and do not overwrite `index.html`.
6. Run `firebase deploy`.

## Important data and privacy notes
- Version 1 saves progress, custom links and projects in the browser's LocalStorage.
- Data is not synchronized across devices or browsers.
- Clearing browser data may remove saved progress.
- Parent area in Version 1 is not protected by a real login or password. It is a convenience interface only. Do not treat it as secure.
- Do not enter a child's full name, address, school, phone number, passwords or other private details.
- Review external websites, video captions, age requirements and account creation with a parent.
- Third-party websites may change their availability, terms, age limits or free-plan features.
- YouTube search links are starter discovery links, not individually caption-verified videos. Check captions and suitability before use.

## Suggested next upgrades
- Secure parent authentication
- Cloud database and progress synchronization
- Admin-managed lesson editor
- Parent-reviewed caption-verified video library
- Python playground using Pyodide
- Downloadable project files and progress backup
- ISL learning resource collection
- Accessibility review with the student
