# Bolly Shampoo Landing Page — WordPress + Elementor + Interactive 3D

## Overview

Landing page recreated from the provided reference design using WordPress + Elementor, featuring an interactive 3D shampoo bottle built with Three.js.

## Tech Stack

- WordPress + Elementor (page structure, layout, responsive breakpoints)
- Three.js (r128) — procedural 3D bottle geometry, custom canvas-drawn label texture
- OrbitControls — drag-to-rotate interaction (mouse on desktop, touch on mobile)
- Vanilla HTML/CSS/JS — embedded via Elementor's native HTML widget

## 3D Interaction

- **Desktop**: click and drag to rotate the bottle
- **Mobile/Tablet**: touch and drag to rotate
- Zoom and pan are disabled to keep the interaction focused and prevent accidental page scroll conflicts on touch devices
- Auto-rotates gently on load, stops on first user interaction

## Responsive Design

Tested and adjusted for:

- Desktop (1400px+)
- Tablet (768px–1024px)
- Mobile (down to 320px width)

Layout switches from a 3-column hero (text / bottle / text) to a stacked single-column layout below 1024px, with the bottle's viewport height scaling down at each breakpoint to preserve proportions without causing horizontal scroll.

## File in this repo

- `elementor-html-widget-code.html_2` — the complete custom HTML/CSS/JS block pasted into Elementor's HTML widget, containing the full hero markup, styling, and the Three.js 3D bottle component.

## How it's integrated in WordPress

The hero section is built as a single Elementor Container with one HTML widget containing the code in this repo. This is a supported, standard Elementor feature for embedding custom HTML/CSS/JS directly into a page without a custom plugin.
