# Dona – The Food App

A simple Uber Eats-inspired food ordering and delivery management web application.

## Technology
- Frontend: HTML, CSS, JavaScript
- Backend: PHP
- Database: MySQL
- Local development: XAMPP

## Current starter version
- Responsive Dona landing page
- Sample food menu with category filters and search
- Add-to-cart and quantity controls
- Cart subtotal and a sample delivery fee
- Starter MySQL schema in `database/dona.sql`

The menu is currently demo data in `index.php`. Login and checkout are placeholders; they are not connected to a database yet.

## Run locally
1. Install and open XAMPP.
2. Start Apache and MySQL.
3. Place this repository folder inside `C:\xampp\htdocs\DONA` (or your XAMPP htdocs folder).
4. Open phpMyAdmin at `http://localhost/phpmyadmin`.
5. Import `database/dona.sql`.
6. Visit `http://localhost/DONA/`.

## Next development steps
1. Connect PHP to MySQL.
2. Implement secure registration and role-based login.
3. Load restaurants and menu items from the database.
4. Build checkout, order creation and order status updates.
5. Build restaurant and admin dashboards.
6. Add delivery partner assignment and delivery status updates.

Sample prices are illustrative and in LKR.