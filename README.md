# Rachamalli Renusarika — colorful 3D portfolio

A complete responsive Vue 3 + Three.js portfolio. It includes her **two supplied photographs**, both **original certificates converted to WebP images**, a downloadable PDF résumé, two real projects, professional summary, education, and experience.

## Quick start

Requirements: Node.js 20.19+ or Node 22.

```bash
npm install
npm run dev
```

Visit the local URL printed by Vite. To create a deployable site:

```bash
npm run build
npm run preview
```

## Deploy on Vercel

Import this folder as a Git repository, or upload the project to GitHub and import it into Vercel.

- Framework preset: Vite
- Install command: `npm install`
- Build command: `npm run build`
- Output directory: `dist`
- Environment variables: none required

`vercel.json` is already included.

## Site features

- Color-rich editorial design with varied backgrounds, lively gradients, strong typography and responsive layouts.
- A real WebGL hero sculpture using Three.js, floating holographic rings and animated particles.
- A GPU training pipeline with a real interactive exploded 3D schematic. Choose “Explore 3D layers” to separate its layers and “Reassemble model” to restore it.
- A reinforcement learning-inspired 3D task scheduler with an animated illustrative progress demo. **The demo is not a measured or real PPO model result.**
- Smooth scroll on desktop using Lenis and GSAP, reveal transitions and delicate motion.
- Reduced-motion support, keyboard controls, certificate lightbox, mobile navigation and functional contact links.
- Two internship certificates presented **as WebP images, not PDFs**, exactly as requested.
- Both photographs are placed in the hero and about sections.
- No target-employer name or artificial “scroll to explore”, “in motion”, fake jobs, invented benchmarks, or fabricated links.

## Verified content and provenance

From the supplied résumé:
- B.Tech CSE (CIC), expected 2027, 8.88/10 CGPA.
- RL intelligent task scheduling using PPO, Python, PyTorch and Gymnasium.
- GPU-optimized deep learning training pipeline using PyTorch, CUDA and NumPy.
- Internship exposure to AI/ML workflow and Salesforce development.

From the attached certificates:
- CHV Apps — AI & Machine Learning internship, May–November 2026.
- Salesforce Developer Virtual Internship — December 2025–May 2026, 26 weeks.

The certificates in `public/assets/` are **rasterized renders of the uploaded originals**. For the Salesforce certificate, empty page whitespace below the certificate was cropped for visual presentation. Original text/artwork was not altered. The original PDFs are not deployed as certificate links.

## Update later

- Change text, colors, sections: `src/App.vue` and `src/style.css`
- Change 3D effects: `src/components/ThreeArtifact.vue`
- Change photos: replace `public/assets/portrait-1.webp` and `portrait-2.webp`
- Change certs: replace certificate WebP images
- Change résumé: replace `public/assets/Rachamalli_Renusarika_Resume.pdf`

The 3D artifacts are intentionally **conceptual visualizations**. They are not actual model outputs or physical reconstructions of specific GPUs. The site has no backend and no tracking scripts.
