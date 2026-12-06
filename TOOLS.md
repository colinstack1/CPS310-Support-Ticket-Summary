# Developer Tool Exploration

## Tool 1: Ruff

### What problem does this tool solve?

Ruff is a Python linting and formatting tool. It helps developers identify code-quality problems and maintain consistent formatting. It can also automatically reformat Python files.

### How did I use it?

I installed Ruff using pip in my project's virtual environment:

`python -m pip install ruff`

I used the following commands to check code quality and formatting:

- `python -m ruff check app.py test_app.py`
- `python -m ruff format --check app.py test_app.py`
- `python -m ruff format app.py test_app.py`

### What did it find, change, or automate?

Ruff initially reported that both Python files passed its linting checks. However, its formatting check identified that app.py needed formatting.

Ruff identified formatting improvements in the count_status() and count_priority() functions.

### What did I change in response?

I used Ruff to automatically format app.py. Later, after adding a new test, Ruff also identified formatting that needed to be corrected in test_app.py.

I applied the formatter and verified that both files passed the formatting check.

### Before and After

Before formatting, Ruff reported that one file needed to be reformatted and one file was already formatted.

After formatting, both files passed the formatting check. Ruff reported no linting issues.

All seven automated tests passed after the changes.

Evidence:
- 02_Ruff_Before.png
- 03_Ruff_After.png

### Would I use this tool again?

Yes. Ruff is useful because it quickly identifies formatting problems and helps maintain consistent Python code. I would use it in future projects to catch code-quality issues early.

---

## Tool 2: pytest-cov

### What problem does this tool solve?

pytest-cov is a pytest plugin that measures how much of a Python application is executed by automated tests. It helps developers identify code that has not been tested.

### How did I use it?

I installed pytest-cov using pip:

`python -m pip install pytest-cov`

I measured coverage using:

`python -m pytest --cov=app --cov-report=term-missing`

This displayed the coverage percentage and identified lines that were not covered by tests.

### What did it find, change, or automate?

The initial coverage report showed that only 69% of app.py was covered by the existing six tests.

The report identified that the main() function was not being tested.

### What did I change in response?

I added a new test called test_main_prints_summary() to test the main() function.

The test uses temporary configuration and CSV files, executes the application, and verifies that the correct summary is printed.

This increased the test count from six to seven.

### Before and After

Before the new test:
- 6 tests passed.
- Code coverage was 69%.
- 9 statements were not covered.

After the new test:
- 7 tests passed.
- Code coverage increased to 97%.
- Only 1 statement remained uncovered.

Evidence:
- 04_Coverage_Before.png
- 05_Coverage_After.png

### Would I use this tool again?

Yes. pytest-cov helped identify parts of my application that were not being tested. It was especially useful for finding the untested main() function and verifying that my additional test improved coverage.

---

## Overall Reflection

pytest-cov provided the most value to my project because it identified an important part of the application that was not covered by the original tests. By adding a test for the main() function, I increased code coverage from 69% to 97%.

Ruff was also useful because it improved code formatting and helped maintain consistent code quality. Both tools would be valuable in future Python development projects.
