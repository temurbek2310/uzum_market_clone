<h1 align="center">Uzum Market clone</h1>

<p align="center">A practice copy of the Uzum Market storefront, built with React to learn routing, components and state.</p>

<p align="center"><b><a href="https://uzum-market-eta.vercel.app">Open the live site</a></b></p>

<p align="center"><a href="https://uzum-market-eta.vercel.app"><img src="docs/preview.jpg" width="100%" alt="Storefront with a category bar, a promotional banner and a product row"></a></p>

> [!NOTE]
> This is a learning project. It is not connected to Uzum Market, and nothing can be bought here. The Uzum name, logo and images belong to their owner.

## Features

- Home page with a banner carousel and product cards
- Cart with a live item count
- Pages for favourites, orders, delivery points, careers and questions
- A custom "not found" page

Products come from a local JSON file, and the cart is cleared when the page reloads.

## Tech stack

React 18, Vite, React Router, styled-components and Splide.

## Run locally

```bash
git clone https://github.com/temurbek2310/uzum_market_clone.git
cd uzum_market_clone
npm install
npm run dev
```

## Project structure

```text
src/pages/        one folder per page
src/components/   header, footer, slider, products and pop-ups
src/imports/      shared images and menu data
```
