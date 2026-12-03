# Software Test Plan

## 1. Objective

The objective of this test plan is to verify that the main customer workflow of
SauceDemo works as expected, from login to order confirmation. Testing will also
check that invalid logins are rejected with the correct error messages and that
prices and totals are calculated correctly.

## 2. Scope

### In Scope

- Login with valid credentials (standard_user)
- Login with invalid data: empty username, empty password, wrong password
- Locked-out user behaviour (locked_out_user)
- Logout from the side menu
- Reset App State from the side menu (clears the cart)
- Product list: six products with names, descriptions, images and prices
- Product sorting: Name (A to Z), Name (Z to A), Price (low to high), Price (high to low)
- Product details page for each product
- Adding and removing products (from the products page and from the cart page)
- Cart badge count and cart page contents (quantity, name, price)
- Continue Shopping and Checkout buttons on the cart page
- Checkout: Your Information form (First Name, Last Name, Zip/Postal Code), with valid and missing data
- Checkout: Overview page (items, payment information, shipping information, item total, tax, total)
- Order confirmation message and the Back Home button
- Generate PDF order receipt (manual testing only)

### Out of Scope

- Real payments, delivery, refunds and returns: SauceDemo is a demo site with no real orders
- Load and performance testing: not permitted on this site and not needed for this project
- Security attacks and hacking attempts: only intended demo functionality is tested
- External pages (the About link opens saucelabs.com, plus the footer social links): not part of the application under test
- problem_user, performance_glitch_user, error_user and visual_user: these accounts are built to behave
  oddly on purpose, so they are not covered in the first version of this plan
- Cross-browser and mobile testing: only if time allows later

### To Explore Before Finalising

- Dynamic Catalog pages (Spinner, Lazy Load, Slider)
- Error messages for missing data on the Checkout: Your Information form

## 3. Test Environment

| Item | Value |
|---|---|
| Operating system | Windows 10 (version 10.0.19045) |
| Browser | Mozilla Firefox 161.0 (64-bit) |
| Application URL | https://www.saucedemo.com/ |
| Programming language | Java 22.0.2 |
| Build tool | Maven 3.10.2 |
| Test framework | JUnit 5 (added to pom.xml later) |
| Automation library | Selenium WebDriver 4.x (added to pom.xml later) |
| IDE | IntelliJ IDEA 2025.1.2 (Community Edition) |
| Version control | Git 2.50.0 and GitHub |