# Neon Forge — Indie Game Studio Website

A responsive, multi-page static website made with plain HTML, CSS and JavaScript. It is ready for **GitHub Pages** hosting.

## Pages
- `index.html` — Home / studio landing page
- `games.html` — Game portfolio
- `about.html` — Studio story and values
- `devlog.html` — Development updates
- `team.html` — Two-person team page
- `contact.html` — Contact link (opens the visitor's email app)

## Preview locally
Open `index.html` in your browser. No build tools or dependencies required.

## Publish with GitHub Pages
1. Create a new **public** repository on GitHub, for example `neon-forge`.
2. Unzip this project and upload all files and folders to the repository's root. Make sure `index.html` is at the root, not inside another nested folder.
3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for GitHub Pages to deploy. Your site will be available at `https://YOUR-USERNAME.github.io/neon-forge/`.

For a user/organization site, name the repository `YOUR-USERNAME.github.io`; the URL will be `https://YOUR-USERNAME.github.io/`.

## Customize before launch
- Replace **Neon Forge** with your real studio name.
- Replace the placeholder game concepts, team descriptions, and devlog copy with your actual details.
- Change `hello@neonforge.games` in `contact.html` to your real contact email.
- Replace the GitHub profile link in the footer with your studio's repository or organization URL.
- Fonts load from Google Fonts; the site still works if they are unavailable, using fallback fonts.

## Notes
This is a static site. The contact link uses `mailto:` and does not store form submissions. There is no backend, login, CMS, or database.
