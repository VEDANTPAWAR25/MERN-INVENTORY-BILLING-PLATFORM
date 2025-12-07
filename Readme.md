# Inventory & Billing Management Platform (MERN)

A Inventory Management application (React + Redux frontend, Express + MongoDB backend).

---

## Tech stack

- Frontend: React 18, React Router, Redux Toolkit, react-hook-form, Tailwind + DaisyUI, Vite  
  Files: [Frontend/package.json](Frontend/package.json), [Frontend/vite.config.js](Frontend/vite.config.js)
- Backend: Node.js, Express, Mongoose, JWT auth, cookie-based sessions  
  Files: [Backend/package.json](Backend/package.json), [Backend/index.js](Backend/index.js)
- Database: MongoDB Atlas (URI via .env)  
  DB connect: [Backend/Db/index.js](Backend/Db/index.js)
- PDF invoice: @react-pdf/renderer (used in frontend)  
  Frontend PDF component: [Frontend/src/Components/Modal/ModalInvoice.jsx](Frontend/src/Components/Modal/ModalInvoice.jsx)

---

## Project structure (key files)

- Root
  - Readme.md (this file)
- Backend/
  - [index.js](Backend/index.js) — server entry
  - [.env.example](Backend/.env.example) — environment variables template
  - [Db/index.js](Backend/Db/index.js) — mongoose connection
  - [Routes/route.js](Backend/Routes/route.js) — all API routes
  - Controllers:
    - [`registerController`, `loginController`, `logoutController`, `getUserController`](Backend/Controllers/authController.js)
    - [`getProductsController`, `insertProductController`, `updateProductController`, `deleteProductController`](Backend/Controllers/productController.js)
    - [`getSalesController`, `createNewSaleController`, `deleteSaleController`](Backend/Controllers/salesController.js)
  - Models:
    - [Backend/Models/userModel.js](Backend/Models/userModel.js)
    - [Backend/Models/productModal.js](Backend/Models/productModal.js)
    - [Backend/Models/salesModal.js](Backend/Models/salesModal.js)
- Frontend/
  - [package.json](Frontend/package.json) — dev & build scripts
  - [vite.config.js](Frontend/vite.config.js) — dev server proxy to backend
  - [index.html](Frontend/index.html)
  - [src/main.jsx](Frontend/src/main.jsx) — router + redux provider
  - [src/App.jsx](Frontend/src/App.jsx) — app wrapper and theme init
  - [src/utils/baseurl.js](Frontend/src/utils/baseurl.js) — base API url used by frontend
  - Redux store: [Frontend/src/Redux/Store.js](Frontend/src/Redux/Store.js)
  - Pages & Components: [Frontend/src/Pages](Frontend/src/Pages), [Frontend/src/Components](Frontend/src/Components)

---

## Environment variables

Copy and edit backend `.env` from the example:

- File: [Backend/.env.example](Backend/.env.example)

Required:
- MONGODB_URI — MongoDB connection string (without DB name; backend app appends DB_NAME)
- JWT_SECRET_KEY — secret used to sign tokens
- CORS_ORIGIN — frontend origin allowed (e.g. `http://localhost:5173`)

Example (.env):
MONGODB_URI=YOUR_MONGO_URI  
JWT_SECRET_KEY=YOUR_SECRET  
CORS_ORIGIN=http://localhost:5173

Note: The backend uses `DB_NAME` constant from [Backend/constants.js](Backend/constants.js) and connects to `${MONGODB_URI}/${DB_NAME}` in [Backend/Db/index.js](Backend/Db/index.js).

---

## How to run (development)

