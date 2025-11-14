# SWiM EOSi Landing Page

A modern, high-converting landing page for EOS Implementers, built with Astro.

## Overview

This landing page is designed to help EOS Implementers generate qualified leads by clearly communicating the value of SWiM AI's implementation services. The page follows proven conversion optimization principles with a focus on pain points, solutions, and social proof.

## Features

- **Fast Performance**: Built with Astro for optimal loading speed and SEO
- **Responsive Design**: Fully responsive layout that works on all devices
- **Conversion-Focused**: Strategic layout designed to guide visitors toward booking a consultation
- **Component-Based**: Modular Astro components for easy maintenance and updates

## Tech Stack

- [Astro](https://astro.build/) - Static site framework
- TypeScript - Type safety
- CSS - Custom styling with SWiM brand colors

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or pnpm package manager

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure

```
/
├── public/
│   └── swim-logo.png
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── PainPoints.astro
│   │   ├── Solutions.astro
│   │   ├── Transformation.astro
│   │   ├── Timeline.astro
│   │   ├── Testimonials.astro
│   │   ├── CTASection.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
└── package.json
```

## Commands

All commands are run from the root of the project:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## Deployment

This site can be deployed to any static hosting platform:

- **Netlify**: Connect your GitHub repo and deploy automatically
- **Vercel**: Import project and deploy with zero configuration
- **GitHub Pages**: Use the build output from `dist/` directory
- **AWS S3**: Upload the `dist/` folder to an S3 bucket

### Build Command
```bash
npm run build
```

### Output Directory
```
dist/
```

## Customization

### Updating Content

Most content can be updated by editing the component files in `src/components/`. Each component is self-contained and clearly labeled.

### Styling

Global styles are in `src/styles/global.css`. Component-specific styles are included within each `.astro` file.

### Brand Colors

The SWiM brand colors are defined in the global CSS:
- Primary: `#1E88E5` (Blue)
- Secondary: `#00ACC1` (Cyan)
- Accent: `#43A047` (Green)

## License

Proprietary - SWiM AI

## Contact

For questions or support, contact the SWiM AI team.
