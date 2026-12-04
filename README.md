# Froglabs Inc.

A dynamic, frog-themed e-commerce web application for browsing exotic frogs, managing a shopping cart, and completing a simulated checkout. The project demonstrates PHP sessions, user authentication, database-backed products, and persistent light/dark themes.

[![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?style=flat-square&logo=php&logoColor=white)](https://www.php.net/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![CSS](https://img.shields.io/badge/CSS3-Styles-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![HTML](https://img.shields.io/badge/HTML5-Markup-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.2-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![License](https://img.shields.io/badge/License-Unspecified-lightgrey?style=flat-square)](#license)

## Preview

### Light Mode

![Froglabs homepage in light mode](screenshots/Homepage%20Light%20Mode.png)

### Dark Mode

![Froglabs homepage in dark mode](screenshots/Homepage%20Dark%20Mode%20.png)

### Authentication

![Froglabs signup and login](screenshots/Signup%20and%20Login.png)

### Shopping Cart

![Froglabs shopping cart](screenshots/Cart.png)

### Checkout

![Froglabs checkout](screenshots/Checkout%20Place%20Order.png)

![Froglabs successful checkout](screenshots/Checkout%20Order%20Placed%20Successfully.png)

## Features

- Browse a catalog of exotic frog products
- Display regular prices, sale prices, and previous prices
- Register and log in to a user account
- Hash passwords with PHP password hashing
- Add products to a session-based shopping cart
- View cart quantities and calculate totals
- Remove individual items from the cart
- Complete a simulated checkout flow
- Display an animated order-success confirmation
- Switch between persistent light and dark themes
- Responsive Bootstrap interface

## Technology

- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **UI Framework:** Bootstrap 5.2
- **Icons:** Bootstrap Icons
- **Database Access:** PHP PDO

## Project Structure

```text
.
├── Froglabs.php              # Main catalog and cart entry point
├── auth.php                  # Login, signup, and logout handling
├── cart.php                  # Shopping cart page
├── checkout.php              # Checkout and order confirmation
├── db_init.sql               # Database and product seed script
├── froglabs.css              # Main application styles and themes
├── balatro.css               # Additional card animation/styles
├── balatro .js               # Additional JavaScript behavior
├── screenshots/              # Application preview images
├── icon.png                  # Froglabs logo
└── *.jpg                     # Frog product images
```

## Requirements

- PHP 8.0 or newer
- MySQL or MariaDB
- Apache or another PHP-capable web server
- PHP PDO MySQL extension
- XAMPP is recommended for local setup

## Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/Lemon-frog/Froglabs-Inc..git
```

### 2. Place it in the web root

The application currently uses absolute `/Ecommerce/` paths. For the default paths to work, place the project in:

```text
C:\xampp\htdocs\Ecommerce
```

The repository folder name may differ if it was renamed during cloning. Rename it to `Ecommerce` or update the `/Ecommerce/` URLs in the PHP files to match the folder name.

### 3. Start services

Start **Apache** and **MySQL** from the XAMPP control panel.

### 4. Create the database

Open phpMyAdmin and import `db_init.sql`. This script creates the `froglabs_shop` database, the `products` table, and initial frog product records.

The SQL script does not create the `users` table required by authentication. Create it before using login and signup:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    address VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. Verify database settings

The PHP files use these default connection settings:

```text
Host:     localhost
Database: froglabs_shop
Username: root
Password: (empty)
```

If your MySQL account uses different credentials or host settings, update the PDO connection in `Froglabs.php`, `auth.php`, `cart.php`, and `checkout.php`.

### 6. Open the application

Visit `http://localhost/Ecommerce/Froglabs.php`.

## Authentication

Users can sign up or log in through the account modal on the homepage.

- Passwords are stored using `password_hash()`
- Password verification uses `password_verify()`
- The authenticated user is stored in `$_SESSION['user']`
- Logout clears the session
- User email addresses are enforced as unique

## Shopping Flow

1. Browse products on the homepage.
2. Select **Add to Cart** to increment a product quantity.
3. Open the cart to review items and totals.
4. Remove unwanted items or continue shopping.
5. Open checkout and place the simulated order.
6. Review the success confirmation.

## Database Schema

### Products

The `products` table contains:

| Column | Description |
|---|---|
| `id` | Primary key |
| `name` | Product name |
| `image` | Product image filename |
| `price` | Current price |
| `old_price` | Original price for sale items |
| `sale` | Sale status |
| `reviews` | Sample review count |
| `action_text` | Optional action label |

### Users

The authentication system expects a `users` table with:

| Column | Description |
|---|---|
| `id` | Primary key |
| `name` | User display name |
| `email` | Unique account email |
| `password` | Password hash |
| `address` | Account address |

## Theme Support

Froglabs stores the selected theme in browser `localStorage`.

- `dark` is the default appearance
- `light` applies the `.light-mode` class to the body
- Cart and checkout pages restore the saved theme when loaded

## Checkout Behavior

Checkout is currently a demonstration flow:

- It reads cart items and quantities from the PHP session
- It calculates the order total from database prices
- It clears the session cart when the order is placed
- It displays a success state but does not create a persistent order record
- It does not process payments or integrate a payment gateway

This makes the project suitable for a class assignment or UI prototype, but it should not be used for real transactions until payment processing, order persistence, inventory management, validation, and security requirements are implemented.

## Security Notes

Before production use, review and improve:

- Database credential management
- Session security and cookie settings
- CSRF protection
- Server-side input validation
- Output escaping and prepared statements
- Authentication error handling
- Checkout authorization and order persistence
- Inventory checks and quantity limits
- Error reporting and logging
- HTTPS configuration

For development, PHP error reporting is enabled in the application files. Disable debug output in a production environment.

## Development

PHP syntax validation:

```bash
find . -maxdepth 1 -name '*.php' -print0 | xargs -0 -n1 php -l
```

JavaScript syntax validation with Node.js:

```bash
node --check "balatro .js"
```

## Author

Created by [Lemon-frog](https://github.com/Lemon-frog).

## License

No license has been specified for this repository. If the project may be reused or redistributed, add an appropriate license file such as MIT, Apache-2.0, or GPL-3.0.
