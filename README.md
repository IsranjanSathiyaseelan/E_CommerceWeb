# E_CommerceWeb

**Full-stack MERN e-commerce app with:**

- Customer storefront (React + Vite + Tailwind CSS)
- Seller/admin product and order management
- Node.js + Express API with MongoDB
- Image upload support via Cloudinary

[Tech Stack](#tech-stack) · [Install](#1-clone-and-install) · [Environment](#2-environment-variables) · [Run](#3-run-the-app) · [API](#api-base-and-main-routes) · [Troubleshooting](#common-setup-issues) · [Production](#production-notes)

---

## Tech Stack

| Area | Technologies |
|---|---|
| **Frontend** | ![React 19](https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite 6](https://img.shields.io/badge/Vite%206-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS 4](https://img.shields.io/badge/Tailwind%20CSS%204-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white) ![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=gsap&logoColor=black) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![Express 5](https://img.shields.io/badge/Express%205-000000?style=flat-square&logo=express&logoColor=white) ![MongoDB (Mongoose)](https://img.shields.io/badge/MongoDB%20(Mongoose)-47A248?style=flat-square&logo=mongodb&logoColor=white) ![JWT auth](https://img.shields.io/badge/JWT%20auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Cookies](https://img.shields.io/badge/Cookies-8B5E3C?style=flat-square) ![Multer](https://img.shields.io/badge/Multer-FF6600?style=flat-square) |
| **Media** | ![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white) |

## Project Structure

```text
E_CommerceWeb/
├── client/   # React frontend
└── server/   # Express API
```

## Prerequisites

- Node.js 18+
- npm 9+
- MongoDB connection string (Atlas or local)
- Cloudinary account (for product image upload)

---

## 1) Clone And Install

```bash
git clone <your-repo-url>
cd E_CommerceWeb

# Install frontend deps
cd client
npm install

# Install backend deps
cd ../server
npm install
```

## 2) Environment Variables

Create these files:

- `server/.env`
- `client/.env`

### `server/.env`

```env
PORT=4000
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-url>
JWT_SECRET=your_super_secret_jwt_key

SELLER_EMAIL=seller@example.com
SELLER_PASSWORD=your_seller_password

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# optional
NODE_ENV=development
```

> [!NOTE]
> - The app connects to `${MONGODB_URI}/greencart`, so keep `MONGODB_URI` as the base URI.
> - In production, cookie behavior changes based on `NODE_ENV`.

### `client/.env`

```env
VITE_BACKEND_URL=http://localhost:4000
VITE_CURRENCY=$
```

## 3) Run The App

Open two terminals.

### Terminal 1: Backend

```bash
cd server
npm run server
```

Backend runs at `http://localhost:4000`.

### Terminal 2: Frontend

```bash
cd client
npm run dev
```

Frontend runs at `http://localhost:5173`.

---

## Available Scripts

### Client (`client/package.json`)

| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview build |
| `npm run lint` | Run ESLint |

### Server (`server/package.json`)

| Command | Description |
|---|---|
| `npm run server` | Start backend with Nodemon |
| `npm start` | Start backend with Node |

## API Base And Main Routes

Base URL: `http://localhost:4000`

| Route | Description |
|---|---|
| `/api/user` | register, login, auth check, logout |
| `/api/seller` | seller login/auth/logout |
| `/api/product` | add/list/product-by-id/stock update |
| `/api/cart` | update cart |
| `/api/address` | add/get addresses |
| `/api/order` | COD order, user orders, seller orders |

---

## Common Setup Issues

| Issue | What to check |
|---|---|
| **CORS error** | Make sure frontend is running on `http://localhost:5173`.<br/>Server currently allows `http://localhost:5173`. |
| **Auth not persisting** | Ensure `VITE_BACKEND_URL` is correct.<br/>Keep `axios.defaults.withCredentials = true` behavior intact. |
| **MongoDB not connecting** | Check `MONGODB_URI` value and network/IP allow list in Atlas. |
| **Cloudinary upload failing** | Verify all three Cloudinary env vars. |

## Production Notes

> [!IMPORTANT]
> - Set `NODE_ENV=production` on server.
> - Update CORS allowlist in `server/server.js` to include your deployed frontend URL.
> - Set `VITE_BACKEND_URL` to deployed API URL.
> - Use secure secrets (JWT and database credentials) via hosting provider environment settings.
