# GitHub Profile Setup Guide (`JashLathiya/JashLathiya`)

This repository holds your GitHub Profile README (`README.md`), the animated Cypher-style Neofetch SVGs (`dark_mode.svg` and `light_mode.svg`), and the Pac-Man contribution graph workflow.

## 1. Create and Push the Profile Repository

GitHub displays a repository's `README.md` on your profile page when the repository is **Public** and named identically to your username (`JashLathiya/JashLathiya`):

```powershell
cd C:\Projects\Personal\jashlathiya
git init -b main
git add .
git commit -m "feat: initialize animated neofetch + pacman GitHub profile"
C:\Code\Lang\GitCLI\gh.exe repo create JashLathiya/JashLathiya --public --source=. --remote=origin --push
```

> Note: Keep `JashLathiya/JashLathiya` **Public** so GitHub renders the profile README on `github.com/JashLathiya`.

## 2. Generate the Pac-Man Contribution Graph

Run the Pac-Man GitHub Action once so the `output` branch (`pacman-contribution-graph*.svg`) is generated immediately:

```powershell
C:\Code\Lang\GitCLI\gh.exe workflow run pacman.yml --repo JashLathiya/JashLathiya
```

After that, `pacman.yml` automatically updates your Pac-Man graph daily at `00:00 UTC`.
