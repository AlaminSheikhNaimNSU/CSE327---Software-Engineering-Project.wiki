Project_327/server/connection.php
$conn = mysqli_connect("localhost", "root", "", "project_327") or die("Couldn't connect to database");
/Project_327
├── index.php              # Homepage
├── shop.php               # Product listing
├── account.php            # User account area
├── register.php           # User registration
├── login.php              # Login page
├── cart.php               # Shopping cart
├── checkout.php           # Checkout flow
├── single_product.php     # Product details
│
├── /server                # Server-side logic (DB connection, order handling)
│   └── connection.php
│
├── /layouts               # Shared header/footer templates
│
├── /admin                 # Admin dashboard and login
│
├── /assets                # Images, stylesheets, videos
│
└── project_327.sql        # Database schema
http://localhost/Project_327

Let me know if you'd like me to generate a version that includes badges (build, license, version) or auto-link sections for a Table of Contents.
# 🌐 Project 327 - GI Products E-commerce Platform

## 📦 Overview

**Project 327** is a web-based e-commerce platform tailored for GI (Geographical Indications) products.  
The platform allows users to browse, search, and purchase authentic GI-tagged goods.  
It also includes an admin interface for managing products, users, and orders.

---

## 🛠️ Technology Stack

- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS (no external frameworks)
- **Architecture:** Loosely follows MVC

---

## 🚀 Setup Instructions

### 1️⃣ Clone or Download the Project

Clone the repository or place the project folder in your local server directory (e.g., `htdocs` for XAMPP or `www` for WAMP):

```bash
git clone <repository-url>
project_327
mysql -u root -p project_327 < project_327.sql

Let me know if you'd like me to generate a version that includes badges (build, license, version) or auto-link sections for a Table of Contents.
