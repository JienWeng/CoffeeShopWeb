<p align="center"><img src="docs/banner.svg" alt="CoffeeShopWeb: Cup Corner Cafe, an online cafe menu, cart and admin panel in PHP and MySQL" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap 5.3">
  <img src="https://img.shields.io/badge/status-coursework%202024-B07A4F?style=flat-square" alt="Status: coursework, 2024">
  <img src="https://img.shields.io/github/last-commit/JienWeng/CoffeeShopWeb?style=flat-square" alt="Last commit">
</p>

# Cup Corner Cafe Website

Welcome to the Cup Corner Cafe website! This README will guide you through the installation process and provide an overview of how to use the website as well as the admin panel.

## Overview

This was my first web app: a university group assignment from 2024, built by Group 10. Cup Corner is a fictional cafe. Customers register, browse the menu by category, add items to a cart and place an order; staff use an admin panel to manage the menu, orders, users and contact messages.

It is kept here as it was submitted, as a record of where I started. It runs locally on a WAMP or XAMPP stack and is not meant for public hosting (see [Known limitations](#known-limitations)).

## Features

**For customers**

- Register and log in (first name, last name, username, email and password).
- Browse 30 menu items across five categories: Coffee, Pastries, Hot meals, Non-Coffee and Seasonal.
- "View More" product previews and "Add to Cart", with the cart held in the PHP session.
- Checkout with a shipping address and a payment method; the order is recorded, no real payment is taken.
- Order history under "Account", with per-order details.
- A "Contact Us" form whose messages land in the admin inbox.

**For admins**

- Insert, edit and delete products (with image upload) and categories.
- View orders, open order details and refund an order.
- Sales reports: units and revenue by product, sales by category, spending by user, sales by payment method and overall total.
- List, edit and delete users.
- Inbox for contact messages, with a reply button that opens the admin's email client.

## Screenshots

Artwork from the site's `image.home/` and `images/` folders.

<table>
  <tr>
    <td align="center" width="33%"><img src="image.home/atf.coffee.png" alt="Coffee promotion artwork" width="100%"><br><sub>Home page promotion</sub></td>
    <td align="center" width="33%"><img src="image.home/new.coffee2.jpg" alt="New coffee artwork" width="100%"><br><sub>New on the menu</sub></td>
    <td align="center" width="33%"><img src="image.home/atf.cake.png" alt="Cake artwork" width="100%"><br><sub>Pastries</sub></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="image.home/pumpkinSpiceLatte.png" alt="Pumpkin spice latte artwork" width="100%"><br><sub>Seasonal</sub></td>
    <td align="center" width="33%"><img src="image.home/ad.coffee3.png" alt="Coffee and cakes advert" width="100%"><br><sub>Home page advert</sub></td>
    <td align="center" width="33%"><img src="images/backgroundabout.webp" alt="Illustrated cafe storefront" width="100%"><br><sub>About page background</sub></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    B[Browser] --> P["Customer pages<br/>index, menu, cart, checkout,<br/>account, contact, about, ourteam"]
    B --> A["admin/<br/>products, categories, orders,<br/>payments, users, inbox"]
    P -->|add_to_cart.php| S[(PHP session cart)]
    S -->|checkout| P
    P -->|"mysqli via include/connect.php"| DB[("MySQL: cup_corner")]
    A -->|mysqli| DB
    A -->|product image upload| IMG[admin/product_images/]

    subgraph DB_tables["cup_corner tables"]
        T1[users]
        T2[categories]
        T3[products]
        T4[orders]
        T5[order_details]
        T6[contact_responses]
    end
    DB --- DB_tables
```

Each page is a plain PHP file that connects to MySQL with `mysqli`, runs its queries and renders HTML styled with Bootstrap 5.3, Font Awesome and per-page CSS. Placing an order writes one row to `orders` and one row per item to `order_details`; the admin sales reports aggregate those two tables.

## Tech stack

- PHP with `mysqli`
- MySQL or MariaDB (phpMyAdmin export in `cup_corner.sql`)
- Bootstrap 5.3, Font Awesome, a little vanilla JavaScript (`menu.js`) and jQuery slim
- WAMP or XAMPP for local hosting

## Installation

To run this website locally, you'll need to follow these steps:

1. **Set up a local web server.** Install and configure a local web server such as WAMP or XAMPP.
2. **Import the database.** Open phpMyAdmin at `localhost/phpmyadmin` and import the file named `cup_corner.sql`. It creates the `cup_corner` database.
3. **Place the folder.** Put the entire folder in your web server's directory and rename it to `cupcorner`:
   - WAMP: the `www` directory.
   - XAMPP: the `htdocs` directory.
4. **Run the website.** Open `localhost/cupcorner` in your browser. The admin panel is at `localhost/cupcorner/admin`.

From a terminal, with XAMPP on Linux for example:

```bash
git clone --depth 1 https://github.com/JienWeng/CoffeeShopWeb.git /opt/lampp/htdocs/cupcorner
mysql -u root < /opt/lampp/htdocs/cupcorner/cup_corner.sql
```

The app connects as MySQL user `root` with an empty password (`include/connect.php` and `config.php`), which is the XAMPP and WAMP default.

## User guide

1. **Registration.** Users need to register for an account before using the website. Registration requires first name, last name, username, email and password.
2. **Navigation.** Users can navigate through the menu categories on the right side of the website. Clicking a category displays its products.
3. **Adding to cart.** Click "Add to Cart" to add an item. "View More" displays more details about the product.
4. **Viewing the cart.** The "Cart" option in the navbar shows the items added. Press the delete button to remove an item.
5. **Checkout.** Provide a shipping address and choose a payment method, then click "Pay" to finalise the order.
6. **Account management.** View previous orders under "Account" in the navbar. Click an order ID for details.
7. **Contact us.** Send enquiries to the cafe from "Contact Us" in the navbar.

## Admin guide

Access the admin panel at `localhost/cupcorner/admin`.

1. **Insert products.** Fill in the product title, description, category, image and price, then click "Insert Product".
2. **View products.** All products are displayed. Click "Edit" to edit product details, or "Delete" to delete a product.
3. **Insert categories.** Enter a new category and submit to add it.
4. **View categories.** View all categories. Click the edit icon to rename a category, or the delete icon to delete it.
5. **View orders.** View all orders. Click an order ID for details, or "Refund" to refund an order to the customer.
6. **All payments.** View sales reports, including total sales from different perspectives and overall total sales.
7. **List users.** View all users and their details. Click "Edit" to edit user details, or "Delete" to delete a user.
8. **Inbox.** View all responses from the contact form. Click a response ID for details, and "Reply" to answer an enquiry or complaint.

## Project structure

```text
CoffeeShopWeb/
├── index.php, menu.php, about.php, ourteam.php, contact.php
├── login.php, register.php, check_login_status.php, account.php
├── cart.php, add_to_cart.php, remove_from_cart.php, checkout.php, order_details.php
├── submit_contact.php
├── config.php                  # database connection settings
├── include/                    # connect.php, navbar.php, footer.php
├── functions/common_function.php
├── admin/                      # admin panel pages
│   └── product_images/         # 30 product photos
├── image.home/, images/        # site artwork and backgrounds
├── *.css, menu.js
├── cup_corner.sql              # phpMyAdmin database export
└── cup_corner_myphpadmin.txt
```

## Known limitations

Written as coursework, so it skips things a production site would need:

- Passwords are stored and compared in plain text, and several queries build SQL from form input directly, which allows SQL injection.
- The `admin/` pages have no login or session check.
- No real payment is processed; the chosen method is only recorded.

## Credits

The Cup Corner Cafe website was developed by Group 10:

- Lai Jien Weng
- Janice Ng Zhi Yan
- Chow Ping Ching
- Wong Siew Kuan

## Contact

For any questions or feedback, feel free to reach out to us on Microsoft Teams.

## Licence

This repository has no LICENSE file, so all rights are reserved by the authors by default.
