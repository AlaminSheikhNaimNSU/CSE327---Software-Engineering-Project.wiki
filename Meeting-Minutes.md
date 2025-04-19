# 📝 Meeting Minutes

**Date/Location:** 04-03-2025, 7:00 PM (Online)  
**Attendees:** Naim (NM), Sakib (SK), Sadman (SN), Tawhid (TD)  
**Start Time:** 7:00 PM  
**End Time:** 12:00 AM  

---

## ✅ Decisions

### 1. File Structure
- Frontend pages: `index.php`, `shop.php`, `cart.php`, etc.
- Admin interface: `admin/` folder
- Database: `327_Table.sql`
- Server-side scripts: `server/` folder
- Assets: `images`, `stylesheets`, `videos`

### 2. Technology Stack
- PHP and MySQL selected
- CSS for frontend styling (no Bootstrap or external frameworks)
- Reference Folder: `/Project_327/`

### 3. Database Design
- Managed through `327_Table.sql`
- Tables: `products`, `users`, `orders`, `cart` management

### 4. Authentication System
- User auth: `login.php`, `register.php`
- Admin auth: `admin/login.php`

### 5. Product Categories
- **Clothes**: Jamdani, Rajshahi Silk  
- **Fruits**: Mango varieties, Pineapples  
- **Food items**: Kacha Golla, Monda

### 6. Order & Payment Flow
- Shopping cart via `cart.php`
- Checkout through `checkout.php`, `payment.php`, `order_details.php`

### 7. Admin Panel
- Admin features: Product & user management
- UI files: `admin/header.php`, `admin/sidemenu.php`, `admin/index.php`

### 8. Assets Management
- Assets in `/assets/Img/`
- Visual materials (e.g., GI Product video) for engagement

### 9. Folder Structure
- Segregated into: `layouts/`, `server/`, `admin/`, `assets/`

### 10. Deployment Approach
- Hosted on standard **LAMP stack**
- No advanced containers or cloud setup (initially)

---

## 🔧 Actions

| #  | Task                                                                 | Team Member(s)     | Deadline     |
|----|----------------------------------------------------------------------|--------------------|--------------|
| 1  | Create Trello board                                                  | NM                 | 28/02/2025   |
| 2  | Create GitHub Repository                                             | SK                 | 28/02/2025   |
| 3  | Create Discord channel                                               | SN                 | 27/02/2025   |
| 5  | Image collection                                                     | SN, TD             | 24/02/2025   |
| 6  | Work on `index.php`, `checkout.php`                                  | TD                 | 05/03/2025   |
| 7  | Create `contact.php`, `cart.php`                                     | TD                 | 08/04/2025   |
| 8  | Create `register.php`, `order_details.php`                           | SN                 | 16/04/2025   |
| 9  | Create `shop.php`, `single_product.php`                              | SK                 | 15/04/2025   |
| 10 | Work on `account.php`, Admin interface                               | SN, SK             | 24/03/2025   |
| 11 | Update `README.md` with setup instructions                           | NM, TD             | 15/04/2025   |
| 12 | Document and maintain database schema                                | All Members        | 03/04/2025   |
| 13 | Add password hashing and session security                            | NM                 | 19/03/2025   |
| 14 | Improve mobile responsiveness (consider CSS frameworks)              | SN, NM, SK, TD     | 10/04/2025   |
| 15 | Connect email notifications for orders (future improvement)         | SK                 | 13/04/2025   |
| 16 | Set up and run unit tests                                            | NM                 | 16/04/2025   |

---

