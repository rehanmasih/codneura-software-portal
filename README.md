# Codneura Branded Launch Page

A lightweight static landing page for your existing Claude Artifact.

## Important limitation
This page gives you a branded URL for the launch page. The **Open Software** button opens the original Claude Artifact in a new tab, so the destination URL and Claude branding will still be visible there. This project does not copy, rehost, or remove Claude from the underlying application.

## Deploy to Vercel
1. Extract this ZIP file.
2. Create a new GitHub repository, for example `codneura-software-portal`.
3. Upload all files and folders from this project to the repository root.
4. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy.
5. No build command or environment variables are required for this static page.

## Change the brand or destination
- Edit the page title and visible brand text in `index.html`.
- Change the button URL in `index.html` to your own authorized application URL if it changes.
- Edit colors and layout in `styles.css`.

This is a static HTML/CSS project; it does not need a framework or backend.
