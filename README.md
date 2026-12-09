# Hush Below — official website

This repository contains the standalone GitHub Pages website for Hush Below.

- Website: https://ransomerror.github.io/hush-below-site/
- Mod source: https://github.com/RansomError/hush-below-minecraft
- Public releases: https://github.com/RansomError/hush-below-site/releases

The site is separate from all other repositories and domains. It uses no external JavaScript frameworks or third-party analytics.

## Publishing downloads

Create a GitHub Release in this repository and attach the verified files:
- Java Edition: one RU and one EN JAR for each supported Minecraft target.
- Bedrock Edition: RU and EN MCADDON files.

The website reads the public Releases API and lists attached release files automatically. It does not show fake download links.

## Deploying

GitHub Actions deploys the root directory to GitHub Pages on every push to `main`.
