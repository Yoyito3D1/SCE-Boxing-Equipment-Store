# Boxing Equipment Store (React front end)

The React front end of an online shop for boxing gear: sign up and log in, browse and filter
gloves, boots, headgear, bags and pads, manage a cart, pay through **Stripe Checkout**, and see
your past orders. Every page talks to a REST API on `http://localhost:3000/api`; that back end is
not part of this repository.

University project, Universitat Rovira i Virgili (2024).

## Features

- Register and log in with email and password. The session lives in a cookie that the API sets;
  every protected page checks it with `POST /api/auth/validateToken` and sends you to the login page
  if it fails.
- Product catalogue with filters by brand (Leone, Venum, Nike, Everlast, Evo), type and a price
  slider (0 to 200 euros), plus a search by name.
- Product page with description, price, stock status and a quantity picker limited to the stock.
- Cart stored on the server: change quantities (never below 1), remove items, see line prices and
  the total.
- Checkout: the cart is turned into Stripe price IDs and quantities, the API creates a Stripe
  Checkout session, and the browser is redirected to Stripe's payment page. `public/success.html`
  and `public/cancel.html` are the return pages.
- Order history with the date, products, quantities, subtotals and total of each order.
- Logout from every page.

The interface text is in Catalan.

## How it works

```
 React app (this repo, port 4000)                       REST API (not in this repo, port 3000)
 ────────────────────────────────                       ──────────────────────────────────────
 pages/          LoginPage, RegisterPage                 /api/auth/login | register | logout | validateToken
                 ProductListPage, ProductDetailPage ──▶  /api/products?brand=&type=&minPrice=&maxPrice=
                 CartPage                                /api/products/:id, /api/products/search
                 OrderHistoryPage                        /api/cart, /api/cart/add | update | remove/:id
 services/       axios instance (withCredentials)        /api/shopping-cart/history
 components/     withAuth, Navbar, ProductFilter         /api/stripe/create-checkout-session ──▶ Stripe
```

1. `App.jsx` defines the routes with React Router. The catalogue, product, cart and history pages are
   wrapped in the `withAuth` higher-order component, which validates the session before showing them.
2. Pages call small service modules (`productService`, `cartService`, `authService`) that share one
   axios instance with `withCredentials: true`, so the session cookie goes with every request.
3. Changing a filter re-runs the product query; the API does the filtering.
4. At checkout, `CartPage` fetches each product to get its `stripePriceId`, posts the line items to
   the API, and follows the Stripe URL that comes back.

## Design decisions and what I learned

- **Cookie session.** The API sets a `token` cookie at login. Requests go out with
  `withCredentials: true`, and `withAuth` also sends it as a `Bearer` header to validate it, so
  nothing is kept in `localStorage`.
- **Route protection as a higher-order component.** `withAuth(Component)` wraps any page, so adding
  a protected route is one line in `App.jsx`.
- **Server-side cart and filtering.** The cart and the product filters live in the API, which keeps
  the front end thin and makes the cart survive a reload or a second device.
- **Payments delegated to Stripe.** The front end never handles card data: it only sends price IDs
  and quantities and redirects to Stripe's hosted page.
- **Material UI** (`@mui/material`) for the cards, filters and app bar, plus plain CSS files per page
  in `src/styles/`.

## Run it locally

Requirements: Node.js and npm, and the shop's API running on `http://localhost:3000` (not included).

```bash
npm install
npm start        # Create React App dev server; .env sets PORT=4000 -> http://localhost:4000
npm run build    # production build in build/
```

Without the API the login fails and the protected pages redirect to it. A `Dockerfile` is included
(Node 16), but it builds the app and then starts the dev server on port 4000.

## Project structure

```
src/
  App.jsx          routes
  pages/           login, register, product list, product detail, cart, order history
  components/      withAuth (route guard), Navbar, ProductFilter, Cart (product card)
  services/        axios instance and API calls per resource
  styles/          CSS per page
public/
  images/          product photos served at /images/...
  success.html     Stripe return page after payment
  cancel.html      Stripe return page after cancelling
```
