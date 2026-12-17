# Mehreen Humayun | Biotechnology & Research Portfolio

Files: index.html (the whole site), assets/photo.jpg (your photo).

## Run locally
Double-click index.html. It opens in your browser. Fonts load online; without internet the site uses fallback fonts.

## Edit content
Open index.html in Notepad or VS Code. All text sits inside the sections (about, interests, project, experience, skills, education, certifications, activities, contact). Change the words between the tags and save.

## Change the photo
The photo is built into index.html so it always shows. To change it, put a square photo (about 560x560 px) in the assets folder as photo.jpg, then in index.html replace the long src="data:image/jpeg;base64,..." inside the <img> tag with src="assets/photo.jpg".

## Update links
Search index.html for "mailto:" (email) and "linkedin.com" (LinkedIn). When the project starts, edit the "Current status" paragraph in the project section.

## Put it online (GitHub Pages, free)
1. Create a free account at github.com.
2. Click + (top right), then New repository. Name it yourusername.github.io (replace with your GitHub username). Set it to Public and create it.
3. Click "uploading an existing file", drag in index.html and the assets folder, then Commit changes.
4. Open Settings, then Pages. Under Branch choose main and / (root), then Save.
5. After 1 to 2 minutes your site is live at https://yourusername.github.io

## Certificates
The two "View certificate" buttons (NIGAB and LRRI) open the images in assets/certificates/. Keep that folder next to index.html when uploading. To hide a certificate, delete its button in index.html.

## Contact form
The form sends messages to your Gmail through the free FormSubmit service. After uploading the site, open it online, send one test message, then open the activation email FormSubmit sends to your Gmail (also check Spam) and confirm it once. After that, messages arrive normally. The form cannot send from the preview or a local file.
