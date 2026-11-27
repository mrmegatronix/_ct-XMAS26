# Agent Memory Bank: _ct-XMAS26

> Persistent knowledge, architecture, patterns, and decisions for the Social Club Christmas Party 2026.

## 1. Project Overview & Architecture
- **Repository**: `_ct-XMAS26`
- **Type**: 1080p Digital Signage Slideshow & A4 Print Menu
- **Theme**: Tiki Beach Christmas / Hawaiian Holiday Extravaganza
- **Event Date**: Saturday, 12 December 2026 (Second Saturday Night in December 2026)
- **Tech Stack**: HTML5, CSS3, Vanilla JavaScript, SVG Vector Graphics, BroadcastChannel API
- **Entry Points**:
  - `index.html`: 1080p Digital Signage Slideshow with 7 auto-advancing slides and canvas particle FX
  - `poster.html`: A4/A3 Scalable Event Advertising Poster
  - `menu.html`: A4 Printout Cocktail Menu (Tiki Beach Theme, 2x for $20 Voucher pricing, 4 easy show-stopping cocktails + mocktail)
  - `vouchers.html`: A4 10-up Business-Card-Sized (`90mm x 54mm`) 2x for $20 Cocktail Vouchers
  - `cocktails-prep.html`: Bartender Single-Serve Recipes, 2L Bulk Pre-Batching Table & 5:00 PM Garnish Checklist
  - `event-plan.html`: Master Event Run-Sheet & Interactive Checklists
  - `cocktails-20.html`: Separate Print-Friendly A4 List of 20 Christmas & Summer Cocktails (Metric `ml`/`g`, images, methods)
  - `activities-20.html`: Separate Print-Friendly A4 List of 20 Indoor Group Activities (50–80 pax) + 10 Background Venue Games
  - `admin.html` / `masteradmin.html`: Master Event & Signage Admin Panel (Hub linking all printable documents)
  - `remote.html`: Mobile-Friendly Display Controller

## 2. Core Operational Conventions & Protocol Rules
- **Slideshow & Signage Navigation**:
  - `ArrowLeft`: Previous slide (`prevSlide()`)
  - `ArrowRight`: Next slide (`nextSlide()`)
  - `ArrowUp`: Restart module from slide 0
  - `ArrowDown`: Skip to next module / slide
  - `Space`: Toggle Pause / Unpause
  - `a` / `A`: Open Admin page (`admin.html`)
  - `r` / `R`: Open Remote page (`remote.html`)
  - `m` / `M`: Open A4 Cocktail Menu (`menu.html`)
  - `1`-`9`: Set slide display duration (10s to 90s)
  - `0`: Toggle Lock / Unlock freeze
  - Input Guard: Shortcuts disabled when focus is in `input`, `textarea`, `select`, or `contenteditable`
- **UI/UX Requirements**:
  - **Clocks**: ALL CLOCKS MUST HAVE BLINKING COLONS (`:`).
  - **Resolution**: Optimised for 1080p viewing (1920x1080) with dynamic viewport budgeting.
  - **Layout & Overflow**: Zero clipping, zero ugly line wraps. Dynamic font auto-fit via `scripts/matrix-autofit.js`.

## 3. Cocktails Specifications (Confirmed Party Night Menu)
1. **Mean and Green** (Coupe/Martini Glass): 30ml Midori, 15ml Vodka, 15ml Triple Sec, 60ml Pineapple Juice, 30ml Egg White.
2. **Santa’s Sunrise** (Plastic Tiki Cups): 25ml Dark Rum, 25ml White Rum, 30ml Lime Juice, 30ml Guava Syrup, 15ml Passionfruit Syrup, topped with Soda & Lemonade.
3. **The Muffin Man** (Martini Glass): 25ml Fireball, 25ml Frangelico, 30ml Gingerbread Syrup, 60ml Milk.
4. **Perky the Monkey** (Martini Glass): 30ml Vodka, 15ml Kahlua, 15ml Triple Sec, 15ml Chocolate Syrup, 15ml Banana Syrup, 60ml Milk.
5. **Virgin Palm Spritz (Mocktail)**: Guava nectar, pineapple, fresh lime, topped with ginger beer.

## 4. Active Context & Operational State
- **Status**: Production Ready & GitHub Pages Enabled
- **Target Deployment**: GitHub Pages (`https://mrmegatronix.github.io/_ct-XMAS26/`)
