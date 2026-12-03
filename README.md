# Lulibo Turns 2! – e-invite

Static site (plain HTML + images). No build step.

## Deploy to Vercel
Option A – CLI (from this folder):
    npx vercel --prod
When asked for the project name, use: lulibo-turns-2
→ live at https://lulibo-turns-2.vercel.app

Option B – GitHub: push this folder to a repo, then vercel.com/new → Import → Framework preset "Other" → Deploy.

## If the project name/URL is different
Update the two lines in index.html that contain "lulibo-turns-2.vercel.app"
(og:url and og:image) so the WhatsApp preview image works.

## Quick edits (index.html, script at the bottom)
- EVENT     – countdown date/time
- WA_NUMBER – WhatsApp number for RSVPs (international format)
