Shan (Sean) Tang — personal site
================================

Single-page site, hand-written HTML and CSS. No framework, no build step,
no JavaScript dependencies.

Structure
---------
index.html              the page
assets/css/site.css     all styling (light + dark themes via CSS variables)
assets/js/site.js       theme toggle, scroll progress, reveal animations
images/shan-tang.jpg    portrait
resume.pdf              current resume (linked from the page)

Editing
-------
Content lives directly in index.html as plain markup.
Colours and spacing are defined as custom properties at the top of
assets/css/site.css. The dark theme overrides the same variables under
[data-theme="dark"].

Updating the resume
-------------------
Replace resume.pdf with the new export. Nothing else needs to change.

Hosting
-------
GitHub Pages, served from the main branch of biill/biill.github.io.
