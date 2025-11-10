# Diligent Commerce

A production-ready ecommerce web application featuring a modern React frontend, an Express.js API layer, and a MongoDB Atlas data store. Users can explore curated products, view product details, and manage their shopping cart with persistent state across sessions.

## Tech stack

- **Frontend**: React 18, React Router 6, Vite, Tailwind CSS
- **Backend**: Node.js, Express.js, MongoDB with Mongoose
- **State management**: React Context with reducer-based cart state persisted to `localStorage`

## Getting started

### Prerequisites

- Node.js 18+
- npm 9+
- A MongoDB Atlas cluster (or compatible MongoDB deployment)

### Backend setup

1. Navigate to the backend workspace and install dependencies:

   ```bash
   cd backend
   npm install
   ```

2. Create a `.env` file using the provided template:

   ```bash
   cp .env.example .env
   ```

   Provide the MongoDB Atlas credentials that were provisioned for the project. The template supports either discrete credentials (`MONGODB_USER`, `MONGODB_PASSWORD`, `MONGODB_HOST`, etc.) or a full `MONGODB_URI`. Optionally customize the server `PORT` and allowed `CORS_ORIGIN` values (comma separated).

3. Seed the database with sample catalog data (optional but recommended for local development):

   ```bash
   npm run seed
   ```

4. Start the API server:

   ```bash
   npm run dev
   ```

   The Express server exposes REST endpoints under `http://localhost:5000/api`.

   > **Note:** The seed script provisions the category hierarchy before inserting products so the catalog relationships mirror production data.

### Frontend setup

1. Open a new terminal, move into the frontend workspace, and install dependencies:

   ```bash
   cd frontend
   npm install
   ```

2. Create a `.env` file for frontend configuration:

   ```bash
   cp .env.example .env
   ```

   Ensure `VITE_API_BASE_URL` points to your running backend (`http://localhost:5000/api` by default).

3. Launch the Vite development server:

   ```bash
   npm run dev
   ```

   The UI is available at `http://localhost:5173` and proxies API requests to the backend during development.

### Production build

- Build the frontend assets:

  ```bash
  cd frontend
  npm run build
  ```

  The optimized output is generated in `frontend/dist` and can be served by any static hosting provider.

- Deploy the backend with the environment variables configured for your production MongoDB Atlas instance. The backend is ready for platforms such as Render, Railway, or Heroku. Ensure the `CORS_ORIGIN` includes your production frontend domain.

## API overview

- `GET /api/health` – Service health check.
- `GET /api/products` – Returns all products with optional `category` (category slug) and `search` filters.
- `GET /api/products/:slugOrId` – Returns a single product by slug or MongoDB identifier.
- `GET /api/categories` – Lists product categories.

## Data models

The MongoDB models cover all core ecommerce entities:

- `users` – name, unique lowercase email, optional password hash, role, address, and timestamps.
- `categories` – name, slug, description, and timestamps.
- `products` – title, slug, descriptions, price, currency, category reference, image gallery, stock, variants, brand, rating metadata, and timestamps.
- `carts` – session or user scoped items that mirror order line items.
- `orders` – user reference, purchased items, financial breakdown, shipping address, payment metadata, status, and timestamps.

## Project structure

```
.
├── backend
│   ├── package.json
│   └── src
│       ├── app.js
│       ├── config
│       ├── models
│       ├── routes
│       ├── seed
│       └── server.js
└── frontend
    ├── index.html
    ├── package.json
    └── src
        ├── App.jsx
        ├── components
        ├── context
        ├── pages
        ├── services
        └── styles
```

## Scripts

- `backend`:
  - `npm run dev` – Start the backend in watch mode.
  - `npm start` – Start the backend in production mode.
  - `npm run seed` – Seed MongoDB with demo products.
- `frontend`:
  - `npm run dev` – Launch the Vite dev server.
  - `npm run build` – Build a production bundle.
  - `npm run preview` – Preview the production build locally.

## License

This project is released under the MIT License.
