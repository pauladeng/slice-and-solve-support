# Slice & Solve — Support Site

Two static HTML pages for the App Store support and privacy policy requirement.

## Files

- **`index.html`** — Support landing page with FAQ and contact email. Use this URL for App Store Connect's "Support URL" and "Marketing URL" fields.
- **`privacy.html`** — Privacy policy. Use this URL for the "Privacy Policy URL" field in App Store Connect under App Privacy.

## Hosting on GitHub Pages (free, ~5 minutes)

1. Create a new public GitHub repository, e.g. `slice-and-solve-support`.
2. Upload both `index.html` and `privacy.html` to the root.
3. In the repo on github.com → **Settings** → **Pages** (left sidebar).
4. Under "Source", choose **Deploy from a branch** → branch **`main`**, folder **`/ (root)`** → **Save**.
5. Wait ~1 minute. GitHub Pages will show a green box with your URL, e.g.:
   - Support URL: `https://pauladeng.github.io/slice-and-solve-support/`
   - Privacy URL: `https://pauladeng.github.io/slice-and-solve-support/privacy.html`

Paste those two URLs into App Store Connect and you're done.

## Editing the email

The contact email is currently `pauladeng1989@gmail.com`. Search-and-replace if you want to use a different one.
