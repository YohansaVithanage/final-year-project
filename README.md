# Dona – The Food App

A simple Uber Eats-inspired food ordering web application starter.

## Tech stack
- HTML, CSS and JavaScript (frontend)
- PHP (page rendering)
- MySQL schema starter (database)
- XAMPP for local development

## Current interactive demo
- Food menu, search and category filters
- All sample food prices are between LKR 300 and LKR 1,000
- Add to cart and change item quantities
- Live subtotal, delivery fee and total calculations
- Checkout form with required-field validation and a demo order confirmation
- Clickable Dona bear mascot with three help topics and browser text-to-speech

## Run locally
1. Download or clone this repository into your XAMPP `htdocs` folder.
2. Start Apache in XAMPP.
3. Open `http://localhost/Final-year-project/` (use the actual folder name you saved).
4. Click **Ask Dona!** to open the mascot. The mascot uses the browser's speech synthesis support.

## Important demo limitations
The menu data is currently embedded in `index.php`. Cart and checkout operate in the browser only. Checkout does not create a real order or contact a restaurant/delivery rider. Login and database integration are the next development steps. The delivery fee is a sample LKR 250.
