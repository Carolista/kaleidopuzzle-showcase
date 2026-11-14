<div align="center" style="margin-bottom: 30px">
    <img src="public/screenshots/kaleidoscope-header.png" alt="Kaleidoscope" width="100%" style="border-radius: 10px; max-width: 700px; margin-bottom: 15px" />
    <hr />
    <div style="margin-top: 20px; margin-bottom: 15px;">
        <img src="https://img.shields.io/badge/React-61DBFB?style=for-the-badge&logo=react&logoColor=333333" alt="React" />
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
        <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/Resend-111111?style=for-the-badge&logo=resend&logoColor=white" alt="Resend" />
        <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
        <img src="https://img.shields.io/badge/Testing_Library-E33332?style=for-the-badge&logo=testinglibrary&logoColor=white" alt="Testing Library" />
        <img src="https://img.shields.io/badge/GitHub_Copilot-222222?style=for-the-badge&logo=githubcopilot&logoColor=white" alt="GitHub Copilot" />
        <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
        <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=333333" alt="Render" />
        <img src="https://img.shields.io/badge/CSS_Modules-rebeccapurple?style=for-the-badge&logo=css&logoColor=white" alt="CSS Modules" />
        <img src="https://img.shields.io/badge/SVG-FFB13B?style=for-the-badge&logo=svg&logoColor=333333" alt="SVG" />
        <img src="https://img.shields.io/badge/Font_Awesome-0A6EB4?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome" />
        <img src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />
        <img src="https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=333333" alt="Prettier" />
    </div>
    <hr />
    <p style="font-size: 1.1rem; margin-top: 15px;">A geometric puzzle game and digital kaleidoscope design tool for relaxing brain breaks.</p>
    <hr />
    <div>
        <a href="#about">About</a> •
        <a href="#features">Features</a> •
        <a href="#visuals">Visuals</a> •
        <a href="#architecture">Architecture</a> •
        <a href="#quality">Quality</a> •
        <a href="#tech-stack">Tech Stack</a> •
        <a href="#working-with-ai">Working with AI</a> •
        <a href="#whats-next">What's Next</a>
    </div>
    <hr />
</div>

> [!TIP]
>
> Kaleidoscope's codebase is located in a private repository. This README is the public-facing showcase of the application's features with notes on design and architecture. Use the links above to jump to the sections that interest you the most!

# Try Kaleidoscope!

