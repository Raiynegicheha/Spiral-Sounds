# Spiral Sounds

Spiral Sounds is a small full-stack demo of a classic vinyl storefront. An Express server exposes product, auth, and cart APIs backed by a SQLite database, while the `public/` folder serves static HTML/CSS/JS for browsing records, signing in, and managing a cart.

## Stack
- Node.js 18+ (ES modules)
- Express 4 with `express-session` for cookie-backed sessions
- SQLite via `sqlite`/`sqlite3`
- Vanilla JS front-end served statically from `public/`

## Repository Layout
```
controllers/   Route handlers for products, auth, cart, profile
db/            SQLite connection helper and database file
middleware/    Reusable Express middleware (e.g., auth guard)
public/        Static UI assets (HTML, CSS, JS, images)
routes/        Express routers mounted in server.js
server.js      App entry point (ports, middleware, router mounting)
```

## Prerequisites
- Node.js 18 or newer
- npm 9+ (ships with Node 18)
- Git (optional, for version control)

## Getting Started
1. **Install dependencies**
   ```sh
   npm install
   ```
2. **(Optional) Set environment variables**
   ```sh
   # Recommended for production/hosting
   set SPIRAL_SESSION_SECRET=your-long-random-string   # PowerShell
   # or
   export SPIRAL_SESSION_SECRET=your-long-random-string # bash/zsh
   ```
3. **Start the server**
   ```sh
   npm start
   ```
4. **Visit the app**
   - Browser: http://localhost:8000
   - Static pages are under `public/`; API endpoints live under `/api/*`.

The SQLite database (`database.db`) ships with seed data. If you need to inspect tables, run:
```sh
node logTable.js <tableName>
```

## API Overview
| Route | Method | Description |
| --- | --- | --- |
| `/api/products` | GET | List all products; supports `?genre=` or `?search=` query params |
| `/api/products/genres` | GET | Distinct genres for filtering |
| `/api/auth/register` | POST | Register new user (`name`, `email`, `username`, `password`) |
| `/api/auth/login` | POST | Log in with `username`/`password` |
| `/api/auth/logout` | GET | Destroy session |
| `/api/auth/me` | GET | Returns `{ isLoggedIn, name }` for current session |
| `/api/cart/add` | POST | (Auth) Add product to cart (`productId`) |
| `/api/cart/cart-count` | GET | (Auth) Aggregate quantity in cart |
| `/api/cart` | GET | (Auth) Full cart contents with product details |
| `/api/cart/:itemId` | DELETE | (Auth) Remove specific cart item |
| `/api/cart/all` | DELETE | (Auth) Empty the cart |

All cart routes are protected by `middleware/requireAuth.js`, which checks `req.session.userId`. The frontend uses `public/js/*` helpers to call these APIs.

## Development Tips
- Static assets auto-refresh when you reload the browser; the server must be restarted to pick up backend code changes.
- Use any SQLite browser or `sqlite3 database.db` to inspect/modify data during development.
- Sessions default to an in-memory store with a fallback secret; set `SPIRAL_SESSION_SECRET` in real deployments and consider replacing the session store for scalability.

## Deployment Notes
- Behind HTTPS, set `cookie.secure = true` in `server.js`.
- Provide a persistent SQLite volume or migrate to a managed database if you need multiple replicas.
- Consider serving `public/` via a CDN or reverse proxy, forwarding `/api/*` to the Node process.


