# 🐾 Paws & Tails - Pet E-Commerce Store

A full-stack pet store e-commerce website with a comprehensive checkout system, user authentication, and admin dashboard.

## 📁 Project Structure

```
paws-and-tails/
├── frontend/
│   ├── index.html       # Main HTML file
│   ├── styles.css       # Custom CSS styles
│   └── app.js          # Frontend JavaScript
├── backend/
│   ├── server.js       # Express server
│   ├── models/         # MongoDB models
│   │   ├── Product.js
│   │   ├── User.js
│   │   └── Order.js
│   ├── package.json
│   └── .env           # Environment variables
└── README.md
```

## ✨ Features

### Frontend
- **Responsive Design** with Tailwind CSS
- **User Authentication** (Login/Signup/Admin)
- **Product Catalog** with categories and stock management
- **Shopping Cart** with quantity adjustment
- **Complete Checkout Process**:
  - Contact Information
  - Shipping Address
  - Shipping Method Selection (Standard/Express/Overnight)
  - Payment Method (Card/PayPal/Apple Pay/Google Pay)
  - Order Notes
  - Real-time Order Summary
- **Admin Dashboard**:
  - Product Management (Add/Edit/Delete)
  - Stock Control
  - User Statistics
  - Data Export
- **Contact Form**
- **Smooth Animations** and transitions

### Backend
- **RESTful API** with Express.js
- **MongoDB** database with Mongoose
- **CRUD Operations** for Products, Users, and Orders
- **User Registration & Login**
- **Order Management**

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB account (or local MongoDB installation)

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd paws-and-tails
```

2. **Install Backend Dependencies**
```bash
cd backend
npm install
```

3. **Configure Environment Variables**
Edit `backend/.env` file with your MongoDB connection string:
```
PORT=3000
MONGO_URI=your_mongodb_connection_string
```

4. **Start the Backend Server**
```bash
npm start
# or for development with auto-reload:
npm run dev
```

5. **Open Frontend**
Open `frontend/index.html` in your web browser, or serve it using a local server:
```bash
cd frontend
# Using Python 3
python -m http.server 8000
# or using Node.js http-server
npx http-server -p 8000
```

Visit `http://localhost:8000` in your browser.

## 🔐 Default Admin Credentials

- **Email:** admin@pawsandtails.com
- **Password:** admin123

## 📡 API Endpoints

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create new product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

### Users
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - User login
- `GET /api/users` - Get all users (admin)

### Orders
- `POST /api/orders` - Create new order
- `GET /api/orders` - Get all orders
- `GET /api/orders/:id` - Get single order
- `PATCH /api/orders/:id/status` - Update order status

### Other
- `GET /api/health` - Health check
- `POST /api/contact` - Contact form submission

## 💳 Checkout Process

1. **Add items to cart** (requires login)
2. **Click "Proceed to Checkout"**
3. **Fill in contact information**
4. **Enter shipping address**
5. **Select shipping method**:
   - Standard (FREE - 5-7 days)
   - Express ($12.99 - 2-3 days)
   - Overnight ($24.99 - Next day)
6. **Choose payment method**:
   - Credit/Debit Card (with validation)
   - PayPal
   - Apple Pay
   - Google Pay
7. **Add order notes** (optional)
8. **Review order summary** with calculated totals
9. **Complete order**

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3 with Tailwind CSS
- Vanilla JavaScript
- LocalStorage for offline functionality

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- CORS
- dotenv

## 📱 Features Breakdown

### User Features
- Browse products by category
- View product details and stock status
- Add/remove items from cart
- Adjust quantities
- Complete checkout with shipping options
- View order confirmation

### Admin Features
- Add/Edit/Delete products
- Manage stock levels (+/-1, +/-10 buttons)
- View statistics (products, users, categories)
- Export all data (products, users, orders)
- Real-time product updates

## 🎨 Design Features
- Gradient backgrounds
- Floating animations
- Hover effects on cards
- Smooth transitions
- Responsive layout
- Interactive modals
- Progress indicators
- Real-time notifications

## 📝 Notes

- The frontend works standalone with LocalStorage if the backend is not running
- Product images use Unsplash for demonstration
- Payment processing is simulated (no real transactions)
- Admin password should be changed in production
- User passwords are stored in plain text (use hashing in production)

## 🔄 Fallback Mechanism

The application includes a fallback system:
- If the backend API is unavailable, data is stored in LocalStorage
- Products, users, and orders persist in the browser
- Seamless transition when backend becomes available

## 🚧 Future Enhancements

- Password hashing and JWT authentication
- Email notifications
- Order tracking
- Product reviews and ratings
- Wishlist functionality
- Payment gateway integration
- Image upload for products
- Advanced search and filters
- Inventory alerts
- Sales analytics dashboard

## 📄 License

This project is open source and available under the MIT License.

## 🐾 Happy Shopping at Paws & Tails!

Made with ❤️ for pet lovers everywhere! 🐶🐱