# Final portfolio — December 2026

This is the complete website working tree, without the old .git directory or its history. All existing asset files are preserved.

## Local preview
Extract this ZIP and open index.html. Or run `python -m http.server 8000` from the extracted directory and visit http://localhost:8000.

## Deploy to GitHub Pages
Copy the extracted files into your existing local Git repository, allowing replacement of index.html and merging assets. Do not delete your existing .git directory. Commit and push normally. The website uses relative links and does not require a build process.

## Resume
Pavan_Kumar_Resume.pdf is the same previously approved two-page PDF as assets/img/hero/PavanParvatam_Resume.pdf. All current download buttons use the root PDF. The PDF was not rewritten with the new LinkedIn experience, education end date or 2026 grant; the website reflects those updates. The IIIT Hyderabad study-mode qualifier is absent from both PDF copies and the site.

## Organisation logos
The official TCS image and IIT Madras image URLs are configured, but downloading their bytes was blocked by the network in the build environment. The site uses local files if added, otherwise online originals, otherwise text badges. See assets/img/logos/README.txt.