1. Backend
   - Open terminal in `Backend/`
   - Install dependencies
     ```sh
     cd Backend
     npm install
     ```
   - Create [.env](http://_vscodecontentref_/0) (see Backend/.env.example)
   - Start server (nodemon configured)
     ```sh
     npm start
     ```
   - Server default port: `8000` (set via [process.env.PORT](http://_vscodecontentref_/1) in Backend/index.js)
   - API base path used by frontend: `/api` — routes defined in [route.js](http://_vscodecontentref_/2)

2. Frontend
   - Open terminal in [Frontend](http://_vscodecontentref_/3)
   - Install dependencies
     ```sh
     cd Frontend
     npm install
     ```
   - Start dev server
     ```sh
     npm run dev
     ```
   - Vite dev server will typically run at `http://localhost:5173` (see Frontend/vite.config.js)
   - Frontend calls backend via src/utils/baseurl.js. Vite proxy forwards `/api` to `http://localhost:8000/`.

---

## Important runtime notes

- Authentication:
  - Login sets a cookie [token](http://_vscodecontentref_/4) (see Backend/Controllers/authController.js). The backend protected routes use [authMiddleware](http://_vscodecontentref_/5) (Backend/Middleware/authMiddleware.js).
  - Frontend sends requests with [credentials: 'include'](http://_vscodecontentref_/6) to include the cookie (see multiple frontend fetch calls, e.g. Frontend/src/Pages/Dashboard/Dashboard.jsx).

- CORS:
  - CORS origin is controlled by [CORS_ORIGIN](http://_vscodecontentref_/7) (.env) and configured in [index.js](http://_vscodecontentref_/8). Make sure it matches the frontend dev URL.

- Database:
  - Products and sales are associated with a User model (see Backend/Models/userModel.js). Product and Sale documents reference their owning user.

---

## Useful scripts

- Backend:
  - start: `node .\index.js` (runs `nodemon index.js`) — see [package.json](http://_vscodecontentref_/9)

- Frontend:
  - dev: `npm run dev` — starts Vite dev server (see Frontend/package.json)
  - build: `npm run build`
  - preview: `npm run preview`

---

## Common troubleshooting

- "Unauthorized" responses: ensure the cookie is set and frontend requests use [credentials: 'include'](http://_vscodecontentref_/10). Check cookie in browser devtools.
- DB connect errors: verify [MONGODB_URI](http://_vscodecontentref_/11) and network access to Atlas. See [index.js](http://_vscodecontentref_/12).
- Proxy issues: verify [vite.config.js](http://_vscodecontentref_/13) proxy target (Frontend/vite.config.js) and backend running on port 8000.
- Port conflicts: change PORT in backend [.env](http://_vscodecontentref_/14) or Vite host port.

---

## Quick overview of core endpoints

- Auth:
  - POST /api/register — registerController
  - POST /api/login — loginController
  - GET /api/logout — logoutController
  - GET /api/getUser — getUserController (protected)

- Products (protected):
  - GET /api/products — getProductsController
  - POST /api/insert — insertProductController
  - POST /api/update — updateProductController
  - POST /api/delete — deleteProductController

- Sales (protected):
  - GET /api/getsales — getSalesController
  - POST /api/createsales — createNewSaleController
  - POST /api/deletesales — deleteSaleController

Routes are wired in [route.js](http://_vscodecontentref_/15).

---

## References (core files)

- Backend entry: [index.js](http://_vscodecontentref_/16)  
- Backend routes: [route.js](http://_vscodecontentref_/17)  
- Auth controllers: [authController.js](http://_vscodecontentref_/18)  
- Product controllers: [productController.js](http://_vscodecontentref_/19)  
- Sales controllers: [salesController.js](http://_vscodecontentref_/20)  
- Models: [userModel.js](http://_vscodecontentref_/21), [productModal.js](http://_vscodecontentref_/22), [salesModal.js](http://_vscodecontentref_/23)  
- DB connect: [index.js](http://_vscodecontentref_/24)  
- Frontend entry: [main.jsx](http://_vscodecontentref_/25)  
- Frontend API base url: [baseurl.js](http://_vscodecontentref_/26)  
- Redux store: [Store.js](http://_vscodecontentref_/27)

---

If any specific section should be expanded (setup troubleshooting, deployment, or adding tests), indicate which one.