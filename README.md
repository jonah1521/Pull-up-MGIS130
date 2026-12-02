# FORM//AI
MGIS 130 pull-up training class project. React 19, TypeScript, Vite 8, Tailwind CSS 4.

## Run locally
Install Node.js 22.12 or newer, then open a terminal in this folder:

```sh
npm install --global pnpm
pnpm install
pnpm dev
```
Open the local URL printed by Vite. Do not open index.html directly.

## Check and build
```sh
pnpm build
pnpm preview
```
The production website is generated in dist/. GitHub source uploads alone do not deploy the site; configure a static host or GitHub Pages build workflow separately.

## Replacing the older project
Back up the old repository first. Copy the contents of this folder into the repository root. Keep src/App.tsx, src/main.tsx, src/index.css, and src/vite-env.d.ts inside src/. Remove obsolete root App.tsx and main.tsx duplicates and old 2_scripts/ and 3_styles/ files after backing them up. No Figma configuration is required.

## Prototype limitations
The coach selects predefined level-based plans; it is not connected to a live AI service. The live scan and form score are illustrative. Workout checkmarks are held in memory and reset on refresh. The Gate 2 section describes planned features, not all implemented functionality. Photos, fonts, and the YouTube video require internet access. No database, authentication, or server-side persistence is included.

## Team
Dylan Barbin — content
Mallory LaDream — UX/visuals
Jonah Jahnke — AI feedback
Pramesh Karmacharya — development
Sarah Walton — testing/coordination
