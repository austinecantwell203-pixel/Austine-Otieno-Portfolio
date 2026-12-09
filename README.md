# Austine Otieno Owiti — Personal Portfolio

A responsive single-page portfolio built with plain HTML, CSS and JavaScript for the ICB 3215 Web Application Technologies assignment.

## Files
- `index.html` — portfolio content and sections
- `css/style.css` — external styling and responsive layout
- `js/script.js` — theme switch, mobile menu, project filters, animations and form validation
- `cv.html` — printable CV page; `cv.pdf` — downloadable CV (open it and choose Print / Save as PDF)
- `images/` — add your own profile photo and project screenshots here

## Before publishing
1. Your email and phone number are already added to the site and contact form.
2. Your email and GitHub links are set. Add your LinkedIn URL when you have one.
3. Add your own photo. Replace the `profile-placeholder` block in `index.html` with:
   `<img class="profile-photo" src="images/profile.jpg" alt="Portrait of Austine Otieno">`
   The CSS already includes responsive styling for the profile photo.
4. Add real project links, screenshots, certificates and experience only when available.
5. Update `cv.html` with accurate contact details and any verified achievements.

## Run locally
Open `index.html` in a browser, or use the Live Server extension in Visual Studio Code.

## Publish with GitHub Pages
1. Create a **public** repository named exactly `YOUR-GITHUB-USERNAME.github.io`.
2. Upload the contents of this folder (not the ZIP file) to the repository root.
3. Ensure the homepage is named `index.html`.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
6. Wait a few minutes and visit `https://YOUR-GITHUB-USERNAME.github.io`.

## Important notes
- The contact form performs browser-side validation and opens the visitor's email application using `mailto:`. It does not send/store messages on a server.
- The portfolio uses no framework or page builder.
- Review every project description and replace anything that does not accurately represent your own work.
