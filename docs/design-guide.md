# 📐 Triangle Workshop — Design Guide

## Design philosophy

A modern mathematical sketchbook.

Clean, geometric, spacious, accessible and approachable.

## Colour palette

| Name | Hex | Purpose |
|---|---|---|
| Paper | #F6F5EF | Page background |
| Ink | #25332F | Primary text |
| Geometry | #247C70 | Shapes and primary buttons |
| Terracotta | #D97742 | Decorative accents |
| Graphite | #52615B | Secondary text |
| Grid | #DADFD6 | Drawing grid and subtle borders |
| White | #FFFFFF | Cards and input surfaces |

## Typography

- System sans-serif font stack initially.
- Clear heading hierarchy.
- Base font size: 1rem.
- Body line height: 1.6.
- Mathematical labels should be clear and legible.

## Spacing

Use a consistent spacing scale:

- 0.25rem — extra small
- 0.5rem — small
- 1rem — medium
- 1.5rem — large
- 2rem — extra large
- 3rem — section spacing

## Responsive layout

- Mobile-first development.
- Single-column layout on smaller screens.
- Two-column layout where available space permits.
- Flexible diagrams and illustrations.
- Avoid horizontal scrolling.

## Components

To be developed progressively:

- Header and footer
- Triangle drawing area
- Triangle selector
- Measurement inputs
- Calculate and reset buttons
- Results panel
- Mathematical explanations

## Accessibility

- Semantic HTML.
- Clearly labelled form inputs.
- Visible keyboard focus.
- Sufficient colour contrast.
- Respect prefers-reduced-motion.
- Do not rely on colour alone to communicate information.

## CSS approach

- Plain CSS.
- CSS custom properties for design tokens.
- Flexbox and Grid where appropriate.
- Reusable component styles.
- No CSS frameworks initially.

## Status

Version 0.1 — initial design direction.

This is a living document and will evolve alongside the application.