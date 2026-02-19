# NEXTON E-Commerce 🛒

A fully functional, responsive front-end e-commerce web application built using HTML, CSS, and Vanilla JavaScript. NEXTON provides a seamless shopping experience with user authentication, product management, cart functionality, and order tracking.

## 🚀 Live Demo**
https://nexton-ecommerce-gules.vercel.app/index.html
## 🛠️ Tech Stack
- **Markup:** HTML5
- **Styling:** CSS3 (Custom styles in `style.css` and `track.css`)
- **Scripting:** Vanilla JavaScript (ES6+)
- **Data Storage:** LocalStorage / Mock JSON (`users.json`)

## ✨ Key Features
- **User Authentication:** Sign up and log in functionalities with form validation (`login.html`, `signup.html`, `auth.js`).
- **Admin Dashboard:** A dedicated interface for managing the store (`admin-dashboard.html`).
- **Product Catalog:** Browse products dynamically with detailed views (`shop.html`, `details.html`).
- **Shopping Cart:** Add, remove, and manage product quantities in the cart (`cart.html`, `cart.js`).
- **Wishlist System:** Save favorite products for later (`wishlist.html`, `wishlist.js`).
- **Order Tracking:** Track the status of placed orders (`track.html`, `track.js`).
- **Responsive Design:** Optimized for both desktop and mobile devices.

## 📁 Project Structure

```text
NEXTON-E-commerce/
│
├── index.html              # Landing/Home page
├── shop.html               # Main product catalog
├── details.html            # Individual product details
├── cart.html               # User shopping cart
├── wishlist.html           # User wishlist
├── login.html              # User login page
├── signup.html             # User registration page
├── admin-dashboard.html    # Admin management panel
├── track.html              # Order tracking page
├── about.html              # About us page
├── contact.html            # Contact information
│
├── style.css               # Main stylesheet
├── track.css               # Styles specific to order tracking
│
├── index.js                # Main scripts
├── auth.js                 # Authentication logic
├── shop.js                 # Shop and product listing logic
├── products.js             # Product data handling
├── details.js              # Product details logic
├── cart.js                 # Cart state and operations
├── wishlist.js             # Wishlist state and operations
├── orders.js               # Order history logic
├── track.js                # Order tracking logic
│
├── users.json              # Mock database for user accounts
└── AUTHENTICATION_GUIDE.md # Documentation for the authentication flow
