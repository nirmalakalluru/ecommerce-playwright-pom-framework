# Ecommerce Playwright POM Framework

## 1. Project Overview

The **ecommerce-playwright-pom-framework** is an end-to-end test automation framework developed using **Playwright, JavaScript, and Page Object Model (POM)** design pattern.

This framework is designed to automate e-commerce application functionalities such as user login, product browsing, adding products to the shopping cart, and checkout workflows.

The framework follows a structured and reusable approach to improve test maintenance, readability, scalability, and reliability.

## 2. Technologies Used

- **Automation Tool:** Playwright
- **Programming Language:** JavaScript
- **Test Framework:** Playwright Test (`@playwright/test`)
- **Design Pattern:** Page Object Model (POM)
- **Test Data Management:** JSON
- **Browsers:** Chrome, Firefox, Safari
- **IDE:** Visual Studio Code
- **Version Control:** Git
- **Repository Hosting:** GitHub

## 3. Framework Features

- Page Object Model (POM) implementation.
- Reusable page classes and methods.
- Cross-browser testing.
- Data-driven testing using JSON files.
- Automated login and e-commerce workflows.
- Playwright assertions and validations.
- Test execution using browser-specific projects.
- HTML test reports.
- Easy maintenance and scalability.

## 4. Project Structure

```text
ecommerce-playwright-pom-framework/
│
├── tests/
│   ├── TC01_Registration.spec.js
│   ├── TC02_Login.spec.js
│   ├── TC03_ProductSearch.spec.js
│   ├── TC04_AddToCart.spec.js
│   └── TC05_Checkout.spec.js
│
├── pages/
│   ├── LoginPage.js
│   ├── HomePage.js
│   ├── ProductPage.js
│   └── CartPage.js
│
├── Utils/
│   └── CloudBerryStoreTestData.json
│
├── playwright.config.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

*Note: This is a suggested structure. Adjust the folders and filenames to match your actual project.*

## 5. Prerequisites

Make sure the following software is installed:

- Node.js
- npm
- Visual Studio Code
- Git
- Playwright

## 6. Installation and Setup

**Step 1: Clone the repository**

```bash
git clone <your-github-repository-url>
```

**Step 2: Navigate to the project directory**

```bash
cd ecommerce-playwright-pom-framework
```

**Step 3: Install dependencies**

```bash
npm install
```

**Step 4: Install Playwright browsers**

```bash
npx playwright install
```

## 7. Running Test Cases

**Run all test cases**

```bash
npx playwright test
```

**Run a specific test case**

```bash
npx playwright test tests/TC02_Login.spec.js
```

**Run tests in Chrome**

```bash
npx playwright test --project=chrome
```

**Run tests in Firefox**

```bash
npx playwright test --project=firefox
```

**Run tests in Safari**

```bash
npx playwright test --project=safari
```

**Run tests in headed mode**

```bash
npx playwright test --headed
```

**Run tests in debug mode**

```bash
npx playwright test --debug
```

## 8. View Playwright HTML Report

After test execution, generate and open the HTML report:

```bash
npx playwright show-report
```

The HTML report provides:
- Test execution status.
- Passed and failed test cases.
- Error details.
- Execution duration.
- Screenshots and traces when configured.

## 9. Page Object Model (POM)

This framework uses the Page Object Model design pattern.

Each application page has a separate JavaScript class containing:

- Page locators.
- Reusable methods.
- Page-specific actions.
- Navigation and validation methods.

**Benefits of POM:**

- Code reusability.
- Reduced code duplication.
- Easy maintenance.
- Improved readability.
- Better test organization.

## 10. Test Data Management

Test data is maintained separately from test scripts using JSON files.

Example:

```json
{
  "validUser": {
    "username": "testuser@example.com",
    "password": "TestPassword123"
  }
}
```

This approach helps separate test data from automation logic and makes test maintenance easier.

## 11. Git Commands

Initialize Git:

```bash
git init
```

Add files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Initial Playwright POM framework"
```

Push changes to GitHub:

```bash
git push origin main
```

## 12. Future Enhancements

- API testing integration.
- CI/CD integration using GitHub Actions.
- Parallel test execution.
- Environment-based configuration.
- Advanced reporting.
- Screenshot and video capture.
- Reusable test fixtures.
