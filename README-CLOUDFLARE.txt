HEY DJ SPARKS — CLOUDFLARE PAGES DEPLOYMENT

This is a static website. It does not need a build command or a framework.

OPTION 1 — CLOUDFLARE PAGES DIRECT UPLOAD
1. Sign in to the Cloudflare dashboard.
2. Open Workers & Pages, then create a Pages project (or choose your existing Pages project).
3. Choose Direct Upload / Upload assets.
4. Upload the CONTENTS of this folder, or upload the ZIP with index.html at its top level.
5. Deploy.

IMPORTANT: index.html must be at the root of the uploaded site. Do not upload the
outer parent folder containing this folder. The assets folder must sit beside index.html.

OPTION 2 — CONNECT A GIT REPOSITORY
Build command: leave blank
Build output directory: .
Root directory: leave blank (unless this site is inside a subfolder in your repository)

EXPECTED FILE LAYOUT
index.html
_headers
assets/stage-atmosphere.jpg
assets/heydjsparks-website-banner.webp

After deployment, open the *.pages.dev address and check the banner. Then connect
heydjsparks.com in the Pages project under Custom domains.

The website is static HTML/CSS/JavaScript. The video player currently previews a
video selected locally by the visitor; to stream a video to all visitors, upload
an MP4 to a public video host/storage and set its URL in the player.
