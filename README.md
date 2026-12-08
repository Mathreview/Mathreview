# Neon Arcade — your first GitHub Pages website

This folder is a complete beginner-friendly gaming homepage. It includes three website files:

- `index.html` — all of the words, links, sections, and game cards.
- `styles.css` — the colors, layout, animation-free artwork, and phone-friendly design.
- `buildnow.html` — a separate full-screen page that launches the BuildNow GG game.

You do **not** need to install anything or learn a programming tool to publish it. GitHub Pages can host these files for free as a simple website.

## Publish it on GitHub Pages

### 1. Create (or sign in to) a GitHub account

Go to [github.com](https://github.com) and sign in. Keep your GitHub username handy — it becomes part of your website address.

### 2. Make a new repository

1. Click the **+** in GitHub's top-right corner, then choose **New repository**.
2. Give it a simple name such as `neon-arcade`.
3. Choose **Public**. On GitHub Free, a Pages site needs a public repository.
4. Leave **Add a README file** unchecked, then click **Create repository**.

### 3. Upload this website

1. On your empty repository page, choose **Add file** → **Upload files**.
2. Open this `neon-arcade` folder on your computer.
3. Drag **the files inside the folder** (`index.html`, `styles.css`, `buildnow.html`, and this `README.md`) into GitHub's upload area. Do not upload the whole outer folder — `index.html` must sit at the top level of the repository.
4. Scroll down and click **Commit changes**.

### 4. Turn on GitHub Pages

1. In your repository, select **Settings**.
2. In the left menu, select **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the `main` branch and the `/(root)` folder, then click **Save**.
5. Wait a few minutes. Return to **Settings** → **Pages** and click **Visit site** when it appears.

For a repository named `neon-arcade`, your address will normally be:

`https://YOUR-GITHUB-USERNAME.github.io/neon-arcade/`

It can take up to about 10 minutes for a first publish. Every later change you save to the `main` branch is published automatically.

> Important: GitHub Pages sites are public. Never put passwords, API keys, private addresses, or other secrets in these files.

## Change the website without being a coder

On GitHub, open a file and click the pencil icon to edit it. When finished, click **Commit changes** at the bottom. GitHub updates the live site automatically.

Easy first edits in `index.html`:

- Search for `Get lost` to change the big welcome message.
- Search for `GAME CARD 1` to find the first game card. Change its title, category, description, or player count.
- Search for `Sunset Sprint` to replace the sample updates.
- Replace `NEONARCADE` in the header and footer with your own site name.
- Search for `GAME CREDIT CARD` to edit the visible BuildNow GG credit notice.

## About the playable BuildNow GG card

The **BuildNow GG** card opens the game in its own tab so the full-screen game cannot interfere with the homepage. The small game launcher is included as `buildnow.html`; it downloads the original Unity game files from a public content-delivery network when someone presses Play.

The homepage also includes a visible credit card stating that BuildNow GG and related content are credited to their respective creators and rights holders, and that Neon Arcade is not affiliated with or endorsed by them. Attribution is respectful, but it does not itself grant a license or permission to use the game.

That means the game needs an internet connection and may take a while on its first launch. This starter does **not** add the Google Analytics tracking snippet found in the supplied game launcher. Before publishing, make sure you have permission to share or link to the BuildNow GG game and its remote game files. If the remote game files are moved or removed, the launcher will no longer work.

Easy first edits in `styles.css`:

- At the very top, change `--purple`, `--cyan`, `--lime`, or `--coral` to update the site colors.
- Search for `EDIT COLORS` to return to that spot quickly.

Try changing one small thing at a time, commit it, and reload your published website to see the result. If you dislike a change, GitHub lets you open the file's history and restore an earlier version.

## If something does not work

| What you see | What to check |
| --- | --- |
| A 404 or blank Pages site | Make sure `index.html` is in the repository's top level, not inside another folder. |
| No website link yet | Wait up to 10 minutes, then revisit **Settings** → **Pages**. |
| An old version of the site | Wait a minute and refresh the browser. Confirm you clicked **Commit changes**. |
| GitHub says the site cannot publish | Confirm the repository is public, the source is `main` and `/(root)`, and look at the message in **Settings** → **Pages**. |

## Useful official guides

- [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)
- [Choose a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Create a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

## What this starter already includes

- A clear navigation bar and a mobile-friendly layout
- Four game cards with CSS artwork — no image files or image licences needed
- Game updates, community call-to-action, hover states, and visible keyboard focus
- Accessible landmark sections and a "skip to content" link
- A design that respects reduced-motion preferences

Have fun making it yours.
