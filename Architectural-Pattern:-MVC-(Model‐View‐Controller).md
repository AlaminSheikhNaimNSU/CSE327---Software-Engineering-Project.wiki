## 🧱 Architectural Pattern: MVC (Model-View-Controller)

Project 327 follows a **loosely structured MVC architecture**, separating the responsibilities of data handling, user interface, and control logic.

### 📌 Model
- Represents the **data layer**, primarily defined in SQL tables and accessed through server-side PHP scripts.
- Examples:
  - `327_Table.sql` – Defines `users`, `products`, `orders`, `order_items`
  - `connection.php` – Manages MySQL connection
  - `place_order.php`, `get_clothes.php` – Perform CRUD operations on the DB

### 🎨 View
- Represents the **presentation layer**, consisting of HTML, inline PHP, and CSS.
- Responsible for rendering data retrieved from the model.
- Examples:
  - `index.php`, `shop.php`, `single_product.php` – Show product listings and details
  - `layouts/header.php`, `layouts/footer.php` – Shared layout components

### 🧠 Controller
- Acts as the **logic and interaction layer** between the Model and View.
- Handles HTTP requests, updates data, and decides what view to render.
- Examples:
  - `cart.php`, `checkout.php`, `login.php` – Handle user input and control logic
  - Admin routes (e.g., `admin/index.php`) manage backend functions

### ✅ Benefits of MVC Usage
- **Separation of concerns**: Each component focuses on a single responsibility.
- **Scalability**: Easy to add new features or switch views without rewriting logic.
- **Maintainability**: Easier to debug and test individual components.

---