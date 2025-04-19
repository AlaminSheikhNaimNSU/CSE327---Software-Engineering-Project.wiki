## 🧪 Unit Testing Coverage & Quality

### 🧰 Tools (Planned for Future Phases)
- PHP Unit (`phpunit`)
- Mocking DB connections for isolated testing
- Coverage reports via PHPUnit XML configuration

### 🔍 What to Cover
| Module              | Test Scenarios                                        |
|---------------------|-------------------------------------------------------|
| `place_order.php`   | Validate order data, DB insertion, edge cases         |
| `get_featured_products.php` | Ensure correct product fetch logic       |
| `login.php`         | Test valid/invalid logins, session creation, redirection |
| `register.php`      | User creation, duplicate checks, field validation     |
| `cart.php`          | Add/remove/update cart items logic                    |

### ✅ Testing Goals
- Ensure **core functionalities** work as expected (cart, checkout, login)
- Verify **security features**: SQL injection prevention, session checks
- Simulate **admin actions**: product management, user deletion
- Run tests on **edge cases**: empty cart, out-of-stock orders, duplicate users

### 📈 Coverage Metrics (planned)
- Aim for 70–80% minimum test coverage on:
  - Server-side scripts (business logic)
  - Input validation
  - Database interaction

### 🚧 Current Status
- Manual testing in place
- Unit testing framework to be integrated in upcoming sprint
- Test cases will be documented and automated in `/tests/` folder

---