# Executive Simulation Suite migration

This note tracks migration of the Replit app **Executive Simulation Suite** to GitHub for hosting and Codex editing.

## Replit app

- Name: Executive Simulation Suite
- Replit URL: https://replit.com/@jrmcnair109/Executive-Simulation-Suite

## Recommended migration path

1. In Replit, open the app.
2. Use Replit's Git/GitHub integration to connect the Repl to a GitHub repository.
3. Push the full source code to GitHub.
4. In GitHub, confirm the following files are present:
   - package.json or equivalent dependency file
   - app source files
   - build configuration
   - README.md
   - .gitignore
5. Connect the repository to the hosting provider.
6. Open the GitHub repo with Codex and make future edits there.

## Hosting notes

For a React or Vite-style app, a typical static host setup is:

- Build command: npm run build
- Output directory: dist

For a Next.js app, use the platform's Next.js preset.

## Current connector limitation

In this session, I can identify the Replit app and write to existing GitHub repositories, but I do not have a direct connector action to bulk-export all source files from Replit or create a new GitHub repository from scratch.