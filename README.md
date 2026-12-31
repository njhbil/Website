# Abyakta Website

Team website for **Abyakta Tech**, a group of student developers. It has a landing page, a team page, and a projects page, built with React, TypeScript, Vite, and Tailwind CSS.

## Pages

| Route | Content |
| --- | --- |
| `/` | Hero with background image and "Scroll Here" button, division and team sections, closing call to action |
| `/team` | Team member cards (photo, name, role, optional portfolio link) and a Contact Us box |
| `/projects` | Project cards (image, name, description, link) |
| any other path | 404 page |

Other details:

- 1.5-second loading screen (`react-spinners`) before the site appears
- Responsive navbar with a mobile menu (Headless UI + Heroicons)
- Simple slide and fade animations defined in `src/components/Main.css`
- Contact email read from the `VITE_CONTACT_MAIL` environment variable

## Tech Stack

- React 18 + TypeScript
- Vite 5
- React Router 6
- Tailwind CSS 3 (with PostCSS and Autoprefixer)
- Headless UI, Heroicons, react-spinners
- ESLint 9 with typescript-eslint

## Project Structure

```
src/
├── main.tsx
├── App.tsx                 # loading screen, navbar, routes
├── assets/                 # background, carousel images, team photos
└── components/
    ├── Home.tsx
    ├── Team.tsx            # team list + contact email
    ├── Project.tsx         # project list
    ├── Error404.tsx
    ├── Navbar.tsx
    ├── HandleHistory.tsx   # smooth scroll from the hero button
    └── Main.css            # animations and helper classes
```

## Setup

1. Install dependencies (the repo has both `package-lock.json` and `bun.lockb`, so npm or Bun both work):

   ```bash
   npm install
   # or
   bun install
   ```

2. Create a `.env` file from the example and set the contact email:

   ```bash
   cp .env_EXAMPLE .env
   ```

   ```
   VITE_CONTACT_MAIL=contact@example.com
   ```

3. Run the dev server:

   ```bash
   npm run dev
   # or
   bun run dev
   ```

Other scripts:

```bash
npm run build     # type-check (tsc -b) and build into dist/
npm run preview   # preview the production build
npm run lint      # run ESLint
```

## Current State

- The projects list and the division/team images on the home page still use placeholder data and a stock avatar image.
- The navbar loads `/logo.png`, but there is no `logo.png` in `public/` yet.
- `/team` and `/projects` are client-side routes, so a static host needs to send unknown paths to `index.html` for those URLs to work on refresh.

## Team

| Name | Role |
| --- | --- |
| Mohammad Ariffansyah | Frontend and Backend Developer |
| I Made Nandana Devadatta Giri | Frontend Developer and UI/UX Designer |
| Nabil Akbar | Frontend Developer |
| Ananda Whisnu Nurhidayat | Frontend Developer |
| Agri Azzukruf | Business Analyst |
| Josua Moreno Silitonga | Support System |
