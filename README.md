# Nova Market – E-Commerce Product Catalog & Shopping Cart

Nova Market is a responsive front-end e-commerce demonstration built to practise product data fetching, category filtering, cart state management, quantity calculations, and a slide-out shopping cart.

## Features

- Fetches product information from FakeStoreAPI.
- Displays product images, names, categories, prices, ratings, and review counts.
- Filters products by category: Electronics, Jewelry, Men's Clothing, and Women's Clothing.
- Searches products by title or category.
- Adds products to a shopping cart.
- Increases and decreases product quantities.
- Removes products from the cart.
- Persists cart contents using browser `localStorage`.
- Calculates subtotal, shipping, estimated tax, and total.
- Includes a slide-out cart drawer and a simulated checkout confirmation.
- Responsive product grid for desktop and mobile screens.
- Handles API/network errors with a user-facing message.

## Technologies Used

- HTML5
- CSS3 (Grid and Flexbox)
- JavaScript (ES6+)
- Fetch API and async/await
- FakeStoreAPI
- Browser localStorage

## Getting Started

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` using the Live Server extension, or open it in a modern browser.
4. Ensure you have an internet connection so the app can fetch products from FakeStoreAPI.
5. Browse the catalog, filter/search products, and add items to your cart.

## Cart Calculations

- **Subtotal:** Sum of product prices multiplied by quantities.
- **Shipping:** Free for an empty cart or subtotal of ₹2,500 and above; otherwise a demo flat fee of ₹99.
- **Estimated tax:** 5% of the subtotal.
- **Total:** Subtotal + shipping + estimated tax.

The API returns prices in USD. This demo displays an approximate INR conversion using a fixed illustrative rate of ₹83 per USD; it is not a live exchange rate.

## Checkout Notice

Checkout is simulated for demonstration purposes only. No payment information is collected and no real order is placed.

## API

Product data is retrieved from [FakeStoreAPI](https://fakestoreapi.com/products).

## Project Structure

```text
nova-market-ecommerce/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Author

Grace Seleucia P.

## Purpose

Created as a web development project for learning and internship practice.
