# Paradise Nursery Shopping Application (e-PlantShopping)

## Project Overview

**Paradise Nursery** is a responsive React and Redux Toolkit e-commerce web application for an online houseplant shop. Users can explore the landing page, learn about the nursery, browse categorized houseplants, add plants to their shopping cart, adjust quantities or remove items, and review real-time item subtotals and total cart amounts.

## Features

- **Landing Page (`App.jsx`, `App.css`, `AboutUs.jsx`)**: Welcomes visitors to Paradise Nursery (*"Where Green Meets Serenity"*) with a full-screen greenhouse backdrop, company overview, and a **Get Started** button to enter the store.
- **Categorized Product Catalog (`ProductList.jsx`)**: Displays plants organized into five categories (*Air Purifying Plants*, *Aromatic Fragrant Plants*, *Insect Repellent Plants*, *Medicinal Plants*, and *Low Maintenance Plants*), complete with thumbnails, descriptions, pricing, disabled/updated **Added to Cart** button feedback, and a live cart item count badge in the navigation bar.
- **Redux Toolkit State Management (`CartSlice.jsx`, `store.js`)**: Manages global shopping cart state with `addItem`, `removeItem`, and `updateQuantity` reducers.
- **Shopping Cart (`CartItem.jsx`)**: Lists all selected plants with unit prices, `+` / `-` quantity controls, item deletion, per-item subtotals, total cart amount calculation, **Continue Shopping** navigation, and **Checkout** feedback.

## Technologies Used

- React 18
- Redux Toolkit & React Redux
- Vite
- CSS3

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Build for production:
   ```bash
   npm run build
   ```
