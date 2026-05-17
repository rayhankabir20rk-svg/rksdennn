# RKS Denim - Premium Clothing E-commerce Platform

A modern, luxury fashion e-commerce website built with React, Next.js, Node.js, Express, and MongoDB. Features a beautiful customer-facing storefront and a comprehensive admin dashboard.

## 🎯 Project Overview

**Website Type:** Fashion/Clothing Brand Online Store
**Design Style:** Minimal, luxury, modern UI with smooth animations
**Target:** Mobile-responsive, professional, premium aesthetic

---

## 📦 Project Structure

```
rksdennn/
├── backend/                 # Node.js + Express API
│   ├── models/             # MongoDB schemas
│   ├── routes/             # API endpoints
│   ├── controllers/        # Business logic
│   ├── middleware/         # Auth, validation
│   ├── config/             # Database config
│   ├── server.js           # Entry point
│   └── .env.example        # Environment template
│
├── frontend/               # React/Next.js Customer Site
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── pages/          # Pages (home, products, cart, checkout)
│   │   ├── lib/            # API calls, utilities
│   │   ├── styles/         # Global styles
│   │   └── public/         # Static assets
│   ├── package.json
│   └── .env.example
│
├── admin/                  # React/Next.js Admin Dashboard
│   ├── src/
│   │   ├── components/     # Admin UI components
│   │   ├── pages/          # Dashboard pages
│   │   ├── lib/            # API calls
│   │   └── hoc/            # Protected routes
│   ├── package.json
│   └── .env.example
│
├── docs/                   # Documentation
│   ├── API.md             # API documentation
│   ├── SETUP.md           # Setup instructions
│   └── FEATURES.md        # Features overview
│
└── package.json            # Root scripts
```

---

## ✨ **Customer Features**

### 🏠 Homepage
- Hero banner with call-to-action
- Featured products section
- New arrivals showcase
- 6 Product categories (Shirt, T-Shirt, Pant, Shoes, Watch, Accessories)
- Special offers & discounts section
- Customer testimonials
- Newsletter signup

### 🛍️ Shopping Experience
- **Product Catalog** with search & filtering
- **Product Details Page** with:
  - High-quality image gallery with zoom
  - Size options (S, M, L, XL)
  - Price & discount display
  - Stock availability indicator
  - Customer reviews & ratings
  - Related products
- **Shopping Cart** with:
  - Add/remove items
  - Quantity adjustment
  - Saved for later feature
- **Checkout Process**:
  - Order form (Name, Phone, Address)
  - Cash on Delivery (COD) payment
  - Order confirmation with details
  - Order tracking (future)

### 💎 Design & UX Features
- Minimal luxury design with black, white, premium accents
- Smooth animations & transitions
- Fully responsive (Mobile, Tablet, Desktop)
- Sticky navigation menu
- Fast page loads (optimized images)
- SEO optimized

### 📱 Social & Communication
- WhatsApp floating chat button
- Facebook page link
- Customer review section
- Contact information in footer
- Social media links

---

## 👨‍💼 **Admin Dashboard Features**

### 🔐 Authentication
- Secure admin login
- JWT token-based sessions
- Password encryption (bcryptjs)
- Session management

### 📊 Dashboard
- Sales analytics with key metrics
- Order statistics (Total, Pending, Processing, Shipped, Delivered)
- Revenue tracking
- Recent orders widget
- Traffic insights

### 📦 Product Management
- Create new products with:
  - Name, description, price
  - Multiple images upload
  - Size options
  - Stock quantity
  - Category assignment
  - Discount/offer settings
  - Featured product toggle
- Edit existing products
- Delete products (with confirmation)
- Bulk operations (future)
- Stock management with low-stock alerts

### 📋 Order Management
- View all customer orders
- Order details (items, customer info, shipping address)
- Update order status:
  - Pending → Processing → Shipped → Delivered
  - Mark as Cancelled
- Print invoice (future)
- Export orders (future)

### 🏷️ Category Management
- Create/edit/delete categories
- Organize product collections
- Category-wise inventory view

### 🎨 Banner Management
- Upload homepage banners
- Set banner images & text
- Schedule banner display (future)

### 📈 Analytics & Reports
- Sales trends (daily, weekly, monthly)
- Top selling products
- Customer insights
- Revenue reports
- Order status breakdown

---

## 🚀 **Technology Stack**

| Component | Technology |
|-----------|-----------|
| **Frontend Framework** | React 18 + Next.js 14 |
| **Backend Framework** | Node.js + Express.js |
| **Database** | MongoDB |
| **Styling** | Tailwind CSS |
| **State Management** | Zustand |
| **Authentication** | JWT (jsonwebtoken) |
| **Password Hashing** | bcryptjs |
| **File Uploads** | Multer |
| **API Client** | Axios |
| **Icons** | React Icons |
| **Notifications** | React Hot Toast |
| **Form Validation** | Zod |
| **Deployment** | Vercel (frontend), Railway/Render (backend) |

---

## 🛠️ **Installation & Setup**

### Prerequisites
- Node.js 16+ and npm
- MongoDB Atlas account
- Git

