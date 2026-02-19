# 🛒 ShopZone - Dynamic E-Commerce Platform

A full-featured online shopping platform built with **Python Flask**, **MySQL**, and **HTML/CSS**.

---

## 🚀 Features

### Customer Features
- 🏠 Beautiful homepage with hero section, featured products, categories
- 🔍 Product search with filters (category, price range, sort)
- 🛍️ Product detail pages with image zoom, reviews, related products
- 🛒 Shopping cart with AJAX updates (no page reload)
- ❤️ Wishlist (add/remove without page reload)
- 💳 Checkout with address & multiple payment methods
- 📦 Order history and tracking
- ⭐ Product reviews and ratings
- 👤 User profile management

### Admin Features
- 📊 Dashboard with stats (users, products, orders, revenue)
- 📦 Product management (add, view, manage stock)
- 🛒 Order management with status updates
- 👥 User management

---

## 🛠️ Tech Stack

| Layer     | Technology          |
|-----------|---------------------|
| Backend   | Python Flask        |
| Database  | MySQL               |
| Frontend  | HTML5, CSS3, JS     |
| Fonts     | Playfair + DM Sans  |
| Icons     | Font Awesome 6      |
| Auth      | Werkzeug PBKDF2     |

---

## ⚙️ Setup Instructions

### 1. Clone/Download the project
```
ecommerce/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── schema.sql          # Database schema + sample data
├── templates/          # Jinja2 HTML templates
│   ├── base.html
│   ├── index.html
│   ├── products.html
│   ├── product_detail.html
│   ├── cart.html
│   ├── checkout.html
│   ├── login.html
│   ├── register.html
│   ├── orders.html
│   ├── wishlist.html
│   ├── profile.html
│   └── admin/
│       ├── base_admin.html
│       ├── dashboard.html
│       ├── products.html
│       ├── add_product.html
│       └── orders.html
└── static/
    ├── css/style.css
    └── js/main.js
```

### 2. Install Python dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up MySQL database
```bash
mysql -u root -p < schema.sql
```

### 4. Configure database in app.py
Open `app.py` and update:
```python
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_USER'] = 'root'
app.config['MYSQL_PASSWORD'] = 'YOUR_PASSWORD_HERE'
app.config['MYSQL_DB'] = 'ecommerce_db'
```

### 5. Create admin user
```sql
USE ecommerce_db;
INSERT INTO users (username, email, password_hash, full_name, is_admin)
VALUES ('admin', 'admin@shopzone.com', 
        'pbkdf2:sha256:600000$...', -- generate with werkzeug
        'Admin User', TRUE);
```

Or run this Python snippet to generate the hash:
```python
from werkzeug.security import generate_password_hash
print(generate_password_hash('admin123'))
```

### 6. Run the application
```bash
python app.py
```

Visit: **http://localhost:5000**

---

## 📱 Pages

| URL                    | Description          |
|------------------------|----------------------|
| `/`                    | Homepage             |
| `/products`            | Product catalog      |
| `/product/<id>`        | Product detail       |
| `/cart`                | Shopping cart        |
| `/checkout`            | Checkout             |
| `/orders`              | My orders            |
| `/wishlist`            | Wishlist             |
| `/profile`             | User profile         |
| `/login`               | Login                |
| `/register`            | Register             |
| `/admin`               | Admin dashboard      |
| `/admin/products`      | Manage products      |
| `/admin/orders`        | Manage orders        |

---

## 🎨 Design

- **Color Palette**: Deep navy `#1a1a2e` + gold accent `#e8b86d`
- **Typography**: Playfair Display (headings) + DM Sans (body)
- **Style**: Luxury warm e-commerce aesthetic
- **Responsive**: Works on mobile, tablet, desktop

---

## 🔐 Default Login
- **Admin**: admin@shopzone.com / admin123

---

Made with ❤️ using Python Flask + MySQL
