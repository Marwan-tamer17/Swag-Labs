# Swag Labs — Selenium & TestNG Automation Suite

Automated UI, integration, and end-to-end (E2E) test suite for the [Swag Labs](https://www.saucedemo.com/) e-commerce web application, built with **Java**, **Selenium WebDriver**, **TestNG**, and **Maven**.

---

## Tech Stack

| Component | Details |
| :--- | :--- |
| **Target Application** | [https://www.saucedemo.com/](https://www.saucedemo.com/) |
| **Language** | Java (configured for compiler source/target `26` in `pom.xml`) |
| **Build Tool** | Apache Maven (`org.example:SwagLabs_Automation_Testing:1.0-SNAPSHOT`) |
| **Browser Automation** | Selenium Java `4.27.0` (`ChromeDriver`) |
| **Test Framework** | TestNG `7.10.2` |
| **Reporting** | Custom `ITestListener` (`Reports.java`) generating CSV reports |

---

## Project Structure

```text
Swag-Labs/
├── .gitignore
├── README.md
└── Test12/
    ├── pom.xml
    ├── Reports/                                      # Timestamped CSV execution & bug reports
    │   ├── Cart_1795548431210/
    │   ├── Checkout_1795548371598/
    │   ├── Checkout_1795548394147/
    │   ├── E2E_1795548615004/
    │   ├── home_page_1795548414880/
    │   ├── Integration_1795548582230/
    │   ├── login_1795551424195/
    │   └── Logout_1795551844868/
    └── src/
        └── test/
            └── java/
                └── SwagLabs_Automation_Testing/
                    ├── login.java                    # Authentication & login validation tests
                    ├── home_page.java                # Inventory, sorting, product details & cart actions
                    ├── Cart.java                     # Shopping cart & badge/navigation tests
                    ├── Checkout.java                 # Checkout validation across multiple user personas
                    ├── Logout.java                   # Logout & post-logout session protection tests
                    ├── Integration.java              # Cross-module integration scenarios
                    ├── Integration_Testing.java      # Checkout integration tests across user types
                    ├── E2E.java                      # Full end-to-end user purchase & reset journeys
                    ├── Reports.java                  # Custom TestNG listener for CSV reporting
                    └── test.java                     # Entry-point placeholder class
```

---

## Test Coverage

### 1. Login (`login.java` — 5 tests)
- **Valid Login (`testCase1_ValidLogin_RedirectsToInventory`)**: Logs in with `standard_user` and verifies redirection to `/inventory.html`.
- **Locked-Out User (`testCase2_LockedOutUser_ShowsLockedError`)**: Verifies `locked_out_user` receives `"Epic sadface: Sorry, this user has been locked out."`.
- **Empty Credentials (`testCase3_EmptyFields_ShowsUsernameRequiredError`)**: Verifies `"Epic sadface: Username is required"` when both fields are empty.
- **Empty Password (`testCase4_EmptyPassword_ShowsPasswordRequiredError`)**: Verifies `"Epic sadface: Password is required"` when only username is provided.
- **Enter-Key Submission (`testCase5_EnterKeySubmit_RedirectsToInventory`)**: Submits credentials using `Keys.ENTER` and verifies redirection to `/inventory.html`.

### 2. Home / Inventory Page (`home_page.java` — 6 tests)
- **`validLogin`**: Verifies inventory container visibility, `"Products"` page title, and `"Swag Labs"` logo.
- **`sorting`**: Sorts products by Price (low to high) and verifies `"Sauce Labs Onesie"` appears first.
- **`openProduct`**: Navigates to the `"Sauce Labs Bike Light"` details view.
- **`addToCart`**: Adds a product from the inventory page and verifies the button changes to `"Remove"`.
- **`removeFromCart`**: Removes an added product and verifies the button reverts to `"Add to cart"`.
- **`Logout`**: Opens the side menu and logs out back to the login screen.

### 3. Shopping Cart (`Cart.java` — 6 tests)
- **`open_cart_page`**: Verifies navigation to `cart.html`.
- **`product_details_match_home_page`**: Confirms product name, description, and price (`$29.99`) match for `"Sauce Labs Backpack"`.
- **`five_products_badge_5`**: Adds 5 products and verifies the cart item count and badge show `5`.
- **`remove_one_product_badge_4`**: Removes 1 of 5 products and verifies the cart item count and badge update to `4`.
- **`continue_shopping_keeps_remove_buttons`**: Navigates back via **Continue Shopping** and checks that `"Remove"` states persist.
- **`checkout_opens_information_page`**: Clicks **Checkout** and verifies navigation to `checkout-step-one.html`.

### 4. Checkout (`Checkout.java` — 6 tests)
Tests checkout completion and empty-form validation (`"Error: First Name is required"`) across three SauceDemo user personas:
- `standard_user`: `validData`, `EmptyData`
- `problem_user`: `validData_problem`, `EmptyData_problem`
- `error_user`: `validData_error`, `EmptyData_error`

### 5. Logout (`Logout.java` — 5 tests)
- **`testCase1`**: Verifies URL returns to `https://www.saucedemo.com/` after logout.
- **`testCase2`**: Verifies the login button is visible after logout.
- **`testCase3`**: Verifies the inventory container is removed from the DOM after logout.
- **`testCase4`**: Verifies the logout link is visible inside the burger menu.
- **`testCase5`**: Verifies navigating **Back** in the browser after logout does not grant access to `/inventory`.

### 6. Integration (`Integration.java` — 6 tests & `Integration_Testing.java` — 6 tests)
- **`login_HomePage_Cart`**: Login → Home Page → Add item → Verify cart badge and cart contents.
- **`dynamicCatalogue_Cart`**: Login → Sort price low-to-high → Add sorted item → Verify cart item & price.
- **`dynamicCatalogue_Navigation_Cart`**: Product details → Add to cart → Back to products → Remove in cart → Continue Shopping state reset.
- **`homePage_Cart_Checkout`**: Multi-item cart → Checkout overview (`Item total: $39.98`, `Total: $43.18`) → Order completion → Back Home state reset.
- **`cart_Navigation_Checkout`**: Cart → Checkout Step One → Cancel → Continue Shopping state preservation.
- **`login_Cart_Navigation_Logout`**: Add item → Logout → Verify direct `/inventory.html` access is blocked → Log back in → Verify cart badge persists.
- **`Integration_Testing.java`**: Additional checkout validation and completion coverage across `standard_user`, `problem_user`, and `error_user`.

### 7. End-to-End (`E2E.java` — 3 tests)
- **`testcase1`**: Full user journey using `SoftAssert`: footer check, all 4 sorting options, cart add/remove, product details, Dynamic Catalogue lazy loading, checkout calculation (`Item total: $39.98`), order completion, **Reset App State**, and logout.
- **`testcase2`**: Checkout empty-form validation error followed by successful form submission and order completion.
- **`testcase3`**: Multi-item cart addition, item removal inside cart, and logout verification.

---

## Reporting (`Reports.java`)

All primary test classes are annotated with `@Listeners(Reports.class)`. After each test run completes, `Reports` writes results to `Test12/Reports/<ClassName>_<timestamp>/`:
- **`TestResults.csv`** — Lists each executed test method and its `PASS` / `FAIL` status.
- **`BugReport.csv`** — Captures failed test names and their assertion/exception descriptions.

### Recorded Test Results Summary (in `Test12/Reports/`)

| Test Suite | Latest Report Folder | Passed | Failed | Notes |
| :--- | :--- | :---: | :---: | :--- |
| `login` | `login_1795551424195` | 5 | 0 | All login tests passed |
| `home_page` | `home_page_1795548414880` | 6 | 0 | All home page tests passed |
| `Cart` | `Cart_1795548431210` | 6 | 0 | All cart tests passed |
| `Checkout` | `Checkout_1795548394147` | 4 | 2 | `validData_problem` & `validData_error` failed due to intentional `problem_user` / `error_user` checkout defects on Swag Labs |
| `Logout` | `Logout_1795551844868` | 5 | 0 | All logout tests passed |
| `Integration` | `Integration_1795548582230` | 6 | 0 | All integration flows passed |
| `E2E` | `E2E_1795548615004` | 3 | 0 | All E2E flows passed |

---

## Prerequisites & Running the Tests

### Prerequisites
- **JDK** (configured for Java `26` in `Test12/pom.xml`; adjust `maven.compiler.source` / `maven.compiler.target` if running on another JDK version)
- **Apache Maven**
- **Google Chrome** and compatible **ChromeDriver**

> **Note on ChromeDriver Path:** `home_page.java`, `Cart.java`, `Checkout.java`, `Logout.java`, `Integration.java`, `Integration_Testing.java`, and `E2E.java` currently set:
> ```java
> System.setProperty("webdriver.chrome.driver", "E:\\Testing\\chromedriver-win64 (1)\\chromedriver-win64\\chromedriver.exe");
> ```
> Update or remove this `System.setProperty(...)` line (as in `login.java`, which relies on Selenium Manager) when running on Linux/macOS or a different local path.

### Run with Maven

```bash
cd Test12
mvn test
```

You can also run individual test classes directly from your IDE (IntelliJ IDEA / Eclipse) using the TestNG runner, or via Maven:

```bash
mvn test -Dtest=login
```
