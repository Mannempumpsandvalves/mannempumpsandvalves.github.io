# Put the website live at mannempumpsandvalves.github.io (free, no expiry)

GitHub Pages is free for public repositories with no time limit. The web address is built from your GitHub username, so the account name decides the address.

## 1. Create the GitHub account (5 minutes)
1. Go to github.com → **Sign up**.
2. Email: `mannempumpsandvalves@gmail.com`. **Username: `mannempumpsandvalves`**.
   - If GitHub says the name is taken, try `mannempumpsandvalves-tpt` or `mannempumpsvalves`. Your address will be that name + `.github.io`.
3. Verify the email GitHub sends you.

## 2. Create the website repository
1. Top right **+** → **New repository**.
2. Repository name: **`mannempumpsandvalves.github.io`** (your username followed by `.github.io`, exactly).
3. Choose **Public**. Do not tick any of the "Add …" boxes. Click **Create repository**.

## 3. Upload the files
1. On the empty repository page click **uploading an existing file**.
2. Drag in everything from this folder: `index.html`, `README.md`, `CLAUDE.md`, `HOW-TO-PUBLISH.md`.
   - `.nojekyll` is a hidden file. If your computer hides it, skip it now, then on GitHub use **Add file → Create new file**, name it `.nojekyll`, leave it empty, and commit.
3. Click **Commit changes**.

## 4. Turn on GitHub Pages
1. Repository → **Settings** → **Pages**.
2. Source: **Deploy from a branch**. Branch: **main**, folder **/ (root)** → **Save**.
3. Wait 1–2 minutes and open **https://mannempumpsandvalves.github.io/**

## 5. Admin token (so you can edit on the website)
1. GitHub → your photo → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Repository access: **Only select repositories** → `mannempumpsandvalves.github.io`.
3. Permissions → Repository permissions → **Contents: Read and write**. Expiration: the longest offered.
4. Copy the token. On your website click **Admin**, check the repository name, paste the token, sign in.
Keep the token private. If it expires or leaks, delete it on GitHub and make a new one.

## 6. Let Claude edit it
In Claude, connect GitHub (claude.ai → Settings → Connectors → GitHub) and allow access to `mannempumpsandvalves.github.io`. Then ask Claude for changes in plain words; it reads `CLAUDE.md` and commits the update.

## Optional: your own .in or .com domain (about ₹800–1,200 a year)
Buy `mannempumpsandvalves.in` (or `.com`) from a registrar, then in Settings → Pages → Custom domain enter it and add the DNS records GitHub shows. The free `.github.io` address keeps working too.
