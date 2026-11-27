<div align="center">

# 🛍️ Trendora

**A full-stack e-commerce clothing store with a customer storefront and a separate admin panel.**

[Live Demo](https://trendora-faiz-x1.vercel.app) · [Admin Panel]([your admin link]) · [Report a Bug](https://github.com/Faizan0916/Trendora/issues)

</div>

---

## 📸 Screenshots

| Home | Collection |
|------|------------|
| ![Home](screenshots/home.png) | ![Collection](screenshots/collection.png) |

| Product | Admin Panel |
|---------|-------------|
| ![Product](screenshots/product.png) | ![Admin](screenshots/admin.png) |

> Create a `screenshots` folder in the repo and upload your images with these names.

---

## ✨ Features

### Customer Store
- Browse products with category filters (Men, Women, Kids) and type filters (Topwear, Bottomwear, Winterwear)
- Search products and sort by price
- Product pages with image gallery and size selection
- Shopping cart with live total
- User sign-up and login
- Checkout with [Cash on Delivery / Stripe (test mode) / Razorpay]
- Order history and tracking
- Responsive design for mobile and desktop

### Admin Panel
- Secure admin login
- Add new products with images, price, category and sizes
- View and delete products
- View all orders and update their status

---

## 🛠️ Tech Stack

| Area | Technologies |
|------|--------------|
| Frontend | React, Vite, Tailwind CSS, React Router |
| Backend | Node.js, Express |
| Database | MongoDB (Mongoose) |
| Authentication | JWT |
| Image Storage | [Cloudinary] |
| Payments | [Stripe / Razorpay, test mode] |
| Deployment | Vercel (frontend), [Render / Railway] (backend) |

---

## 📁 Project Structure

```
Trendora/
├── frontend/   # Customer storefront (React + Vite)
├── admin/      # Admin dashboard (React + Vite)
└── backend/    # REST API (Node + Express + MongoDB)
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18 or newer
- A MongoDB database (local or MongoDB Atlas)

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
Create a `.env` file in `backend/`:
```env
PORT=4000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
ADMIN_EMAIL=your_admin_email
ADMIN_PASSWORD=your_admin_password
# Add your image storage and payment keys here
```
Start the server:
```bash
npm run server
```

### 3. Set up the frontend
```bash
cd ../frontend
npm install
```
Create a `.env` file in `frontend/`:
```env
VITE_BACKEND_URL=http://localhost:4000
```
Start the app:
```bash
npm run dev
```

### 4. Set up the admin panel
```bash
cd ../admin
npm install
```
Create a `.env` file in `admin/`:
```env
VITE_BACKEND_URL=http://localhost:4000
```
Start it:
```bash
npm run dev
```

> Your scripts might be named differently. Check `package.json` in each folder.

---

## 🔐 Environment Variables

Never commit `.env` files. They are already listed in `.gitignore`.

---

## 🧠 What I Learned

- Building a full-stack app with separate storefront, admin and API
- Managing state in React with Context API
- Debugging real issues, such as filters that returned blank results because of missing `useEffect` dependencies and mismatched data values
- Connecting a frontend to a REST API and deploying to production

---

## 🔮 Future Improvements

- Product reviews and ratings
- Wishlist
- Discount codes and newsletter integration
- Email notifications for orders

---

## 🤝 Contributing

Suggestions and feedback are welcome. Open an issue or submit a pull request.

---

## 👤 Author

**Faizan Ahmad Ansari**
- GitHub: [@Faizan0916](https://github.com/Faizan0916)
- LinkedIn: [your LinkedIn link]

⭐ If you like this project, please give it a star!