### Step 1: Clone Repository
```bash
git clone https://github.com/rayhankabir20rk-svg/rksdennn.git
cd rksdennn
```

### Step 2: Install Dependencies
```bash
# Install root dependencies
npm install

# Or install all packages
npm run install-all
```

### Step 3: Environment Setup

**Backend (.env)**
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=5000
NODE_ENV=development
ADMIN_EMAIL=admin@example.com
```

**Frontend (.env.local)**
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_APP_NAME=RKS Denim
```

**Admin (.env.local)**
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_APP_NAME=RKS Admin
```

### Step 4: Start Development Servers

**Option A: Start All Servers**
```bash
npm run dev
```

**Option B: Start Individually**
```bash
# Terminal 1 - Backend
cd backend && npm run dev

# Terminal 2 - Frontend
cd frontend && npm run dev

# Terminal 3 - Admin
cd admin && npm run dev
```

### Access Points
- **Customer Site**: http://localhost:3000
- **Admin Dashboard**: http://localhost:3001
- **API Server**: http://localhost:5000

---

## 📚 **API Documentation**

### Base URL
```
http://localhost:5000/api
```

### Authentication Endpoints
```
POST   /auth/register    - Create admin account
POST   /auth/login       - Admin login (returns JWT)
POST   /auth/logout      - Admin logout
GET    /auth/me          - Get current admin
```

### Products Endpoints
```
GET    /products                 - List all products
GET    /products/:id             - Get product details
POST   /products                 - Create product (admin)
PUT    /products/:id             - Update product (admin)
DELETE /products/:id             - Delete product (admin)
GET    /products/category/:name  - Get products by category
GET    /products/search?q=...    - Search products
```

### Categories Endpoints
```
GET    /categories        - List all categories
POST   /categories        - Create category (admin)
PUT    /categories/:id    - Update category (admin)
DELETE /categories/:id    - Delete category (admin)
```

### Orders Endpoints
```
GET    /orders                   - List all orders (admin)
GET    /orders/:id               - Get order details (admin)
POST   /orders                   - Create order (customer - COD)
PUT    /orders/:id/status        - Update order status (admin)
DELETE /orders/:id               - Cancel order
```

### Cart Endpoints (Client-side)
```
All cart operations are handled client-side using localStorage
No backend cart API needed for MVP
```

---

## 📱 **Mobile Responsiveness**

- **Mobile First Design** - Optimized for phones (320px+)
- **Tablet Support** - Responsive layout (768px+)
- **Desktop View** - Full experience (1024px+)
- **Flexible Grid** - Products adapt to screen size
- **Touch-Friendly** - Large buttons and tappable areas
- **Fast Loading** - Optimized images and code splitting

---

## 🔒 **Security Features**

✅ JWT Authentication
✅ Password Hashing (bcryptjs)
✅ CORS Protection
✅ Input Validation
✅ SQL Injection Prevention (MongoDB)
✅ XSS Protection
✅ Environment Variables
✅ Secure Session Management
✅ Rate Limiting (recommended for production)

---

## 🎨 **Design System**

### Color Palette
- **Primary**: Black (#000000)
- **Secondary**: White (#FFFFFF)
- **Accent**: Gold (#D4AF37) or Silver (#C0C0C0)
- **Neutral**: Gray (#F5F5F5 - #333333)
- **Status**: Green (success), Red (error), Blue (info), Yellow (warning)

### Typography
- **Headings**: Bold, 24px - 48px
- **Body**: Regular, 14px - 16px
- **Buttons**: Bold, 14px - 16px

### Components
- Smooth card shadows
- Rounded corners (8px - 12px)
- Smooth hover effects
- Loading spinners
- Toast notifications

---

## 🚀 **Deployment**

### Frontend (Vercel)
```bash
npm run build
# Connect GitHub repo to Vercel for auto-deployment
```

### Backend (Railway/Render)
```bash
# Push to GitHub
git push origin main
# Connect to Railway/Render for auto-deployment
```

### Database (MongoDB Atlas)
- Create cluster on MongoDB Atlas
- Add production connection string to .env

---

## 📈 **Future Enhancements**

- ✨ User accounts & wishlists
- 💳 Multiple payment methods (Stripe, JazzCash)
- 📧 Email notifications
- 📦 Real-time order tracking
- 🔍 Advanced product filtering
- ⭐ Loyalty/Rewards program
- 📊 Advanced analytics
- 🌍 Multi-language support
- 🎯 Personalized recommendations
- 📱 Mobile app

---

## 📞 **Support**

For issues or questions:
- WhatsApp: [Link in website footer]
- Facebook: [Link in website footer]
- Email: support@rksdennn.com

---

## 📄 **License**

This project is proprietary to RKS Denim. All rights reserved.

---

## 👨‍💻 **Developer Notes**

- Clean, scalable code structure
- Follows React best practices
- Server-side rendering with Next.js
- RESTful API design
- MongoDB best practices
- Production-ready security

---

**Made with ❤️ for RKS Denim**

Last Updated: 2026-05-17
