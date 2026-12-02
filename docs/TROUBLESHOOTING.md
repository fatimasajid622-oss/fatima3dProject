# Troubleshooting

## `git` is not recognized in PowerShell

This message means Windows cannot find the Git command. It is not an error in the Wanderlust 3D HTML page.

1. Install Git for Windows: https://git-scm.com/download/win
2. In the installer, select the recommended option to use Git from the command line and third-party software.
3. Close and reopen PowerShell or the VS Code terminal.
4. Run `git --version` to verify the installation.

If Git is still not recognized, restart Windows after installation and try again. If it continues, rerun the Git installer and confirm that Git is added to PATH.

## Run the website without Git

Git is not required to view the website.

1. Extract the ZIP archive.
2. Open PowerShell in the extracted project folder (the folder containing `index.html`).
3. Run `python -m http.server 8000`.
4. Visit http://localhost:8000 in your browser.

If `python` is not recognized, install Python 3 or use another static HTTP server. You can also try opening `index.html` directly in a modern browser.

## Blank or incomplete 3D globe

The page loads Three.js, Tailwind CSS, fonts, and some visual assets from third-party CDNs. Check your internet connection and make sure your network/browser is not blocking those domains. The globe has procedural texture fallbacks, but remote images and fonts may still be unavailable offline.
