# TOBI — AI Meal Planner

A mobile-first AI-powered meal planning and grocery management app for college students. Built with React, TypeScript, and Express.

## Concept

TOBI helps students like Emma plan affordable weekly meals, generate grocery lists, and compare prices across nearby stores. The app combines AI meal planning, cost-aware recipe recommendations, and multi-store grocery optimization.

## Architecture

- **Frontend**: React 18 + TypeScript, Vite, Tailwind CSS, Shadcn UI, Wouter (routing), TanStack Query
- **Backend**: Express 5, TypeScript
- **Storage**: In-memory (MemStorage) — 153 NYT Cooking recipes from JSON (server/data/nyt_recipes.json), empty meal plan/grocery on start
- **Shared**: Drizzle + Zod schema types shared between client and server

## Project Structure

```
client/src/
  pages/
    Chat.tsx          - AI chat assistant (TOBI) with simulated smart responses
    MealPlan.tsx      - Weekly meal plan grid (Mon–Sun, Breakfast/Lunch/Dinner)
    Recipes.tsx       - Recipe browser with filters (diet, meal type, time)
    RecipeDetail.tsx  - Full recipe view: ingredients by store, steps, nutrition, add to plan
    GroceryList.tsx   - Auto-compiled grocery list organized by store with check-off
    Stores.tsx        - Nearby store comparison with interactive Leaflet map + savings calculator
    Profile.tsx       - User profile with photo upload, stats, budget slider, diet/allergy/store tabs
  components/
    BottomNav.tsx     - 5-tab bottom navigation (Chat/Meal Plan/Recipes/Grocery/Profile)
    LeafletMap.tsx    - Leaflet map component loaded via CDN (no npm), store pins + Notre Dame marker
  lib/
    queryClient.ts    - TanStack Query client config
server/
  routes.ts           - REST API + AI response generator (keyword-matching)
  storage.ts          - IStorage interface + MemStorage with seed data (8 recipes, 15 grocery items)
shared/
  schema.ts           - Drizzle table definitions (profiles, recipes, mealPlan, groceryItems, chatMessages)
```

## Key Features

1. **AI Chat (TOBI)** — keyword-aware responses for meal planning, budgeting, dietary needs
2. **Weekly Meal Plan** — interactive plan with budget tracking
3. **Recipe Library** — 8 seed recipes with cost, nutrition, steps, store-organized ingredients
4. **Grocery List** — 15 items pre-seeded, organized by store, with check-off and progress bar
5. **Store Comparison** — fake map + savings calculation for Aldi, Trader Joe's, Meijer
6. **Profile** — budget slider, dietary toggles, allergy tags, preferred stores, max stores

## Design Language

- Primary: `#2D6A4F` (forest green) / `#52B788` (light green)
- Accent: `#F4A261` (warm amber for favorites)
- Background: `#F7F9F7`
- Cards: white with `#e8f0ea` border
- Mobile-first (390px max-width with phone shell on desktop)
- Clean minimal style matching Figma: white headers, Inter font, border-bottom separators

## Running

```bash
npm run dev
```

Server starts on port 5000. API prefix: `/api/`.
