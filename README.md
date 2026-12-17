# Pantry Pal

## Project title
**Pantry Pal — A lighter household shopping list**

## Problem statement
Household essentials often run out between shopping trips, and people forget what they need or buy duplicates because reminders live in separate notes or in their heads. Pantry Pal gives a household one simple list to capture low-stock items and check them off while shopping.

## Target users and purpose
- **Target users:** Individuals, couples, roommates, and families who share grocery or household shopping.
- **Purpose:** Make it quick to record what is running low, organize it, and keep track of what has already been bought.

## Features
1. Add shopping items with a quantity, category, and estimated price.
2. Mark items bought, assign them to a household member, and keep a local purchase history.
3. Search the list, clear bought items, and view the list grouped by store aisle.
4. Set a shopping budget and see an estimated total and progress bar.
5. Get restock prompts for items bought repeatedly (after enough purchase history is recorded).
6. Add fridge ingredients and expiry dates, see which items need using soon, and get simple meal ideas based on matching ingredients.
7. Save shopping items, fridge ingredients, and budget in browser localStorage.

## Wireframe
```text
┌───────────────────────────────────────────────────────┐
│ pantry pal                                YOUR LIST  J │
├───────────────────────────────────────────────────────┤
│  A LITTLE MORE IN SYNC            [illustration]       │
│  Good things                                         │
│  start at home.                                       │
│  Your shared list for things running low.             │
├───────────────────────────────────────────────────────┤
│  THE HOUSEHOLD LIST                  [Search] [Clear] │
│  Shopping list  3                                     │
│  [+] What do you need? [Qty] [Category] [Add item]    │
│                                                       │
│  TO PICK UP                           A SMALL REMINDER│
│  [ ] Item       Qty       Category     Helpful note   │
│  [ ] Item       Qty       Category                    │
│  [ ] Item       Qty       Category                    │
│  ✓ ALL DONE  (completed items, collapsible)           │
├───────────────────────────────────────────────────────┤
│  Saves on this device                  MADE FOR DAILY │
└───────────────────────────────────────────────────────┘
```

## Technology choices
- **React** for the interactive interface and reusable item rows.
- **Vite** for local development and production builds.
- **CSS** for a responsive layout and custom visual design.
- **Browser localStorage** for a lightweight, no-account first version of persistence.
- **Lucide React** for consistent interface icons.

## Run locally
Install Node.js, then run `npm install` and `npm run dev` in this folder. The app opens at the local URL printed by Vite.

## Current scope
The app includes a working shopping list, expiry tracker, basic ingredient-based meal suggestions, purchase-history restock prompts, item assignments, budget estimate, and aisle grouping. Items are stored only in the current browser on this device; the household assignments are local labels and do not sync across devices. Recipe suggestions are simple matches rather than generated or nutrition-checked advice.
