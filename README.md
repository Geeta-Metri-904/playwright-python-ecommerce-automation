# SauceDemo UI Automation

Python, Playwright and Pytest test suite for the [SauceDemo](https://www.saucedemo.com/) e-commerce demo.

## Coverage

| Area | Scenarios |
|---|---|
| Login | Valid, invalid, locked and empty credentials |
| Inventory | Product listing, sorting and adding products |
| Cart | Adding, removing and multiple products |
| Checkout | Successful order and required first-name validation |
| Navigation | Logout |

## Framework

Page Object Model classes encapsulate page interactions. Pytest fixtures provide a fresh login page or an authenticated browser page. The suite includes markers, generated checkout data, HTML reporting and screenshots on test failure.

```text
config/             Application settings
pages/              Page objects
tests/              Test cases and fixtures
test_data/          External test data
utils/              Logging and test utilities
.github/workflows/  GitHub Actions workflow
```

## Run locally

Use Python 3.11. From PowerShell

```powershell
git clone https://github.com/Geeta-Metri-904/playwright-python-ecommerce-automation.git
cd playwright-python-ecommerce-automation
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m playwright install chromium
python -m pytest --browser chromium
```

On macOS or Linux, activate the environment with `source .venv/bin/activate`.

## Run a subset

```bash
python -m pytest -m smoke
python -m pytest -m regression
python -m pytest -m login
python -m pytest --headed
```

## Reports and CI

The HTML report is written to `reports/report.html`. Failed test calls capture screenshots under `screenshots/` when a browser page is available. Logs are written under `logs/`.

The [GitHub Actions workflow](.github/workflows/playwright.yml) installs Chromium and runs Pytest on pushes and pull requests targeting main or master. It attempts to upload reports and failure screenshots even when tests fail.

## Scope

This project demonstrates functional UI automation against a public demo. Results can depend on demo availability.

**Author** · [Geeta Metri](https://github.com/Geeta-Metri-904)
