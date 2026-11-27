<div align="center">

# 🛍️ Trendora

**A full-stack e-commerce platform with a customer storefront, REST API and admin dashboard.**

[![Live Demo](https://img.shields.io/badge/Live-Demo-black?style=for-the-badge&logo=vercel)](https://trendora-fqq3.vercel.app/)
![Status](https://img.shields.io/badge/status-active-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

[Live Demo](https://trendora-fqq3.vercel.app/) · [Report a Bug](https://github.com/Faizan0916/Trendora/issues) · [Request a Feature](https://github.com/Faizan0916/Trendora/issues)

</div>

---

## 📖 About

**Trendora** is a modern online shopping experience split into three independent apps:

| App | Purpose |
| --- | --- |
| `frontend/` | Customer-facing storefront: browse products, cart, checkout |
| `admin/` | Admin dashboard: manage products, orders and users |
| `backend/` | REST API, authentication and database layer |

Built as a hands-on, real-world project to practise full-stack architecture, API design and deployment.

## 📸 Screenshots

> Add screenshots here (store them in a `docs/` or `assets/` folder).

| Home | Product Page |
| --- | --- |
| ![Home](docs/home.png) | ![Product](docs/product.png) |

| Cart / Checkout | Admin Dashboard |
| --- | --- |
| ![Cart](docs/cart.png) | ![Admin](docs/admin.png) |

## ✨ Features

**Storefront**
- 🔐 User registration and login (JWT authentication)
- 🛒 Cart with add / remove / update quantity
- 🔎 Product browsing, categories and search
- 📦 Order placement and order history
- 📱 Fully responsive design
- 📨 Contact page

**Admin Panel**
- ➕ Add, edit and delete products
- 🖼️ Product image upload
- 📋 View and manage orders
- 👥 User management

## 🧰 Tech Stack

> Update this table so it matches exactly what the project uses.

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS / CSS |
| Admin | React, Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose) |
| Auth | JSON Web Tokens (JWT), bcrypt |
| Deployment | Vercel |

## 📂 Project Structure

```text
Trendora/
├── admin/        # Admin dashboard (React)
├── backend/      # Express API, models, routes, controllers
├── frontend/     # Customer storefront (React)
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm (or yarn)
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### 1. Clone the repository

```bash
git clone https://github.com/Faizan0916/Trendora.git
cd Trendora
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:

```env
PORT=4000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
# Add any other keys you use (Cloudinary, payment gateway, etc.)
```

Start the server:

```bash
npm run dev
```

### 3. Set up the frontend

```bash
cd ../frontend
npm install
```

Create a `.env` file inside `frontend/`:

```env
VITE_BACKEND_URL=http://localhost:4000
```

```bash
npm run dev
```

### 4. Set up the admin panel

```bash
cd ../admin
npm install
```

Create a `.env` file inside `admin/`:

```env
VITE_BACKEND_URL=http://localhost:4000
```

```bash
npm run dev
```

| App | Default URL |
| --- | --- |
| Backend API | http://localhost:4000 |
| Frontend | http://localhost:5173 |
| Admin | http://localhost:5174 |

## 🔌 API Overview

> Adjust the routes to match your backend.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/user/register` | Register a new user |
| `POST` | `/api/user/login` | Log in and receive a token |
| `GET` | `/api/product/list` | Get all products |
| `POST` | `/api/product/add` | Add a product (admin) |
| `POST` | `/api/cart/add` | Add item to cart |
| `POST` | `/api/order/place` | Place an order |

## ☁️ Deployment

- **Frontend / Admin:** deployed on [Vercel](https://vercel.com/). Set `VITE_BACKEND_URL` to your production API URL in the project's environment variables.
- **Backend:** deploy on Vercel, Render or Railway, and set the same variables as in your local `.env`.

## 🗺️ Roadmap

- [ ] Online payment integration
- [ ] Product reviews and ratings
- [ ] Wishlist
- [ ] Order tracking and email notifications
- [ ] Unit and integration tests

## 🤝 Contributing

Contributions, issues and feature requests are welcome.

1. Fork the project
2. Create your branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

## 👨‍💻 Author

**Faizan Ahmad Ansari**
CSE (Data Science) student at Jamia Millia Islamia

- GitHub: [@Faizan0916](https://github.com/Faizan0916)
- Portfolio: [faizanahmadansari.dev](https://faizanahmadansari.dev)

---

<div align="center">

⭐ If you like this project, give it a star!

</div>