Play on any device in the [web app](https://kaleidoscopepuzzle.com). **(Mobile app in the works!)**

<a href="https://kaleidoscopepuzzle.com" target="_blank"><img src="public/screenshots/home-page.png" alt="Kaleidoscope home page" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 600px" /></a>

## Kaleidoscope is in Beta Testing!

### How to Participate

Go to the [Kaleidoscope Puzzle app](https://kaleidoscopepuzzle.com) and click the link to Create an Account. You will be able to request a beta testing invitation. After review, we will email you with the link. After confirmation, it will take you to the beta tester dashboard.

Participation will allow you to play through all 24 core puzzle sets, unlocking 24 new palettes and 5 additional shapes, ahead of the public launch.

Responsibilities include:

- Bug reporting (if any are found)
- Making suggestions
- A short survey (really!) at the end

We will automatically collect basic metadata like the device, operating system, and browser you are using so you don't have to!

> [!NOTE]
> **BONUS INCENTIVE!**
>
> Anyone who fully participates in beta testing by completing all 24 puzzle sets, making suggestions, reporting bugs (if any), and filling out the final survey before the end of the beta period will receive FREE palettes and puzzle packs from the store (coming soon) FOR LIFE on your user account.
>
> That's how grateful we are to have your input!

## About

Kaleidoscope is a puzzle game built on a simple idea: paint one tile and its symmetrical twins light up around the grid like a kaleidoscope.

- **Puzzle Mode:** Rebuild a target design by placing colored pieces into a symmetrical board. Sets of puzzles unlock more shapes, bonus sets, and palettes as you play.
- **Zen Mode:** A free-form coloring tool for relaxing. Paint, randomize, and save or share your designs as images.
- **Admin portal:** A private back office for authoring puzzles and palettes, organizing them into sets, scheduling releases, and running beta testing.

Under the hood, this project doubles as a personal developer time capsule for creator Carrie Jones. It began years ago as a scrappy vanilla JavaScript experiment born from a single question: _Could I actually build a kaleidoscope in the browser?_ That 4-file legacy has since been rebuilt from scratch as a typed, tested, full-stack product with both Puzzle Mode and Zen Mode, user accounts, a database, and a live deployment maintained in production. Carrie designed and built all of it (with some heavy lifting here and there from AI, of course).

## Features

### Puzzle Mode

- **Six grid shapes, three sizes each:** Hexagon, triangle, diamond star, hexagram, pinwheel, and circle rings.
- **Puzzle sets by difficulty:** Core sets, plus bonus sets and reward palettes earned by completing them. Later shapes unlock in order.
- **Drag-and-drop pieces:** Mirrored placement, snapping, and rotation on rotation-enabled sets. Touch, mouse, and keyboard all work.
- **Peekable target:** View the goal beside the board and press it to see it at full size.
- **Guided start:** Short built-in tutorials for the basic and rotation puzzles.
- **Accounts or guest play:** Guests keep progress on the device. Accounts sync across devices, and a guest's progress can be imported.

### Zen Mode

- **18 independent boards:** Each shape and size keeps its own design.
- **Symmetrical painting:** One tile updates its matching cells across the whole design.
- **Palettes, themes, and history:** Curated palettes, light and dark themes, randomize, reset, and undo/redo.
- **Save and share:** Export a PNG with or without grid lines, then download or share it.
- **Autosave:** Designs and preferences are restored on your next visit.

### Across the app

- **Dark/Light Mode:** User can toggle between dark and light mode. Note: While palettes are generally optimized for dark mode, some palettes may include low-contrast colors; toggling dark/light mode provides flexibility as needed.
- **Responsive and accessible:** Works on desktop and mobile, with full keyboard support, screen reader announcements, and reduced-motion preferences respected.
- **Beta testing built in:** Invite-only sign-up, a tester page for bug reports and a survey, and admin tools for rounds, announcements, and stats.

## Visuals

### Puzzle Mode

> Click on any of the section titles below to reveal or hide images.

<details>
    <summary>Tutorials</summary>
    <img src="public/screenshots/puzzle-tutorial-basic.png" alt="Kaleidoscope puzzle tutorial - basic" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 500px" />
    <img src="public/screenshots/puzzle-tutorial-rotation.png" alt="Kaleidoscope puzzle tutorial - rotation" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 458px" />
</details>
<details>
    <summary>Puzzle Sets</summary>
    <img src="public/screenshots/puzzle-sets.png" alt="Kaleidoscope puzzle sets - unlocked" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 500px" />
    <img src="public/screenshots/puzzle-sets-unlocked-locked.png" alt="Kaleidoscope puzzle sets - locked" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 500px" />
    <p>Unlockable Puzzle Sets</p>
    <img src="public/screenshots/puzzle-set-triangle.png" alt="Kaleidoscope example puzzle set" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 500px" />
    <p>Puzzle Set in Progress</p>
</details>
<details>
    <summary>Puzzles in Progress</summary>
    <img src="public/screenshots/puzzle-mobile.png" alt="Kaleidoscope example puzzle in progress - large hexagon" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 600px" />
    <img src="public/screenshots/puzzle-desktop.png" alt="Kaleidoscope example puzzle in progress - large diamond star" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 600px" />
</details>
<details>
    <summary>Solved Puzzles</summary>
    <img src="public/screenshots/puzzle-fantastic-light-mode.png" alt="Kaleidoscope example puzzle - triangle" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 500px" />
    <img src="public/screenshots/puzzle-amazing.png" alt="Kaleidoscope example puzzle - diamond star" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 500px" />
</details>
<details>
    <summary>Rewards</summary>
    <img src="public/screenshots/reward-unlock-laurel.png" alt="Kaleidoscope example rewards - palette and puzzle set" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 400px" />
    <img src="public/screenshots/reward-unlock-hexagram.png" alt="Kaleidoscope example rewards - shape and puzzle sets" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 400px" />
</details>

### Zen Mode

> Click on any of the section titles below to reveal or hide images.

<details>
    <summary>Tutorial</summary>
    <img src="public/screenshots/zen-tutorial.png" alt="Kaleidoscope zen tutorial" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 500px" />
</details>
<details>
    <summary>Creating Kaleidoscopes</summary>
    <img src="public/screenshots/zen-create-diamond-star-unfinished.png" alt="Kaleidoscope zen design - unfinished diamond star" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 450px" />
    <img src="public/screenshots/zen-create-diamond-star-finished.png" alt="Kaleidoscope zen design - finished diamond star" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 450px" />
    <img src="public/screenshots/zen-create-pinwheel-unfinished.png" alt="Kaleidoscope zen design - unfinished pinwheel" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 450px" />
    <img src="public/screenshots/zen-create-pinwheel-finished.png" alt="Kaleidoscope zen design - finished pinwheel" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 450px" />
    <img src="public/screenshots/zen-create-circles-unfinished.png" alt="Kaleidoscope zen design - unfinished circle rings" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 450px" />
    <img src="public/screenshots/zen-create-circles-finished.png" alt="Kaleidoscope zen design - finished circle rings" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 450px" />
</details>
<details>
    <summary>Palettes</summary>
    <img src="public/screenshots/new-palette.png" alt="Kaleidoscope Zen palette picker" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 250px" />
</details>
<details>
    <summary>Shapes</summary>
    <img src="public/screenshots/shape-picker-12.png" alt="Kaleidoscope Zen shape picker" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 350px" />
</details>
<details>
    <summary>Share & Download Designs</summary>
    <img src="public/screenshots/save-image-grid.png" alt="Kaleidoscope Zen save image with grid" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 350px" />
    <img src="public/screenshots/save-image-no-grid.png" alt="Kaleidoscope Zen save image without grid" style="border: 1px solid #888; border-radius: 8px; margin-right: 10px; max-height: 350px" />
</details>

## Architecture

```
src/
  app/        Entry, routing, navigation guard
  features/   zen, puzzle, home, account, beta, admin
  ui/         Shared components, SVG grid rendering, puzzle board
  domain/     React-free logic: shapes, geometry, puzzles, palettes
  lib/        Supabase client and generated types
supabase/     Migrations, row-level security, SQL tests
```

- **Feature folders with enforced boundaries:** Custom ESLint rules keep features from importing each other and keep `domain` free of React.
- **Shared SVG grid engine:** Six geometries share one rendering and interaction layer. Cells are grouped by rotational and reflective symmetry.
- **Pure, deterministic puzzle generator:** The same seed, palette, and recipe always produce the same puzzle. Complete definitions are stored, so published puzzles never change.
- **Reducer-based state:** Typed reducers and Context drive Zen Mode, including undo/redo. No external state library.
- **Supabase backend:** Postgres with row-level security, Auth, and RPCs for atomic saves and releases. Players never receive puzzle solutions.
- **Release workflow:** Content is drafted, grouped, previewed, and scheduled. The database previews and applies each release plan.
- **PNG export:** The live SVG becomes a standalone image of the full design.

## Quality

- **1,400+ automated tests:** Vitest and React Testing Library cover state, geometry, puzzle logic, persistence, export, accessibility, and the admin portal.
- **SQL tests:** Database migrations and policies are tested locally against PGlite (Postgres in WebAssembly).
- **CI/CD:** GitHub Actions run lint, format, tests, and build on every push and pull request. Render deploys `main` only after the checks pass.
- **TypeScript throughout:** Including generated database types.

## Tech Stack

| Area      | Tools                                                |
| --------- | ---------------------------------------------------- |
| Front end | React 19, TypeScript, Vite, SVG, CSS Modules         |
| Back end  | Supabase (Postgres, Auth, row-level security, RPCs)  |
| Testing   | Vitest, React Testing Library, PGlite                |
| Tooling   | ESLint (with custom rules), Prettier, GitHub Actions |
| Hosting   | Render (static site)                                 |

## Working with AI

AI is used as a development partner for exploring approaches, working through technical problems, and speeding up routine coding, including some of the symmetry math behind the grids. Carrie makes the product and architecture decisions, reviews and refines all code, and validates behavior with tests and hands-on checks. Project context, decisions, and a roadmap are documented in the repo so each session starts from the same shared understanding.

## What's Next

- Beta testing with invited players, then a public launch of Puzzle Mode
- Store for puzzle packs and palettes, then daily puzzles
- Native iOS/iPadOS app (and Android later), sharing the same accounts and content
- Community sharing: collections, feed, and follows

## About Carrie

Caroline "Carrie" Jones is a developer who enjoys turning playful ideas into thoughtful, usable software.

[@Carolista on GitHub](https://github.com/Carolista) - [CodeWithCarrie.com](http://codewithcarrie.com) - [LinkedIn](https://www.linkedin.com/in/carolinerjones)
