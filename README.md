# SilverTrail Global website

A static site: plain HTML and CSS, no build step and no framework.

## Files

- `index.html` is the home page.
- `work/` holds the five portfolio samples, linked from the "Recent builds" section.
- `vercel.json` gives clean URLs, so `/work/halden-landing` works without `.html`.

## Replace the existing Vercel project

1. In your existing repo, delete the old Next.js files (or create a new branch first if you want to keep them).
2. Copy everything from this folder into the repo root.
3. Commit and push. Vercel detects a static site automatically.
4. If the deploy fails, open the project's settings on Vercel: set Framework Preset to "Other", leave Build Command empty and Output Directory as the repo root, then redeploy.

## Later

- Contact form: it currently prepares a message for the visitor to copy. To receive submissions directly, sign up for Formspree or Web3Forms and point the form at their endpoint.
- Contact email: change `ranjit.datla.20@gmail.com` in `index.html` (it appears twice) when you have a company address.
- The email samples in `work/` are real, production-style HTML emails. You can paste them into Litmus, Email on Acid or your ESP to test them.
