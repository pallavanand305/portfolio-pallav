# Portfolio Pallav (Next.js)

A personal profile website built with Next.js (App Router) and Tailwind CSS.

## What it does

- Renders a single-page portfolio/profile site with sections such as Hero, About, Experience, Skills, Projects, Certifications, Publications, and Footer.
- Uses Next.js client components for the main page and mobile menu interaction.
- Includes supporting profile/case-study markdown documents in the repository.

## Tech stack

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- PostCSS / Autoprefixer

## Project layout

- `app/` – Next.js app router pages and components (`app/page.tsx`, `app/components/*`)
- `public/` or static assets (if present under app/public conventions)
- `*.md` – profile/case-study/bio content documents
- `next.config.js`, `tailwind.config.js`, `tsconfig.json` – project configuration

## Setup

### Prerequisites

- Node.js + npm

### Install

```bash
npm install
```

## Run

Development server:

```bash
npm run dev
```

Production build:

```bash
npm run build
npm run start
```

Lint:

```bash
npm run lint
```

## Usage example

After starting dev mode, open the local URL shown by Next.js (usually `http://localhost:3000`).
