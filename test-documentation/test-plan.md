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

## 4. Test Types

| Test Type | Why We Use It | SauceDemo Example |
|---|---|---|
| Smoke | Quick check that the main flow works before deeper testing | Login, view products, add to cart, open checkout |
| Functional | Checks that each feature does what it should | Sorting by price (low to high) orders the products correctly; Reset App State clears the cart |
| Positive | Confirms that valid data gives the expected result | standard_user with the shared password logs in and opens the products page |
| Negative | Confirms that invalid data is rejected with the correct message | A wrong password shows "Epic sadface: Username and password do not match any user in this service" |
| Regression | Re-runs old tests after a change to check nothing else broke | Re-run all login and cart tests after any change; automation suits this well |
| Boundary Value | Tests at the edges of the allowed range | Cart with 0 items, 1 item and all 6 items |
| Equivalence Partitioning | Groups inputs that behave the same, then tests one from each group | Login groups: valid user, locked-out user, wrong password |
| Exploratory | Learns the application while testing, without a script | Exploring every menu item, all demo accounts and a full purchase to learn the real behaviour |

## 5. Entry and Exit Criteria

### Entry Criteria

- SauceDemo is reachable in the browser
- Test plan is written and committed to GitHub
- Java, Maven, Git, IntelliJ and Firefox are installed and working
- Demo accounts shown on the login page are available
- Test cases are written before execution starts

### Exit Criteria

- All planned test cases are executed and the results are recorded
- Every failed test has either a bug report or a written explanation
- The main flow (login, add to cart, checkout, order confirmation) has been tested to the end
- The test summary report is written
- All documents and results are pushed to GitHub

## 6. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| SauceDemo is down or slow | Retry later, record the date and time, and mark the test as Blocked instead of Failed |
| Laptop has 8 GB RAM and may become slow | Close other programs, run one browser at a time, and avoid virtual machines |
| Firefox (Windows Store install) may not work with Selenium | Check this early in Phase 2; if it fails, use Edge and update the Test Environment section |
| The demo site's behaviour or look may change | Record the date of each observation and re-check expected results before every test run |
| Unstable internet causes tests to fail for the wrong reason | Check the connection first and re-run a failed test before reporting it as a bug |
| Demo accounts that behave oddly on purpose are mistaken for real bugs | Keep them out of scope and only report a bug after re-testing it |