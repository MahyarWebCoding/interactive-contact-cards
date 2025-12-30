# Interactive Contact Cards UI

A modern, interactive contact section built as a front-end UI showcase.
This project demonstrates **corner-based hover interactions**, realistic depth using perspective,
and smooth micro-animations for a premium user experience.

The layout is centered on the page and features four large contact cards:
Instagram, Telegram, Gmail, and Phone.

---

## ✨ Features

- 2×2 grid of large contact cards
- Corner-based hover detection
- Subtle seesaw-style tilt using CSS perspective
- Localized corner highlight with smooth color transitions
- Platform-specific accent colors
- Smooth, realistic easing (no exaggerated motion)
- Fully responsive layout
- Clean, modern, minimal design
- High-performance animations

---

## 🧩 Interaction Details

- The pointer position is tracked relative to each card
- The corner closest to the cursor visually feels heavier
- That corner slightly lifts forward while the opposite corner recedes
- The card center remains visually stable (no full rotation)
- Color highlights shift dynamically toward the active corner
- Motion is subtle and UX-friendly

---

## 🛠 Built With

- HTML5
- CSS3  
  - CSS Variables  
  - Perspective & Transforms  
  - Transitions & Gradients
- Vanilla JavaScript  
  - Real-time pointer tracking  
  - Dynamic transform calculations  

No frameworks. No dependencies.

---

## 📁 Project Structure