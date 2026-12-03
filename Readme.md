# FreshBasket

FreshBasket is a responsive, front-end grocery marketplace interface for browsing organic and farm-fresh products. It is built as a single HTML page with embedded CSS and JavaScript.

## Features

- Live product search and search suggestions
- Category filters and organic-only filtering
- Product sorting
- Product quick-view modal with nutrition details
- Shopping cart with quantity controls
- Free-delivery progress indicator
- Promo-code support with `FRESH20`
- Wishlist with move-to-basket actions
- Responsive desktop and mobile navigation
- Promotional countdown timer
- Newsletter and profile UI
- Checkout confirmation modal
- Toast notifications

The page ships with 12 sample grocery products in a JavaScript dataset.

## Demo

Open `study.html` directly in a modern browser. No build process or package installation is required.

For a local HTTP server, use one of the following commands from the project folder:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000/study.html`.

Alternatively:

```powershell
npx serve .
```

## Project Structure

```text
freshbasket/
|-- study.html
`-- Readme.md
```

All HTML, CSS, sample product data, and application logic are contained in `study.html`.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Bootstrap 5.3
- Bootstrap Icons
- Google Fonts
- Unsplash product images

## Usage

### Shopping

1. Browse or search the product catalog.
2. Filter by category or enable the organic-only switch.
3. Sort products by featured status, price, rating, or name.
4. Select a product card to open quick-view details.
5. Use **Add to Basket** or the quantity controls to update the cart.

### Promo Code

Apply `FRESH20` in the cart drawer to receive 20% off the cart subtotal.

### Delivery

The cart includes a $4.99 delivery fee. Delivery becomes free when the subtotal reaches $35.00.

### Checkout

Checkout is a front-end demonstration. Selecting the checkout button opens an order confirmation modal and clears the current cart. No payment is processed and no order is sent to a server.

### Wishlist

Use the heart icon on a product to save or remove it from the wishlist. Saved items can be moved back into the cart from the wishlist drawer.

## State and Persistence

Cart, wishlist, and filter data are stored in memory only. Refreshing the browser restores the initial demo state:

- 2 items in the cart
- 2 items in the wishlist
- All categories selected
- Organic-only filtering disabled

There is no database, authentication service, API, or browser storage integration.

## Customization

Edit the `GROCERY_PRODUCTS` array inside `study.html` to change product names, prices, categories, images, descriptions, nutrition values, or availability.

Design colors and typography are defined in the CSS `:root` variables near the top of `study.html`.

## Browser Notes

An internet connection is required for Bootstrap, Bootstrap Icons, Google Fonts, and the Unsplash image assets to load. Most features also require a modern browser with JavaScript enabled.
