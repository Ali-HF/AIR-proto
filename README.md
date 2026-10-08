# AIR Lab Website Prototype (`AIR-proto`)

Interactive website prototype for the **Artificial Intelligence Research Lab (AIR Lab)**, Department of Computer Science & Information Technology, NED University of Engineering & Technology.

## Features

- **Interactive 3D Hero & Graphics**: Powered by **Spline** (`@splinetool/react-spline`) and **Three.js** (`Logo3D.tsx`, `NodeNetwork.tsx`, `FloatingTechObjects.tsx`).
- **Structured Research Sections**: Data-driven sections for team members, interns, projects, publications, collaborations, blogs, and gallery (`src/data/*.json`).
- **Theme Switching & Motion**: Light/dark theme switcher (`ThemeProvider.tsx`) with Framer Motion animations and custom cursor interactions.

## Tech Stack

- **Framework**: React 19, TypeScript, Vite 8, React Router DOM 7
- **3D & Animation**: `@splinetool/react-spline`, Three.js, Framer Motion
- **Styling & Linting**: Tailwind CSS v4, Oxlint

## Prerequisites

- **Node.js** 20+ and **npm**

## Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/Ali-HF/AIR-proto.git
cd AIR-proto

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server |
| `npm run build` | Type-check (`tsc -b`) and build static bundle |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |
