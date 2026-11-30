CaP plausibility scorer (installable web app, version 1.0, 25-item CaP scale)

This folder is the whole app. It needs to be on a public https address once,
then anyone can install it from there:
  iPhone / iPad: open the link in Safari, tap Share, then Add to Home Screen
  Android: open the link in Chrome, tap Install app (or menu > Install app)
  Mac / Windows: open the link in Chrome or Edge, click Install app on the page
                 or the install icon in the address bar
  Mac Safari: File > Add to Dock

Hosting: this repo is published with GitHub Pages.
  Netlify Drop: go to app.netlify.com/drop, drag this folder onto the page,
                then sign up or log in to claim the site, otherwise it is deleted.
  GitHub Pages: create a public repository, upload all files in this folder,
                then Settings > Pages > Deploy from branch (main, root).

After an update, raise the version name in sw.js (cap-scorer-v1 to v2) so
installed copies pick up the new files.
