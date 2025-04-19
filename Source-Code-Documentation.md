
---

## 🧩 Key Files and Their Purpose

### ✅ Frontend Pages
| File              | Description                               |
|-------------------|-------------------------------------------|
| `index.php`       | Homepage with featured products           |
| `shop.php`        | Lists all products (optionally by category) |
| `single_product.php` | Shows detailed product view          |
| `cart.php`        | Manages user's shopping cart              |
| `checkout.php`    | Collects user info and handles orders     |
| `login.php`       | User login page                           |
| `register.php`    | User registration                         |
| `account.php`     | User profile and order history            |

### 🛠 Server-Side Scripts
| File                   | Function                                       |
|------------------------|------------------------------------------------|
| `connection.php`       | Establishes MySQL connection                   |
| `place_order.php`      | Handles order insertion to DB                  |
| `get_clothes.php`      | Fetches clothes category items from DB        |
| `get_featured_products.php` | Fetches limited featured products     |

### 🛡 Admin Panel
| File                 | Description                                     |
|----------------------|-------------------------------------------------|
| `admin/login.php`    | Login system for admins                         |
| `admin/index.php`    | Admin dashboard                                 |
| `admin/header.php`   | Admin page header                               |
| `admin/sidemenu.php` | Sidebar navigation for admin                    |

### 📁 Layouts
Shared header/footer across frontend pages, making layout consistent.

### 🎨 Assets
- **Images**: Located in `/assets/Img/`
- **Videos**: Used for promotional purposes (e.g., GI awareness)
- **Styles**: All CSS lives in `assets/style.css`

---

## 🧱 Database Schema

Located in: `327_Table.sql`  
Includes tables for:
- `users` – stores user info, login credentials
- `products` – catalog of available items
- `orders` – completed orders
- `order_items` – items associated with each order

---

## 🔐 Authentication

- `register.php` and `login.php` handle user auth
- Sessions are used (stored in PHP `$_SESSION`)
- **Admin** has a separate login in `admin/login.php`
- **Security Note**: Add password hashing using `password_hash()` for production

---

## 📦 Deployment

- Designed for **LAMP stack**: Linux, Apache, MySQL, PHP
- No use of Docker or cloud services (initial phase)
- To deploy:
  1. Import `327_Table.sql` into MySQL
  2. Update DB credentials in `server/connection.php`
  3. Host on Apache-compatible server

---

## 📈 Future Enhancements

- Integrate search and filter options
- Add payment gateway (e.g., Stripe)
- Connect email notifications
- Improve mobile responsiveness
- Modularize PHP code into OOP structure
- Add automated testing and CI/CD pipelines

---

## 👨‍💻 Contributing Guidelines

1. Fork the repository
2. Create a feature branch
3. Commit code with descriptive messages
4. Submit a Pull Request for review
5. Update `README.md` or `SOURCE_CODE.md` if structure changes

---

## 🧪 Testing (Planned)

- Manual testing per module
- Future: Unit tests for server-side logic
- Consider using tools like PHPUnit

---

For questions or bugs, please contact any core team member or open a GitHub issue.
