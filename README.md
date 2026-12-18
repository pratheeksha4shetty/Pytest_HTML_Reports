# Pytest HTML Reports

## Project Overview

This project demonstrates automated test execution and HTML report generation using Python and the Pytest testing framework. It uses the `pytest-html` plugin to generate detailed and interactive HTML reports after test execution.

The project helps understand how automated test results can be documented in a structured format, making it easier to analyze passed and failed test cases.

## Extended Description

Pytest is a popular Python testing framework used to write and execute automated test cases. By integrating the `pytest-html` plugin, test execution results can be converted into an HTML report that can be viewed in a web browser.

In this project, different test scenarios are created to understand how Pytest identifies successful and failed test cases. The HTML reporting functionality captures execution details and presents them in a readable format.

The project includes test cases for login, homepage, and logout functionality. It also demonstrates how intentionally failed test cases appear in the generated report.

The main purpose of this project is to gain practical knowledge of Pytest reporting, test result analysis, and automation test execution.

## Technologies Used

- Python
- Pytest
- pytest-html
- Visual Studio Code
- Git
- GitHub

## Project Structure

```text
Pytest_HTML_Reports/
│
├── test_html_report.py
├── report.html
├── .gitignore
└── README.md
```

## Installation and Setup

**Step 1: Install Python**

Make sure Python is installed on your system.

**Step 2: Install Pytest**

```bash
pip install pytest
```

**Step 3: Install pytest-html plugin**

```bash
pip install pytest-html
```

## Test Scenarios

The following test scenarios are implemented:

| Test Case | Description | Expected Result |
|---|---|---|
| test_login | Verify login functionality | Pass |
| test_homepage | Verify homepage functionality | Pass |
| test_logout | Practice failed test execution | Fail intentionally |

## Execution

Run the following command in the terminal:

```bash
pytest -v -s test_html_report.py --html=report.html --self-contained-html
```

## HTML Report Generation

After executing the test cases, Pytest generates an HTML report named `report.html`.

The report provides:

- Total number of test cases executed.
- Passed test cases.
- Failed test cases.
- Execution status.
- Test execution details.
- Failure information.

Open `report.html` in a web browser to view the test results.

## Key Features

- Automated test execution using Pytest.
- HTML report generation using pytest-html.
- Identification of passed and failed test cases.
- Detailed test execution results.
- Browser-based report viewing.
- Self-contained HTML report generation.

## Learning Outcomes

- Understanding the Pytest testing framework.
- Installing and configuring the pytest-html plugin.
- Generating HTML reports.
- Executing test cases through the terminal.
- Analyzing passed and failed test results.
- Understanding automated test reporting.
- Managing automation projects using Git and GitHub.

## Project Objective

The objective of this project is to understand how HTML reports can be generated in Python automation testing using Pytest. It provides practical experience in test execution, report generation, result analysis, and maintaining test documentation.

## Author

Pratheeksha
