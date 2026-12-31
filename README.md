# Selenium Automation Practice

This is one of the projects I worked on during a QA automation seminar using Python, Selenium and pytest.

I used https://the-internet.herokuapp.com/ to practice working with different elements in a browser.

Some of the things I tested were:

- Login with valid and invalid credentials
- Checkboxes
- JavaScript alerts
- Iframes
- Switching between browser windows

For the login tests, I also tried using the Page Object Model and reading different usernames and passwords from a CSV file.

I added a small function that takes a screenshot when a test fails.

## How to run

You will need Python and Google Chrome installed.

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run all tests:

```bash
pytest
```

To run only the login tests that use the CSV file:

```bash
pytest test_login_ddt.py
```
