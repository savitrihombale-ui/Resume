# Resume & Bio-data Website (BCSL504 - Assignment 1)

A clean, responsive multi-page Resume and Bio-data static website built using **HTML5**, **CSS3**, **JavaScript**, and **jQuery** (via official CDN) for **BCSL504 Web Technology Lab (Assignment 1)**.

## Student Details
- **Name:** Savitri Mallappa Hombale
- **Course:** B.E. Computer Science and Engineering, 5th semester
- **College:** PES Institute of Technology and Management, Shivamogga
- **Career Goal:** Full Stack Web Developer
- **USN:** `4PM24CS133`
- **Email:** `savitrihombale@gmail.com`

## Project Structure
```text
.
├── index.html                    # Home page with introduction, profile photo, and buttons
├── biodata.html                  # Personal details table
├── resume.html                   # Career objective, education table, skills, achievements, Print button
├── skills.html                   # Skills grouped by category
├── projects.html                 # Project cards
├── contact.html                  # Contact form with jQuery validation
├── css/
│   └── style.css                 # Shared Flexbox + media query styles (#0F766E teal accent)
├── js/
│   └── script.js                 # Shared jQuery features (menu toggle, resume toggle, form validation)
├── images/
│   ├── profile.jpg               # Student profile photo
│   └── profile-placeholder.svg   # Backup placeholder profile photo
└── README.md                     # Documentation and setup guide
```

## Features Included
1. **Shared Header, Navigation & Footer:** Consistent across all 6 pages, with the active page highlighted.
2. **Responsive Layout:** Built with CSS Flexbox and `@media (max-width: 768px)` media queries.
3. **jQuery Mobile Menu Toggle:** Smoothly opens and closes the navigation menu on mobile screens.
4. **jQuery Resume Section Toggles & Print:** Show/hide individual resume sections and print cleanly using `@media print`.
5. **jQuery Contact Form Validation:** Validates Name, Email, and Message with clear inline error messages and shows `"Details validated"` on success (no backend server).

## Customizing Placeholders
Before submitting or deploying, search for `[` across the HTML files and replace any remaining placeholders (such as `[Achievement 1]`, `[Date]`, extra project cards, or intro note) with your real information.

## Deploying to GitHub Pages
1. Create a new public repository on GitHub (for example, `resume-biodata-website`).
2. Upload all files and folders (`index.html`, `biodata.html`, `resume.html`, `skills.html`, `projects.html`, `contact.html`, `css/`, `js/`, `images/`, `README.md`) to the root of the repository.
3. Open your repository on GitHub and click **Settings** > **Pages**.
4. Under **Build and deployment** -> **Source**, choose **Deploy from a branch**.
5. Under **Branch**, select `main` (or `master`) and `/ (root)`, then click **Save**.
6. Wait 1–2 minutes and refresh the Pages settings page to get your live GitHub Pages URL.
