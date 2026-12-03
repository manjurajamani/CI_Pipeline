# Lesson 23 – CI Pipeline

**Done = my SauceDemo test suite runs automatically in GitHub Actions on every push, in headless mode, and publishes the test report.**

## What is CI?
**CI (Continuous Integration)** means every time I push code, a server automatically builds the project and runs all the tests. If a test breaks, I know within minutes — not days later.

## How it works
1. I push code to GitHub.
2. **GitHub Actions** reads `.github/workflows/ci.yml` and starts a fresh Ubuntu machine.
3. It installs Java 17 and runs `mvn test`.
4. The tests run in **headless Chrome** (no window — CI machines have no screen).
5. The TestNG report is **published as an artifact** — downloadable from the Actions run page.

## Files
- `CITest.java` — 2 SauceDemo login tests, headless Chrome (`--headless=new`, `--no-sandbox`, `--disable-dev-shm-usage`)
- `.github/workflows/ci.yml` — the pipeline: checkout → JDK 17 → `mvn test` → upload report
- `pom.xml` — Maven dependencies (Selenium, TestNG)

**Site:** SauceDemo – https://www.saucedemo.com/

## How to run
- **Locally:** right-click `CITest.java` → **Run** (headless, so no window opens — watch the console).
- **In CI:** push to GitHub, then open the repo's **Actions** tab → click the run → see the test results and download the **test-report** artifact.

## What I learned
- CI runs my tests on **every push** — broken code is caught immediately.
- **Headless mode** (`--headless=new`) is required on CI servers because they have no display.
- The workflow file lives in `.github/workflows/` and is written in YAML.
- `if: always()` on the upload step means the report is published even when tests fail.
- The green/red check on GitHub shows the result at a glance — this is how real teams work.