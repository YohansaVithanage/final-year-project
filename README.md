# Dona – The Food App (Demo)

A Vercel-compatible static demo of a food ordering website.

## Features
- Responsive home page and sample food menu
- Search and category filters
- Add items to cart and change quantities
- Automatic subtotal, sample LKR 250 delivery fee and total
- Demo checkout form with basic validation and confirmation
- Dona bear mascot with food recommendations, delivery information, budget picks and browser speech

## Deploy on Vercel
This version uses HTML, CSS and JavaScript only, so it can be deployed as a static site on Vercel.
1. Push the repository to GitHub.
2. In Vercel, import the repository.
3. In project settings, choose **Other** as the framework preset if asked.
4. Leave Build Command and Output Directory empty/default for a static site, then deploy.
5. Open the generated deployment URL.

The root `index.html` is the Vercel entry page. The earlier `index.php` is retained for local PHP/XAMPP experimentation, but Vercel's static deployment uses `index.html`.

## Demo-only limitations
No real accounts, database, order storage, payments, restaurant connection or delivery dispatch are implemented. The cart is held in the browser and resets on refresh. Checkout only shows a sample confirmation; no order is actually submitted. All menu prices are between LKR 300 and LKR 1,000. The LKR 250 delivery fee is illustrative.
