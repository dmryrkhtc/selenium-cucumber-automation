# Selenium Cucumber Automation

UI test automation project for [SauceDemo](https://www.saucedemo.com), built with Java, Selenium WebDriver and Cucumber (BDD). I built it to practice the basics of a test automation framework.

## Tech stack
- Java, Gradle (Kotlin DSL)
- Selenium WebDriver 4.18
- Cucumber 7.15 + JUnit Platform
- SnakeYAML for configuration

## What is covered
**Login (`login.feature`)**
- Successful login with `standard_user`, `problem_user` and `performance_glitch_user` (Scenario Outline)
- Unsuccessful login with wrong credentials and with `locked_out_user`, checking the error message

**Products (`products.feature`)**
- All 6 products are listed after login
- Specific product titles are visible (e.g. Sauce Labs Backpack)

## Framework structure
```
src/test/java
├── hooks/            # start/quit driver, screenshot on failure
├── pages/            # Page Object Model: BasePage, LoginPage, ProductsPage
├── runners/          # TestRunner (JUnit Platform Suite)
├── stepdefinitions/  # step definitions for the feature files
└── utilities/        # DriverManager, ConfigReader
src/test/resources
├── features/         # login.feature, products.feature
└── application.yaml  # browser, url, timeout
```
- **Page Object Model:** common actions (click, type, waits, scroll, window switch) live in `BasePage`
- **Explicit waits** with `WebDriverWait` + `ExpectedConditions`
- **DriverManager:** a single WebDriver instance; Chrome, Firefox or Edge is chosen from the config
- **Screenshot on failure:** attached to the Cucumber report

## Configuration
`src/test/resources/application.yaml`
```yaml
browser: chrome
url: https://www.saucedemo.com
timeout: 5
```

## How to run
Requirements: JDK 17 or newer, Chrome
```
./gradlew test     # macOS / Linux
.\gradlew test     # Windows
```

## Planned improvements
- Use the username/password parameters in the products login step (currently hardcoded)
- HTML test report
- Run tests headless in GitHub Actions (CI)
- More scenarios: cart and checkout
