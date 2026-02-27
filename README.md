# WordPress Event Calendar Print Optimization (A5)

## Overview

This project implements a fully isolated `@media print` CSS architecture that transforms a web-based WordPress event calendar into a clean, production-ready A5 brochure layout.

The solution was designed to generate stable, printable PDF programs directly from CMS content — without modifying templates, plugins, or backend logic.

---

## The Problem

The original setup (WordPress + DIVI + Event plugin) produced unstable and inconsistent print results:

- Irregular margins
- UI elements visible in PDF
- Broken page breaks
- Background artifacts and rendering seams
- Low typographic hierarchy
- Layout shifts caused by images and floating elements

The system worked well for web — but not for print.

---

## The Approach

Instead of modifying templates or introducing export plugins, the solution focuses on a **non-invasive print-only architecture**:

- Fully isolated `@media print` scope  
- A5 page format control  
- Structured 3-level typography system  
- Grid-based date/content layout  
- Removal of UI, overlays, floating and sticky elements  
- Image suppression to prevent layout shifts  
- Page-break protection (`break-inside: avoid`)  
- Zebra readability enhancement  
- Subpixel seam mitigation (Chrome print artifact fix)  

All optimizations affect **print only**.  
Frontend layout remains untouched.

---

## Technical Stack

- WordPress  
- DIVI Theme  
- Event Calendar Plugin  
- CSS (Print Media Queries)  

---

## Design Principles

- Non-invasive system optimization  
- No template overrides  
- No plugin modification  
- Print stability over visual effects  
- CMS-driven scalability  
- Layout consistency across pages  

---

## Result

A stable, scalable A5 brochure layout generated directly from live CMS event data.

The system allows institutions to produce printable monthly programs without manual layout work or external design tools.

---

## Notes

This repository contains a generic print-only CSS solution.  
No client data, branding, or URLs are included.
