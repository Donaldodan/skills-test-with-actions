# Testing Python pull requests with GitHub Actions

This GitHub Skills exercise uses two small calculation functions to make CI behavior easy to inspect. A pull request to main starts a compatibility matrix and a separate coverage check. The checks answer different questions. Does the code work across Python versions, and did the tests exercise the branches added by the change?

| Check | Configuration | What can fail the job |
| --- | --- | --- |
| Compatibility | Ubuntu 24.04 with Python 3.9, 3.10 and 3.11. Each matrix job runs flake8 and pytest. | Selected syntax and undefined-name checks or failing tests. The broader style pass exits successfully by design. |
| Coverage | Python 3.13 runs pytest with coverage, invokes a coverage-comment action and checks a 90% threshold. | A failing test, an earlier action error or measured coverage below the threshold. |

[Python matrix](.github/workflows/python-package.yml) · [Coverage workflow](.github/workflows/python-coverage.yml) · [Functions](src/calculations.py) · [Test cases](tests/calculations_test.py)

## Run the checks locally

Create a fresh Python 3.13 virtual environment and activate it. Run from the repository root:

~~~sh
python -m pip install -r requirements.txt
python -m pip install pytest==8.4.1 coverage==7.9 pytest-cov==6.2.1 flake8
python -m flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
python -m pytest --cov=src
python -m coverage report --fail-under=90
~~~

The test file covers zero and positive inputs as well as negative inputs that must raise `ValueError`. No cloud account or service credentials are required for local testing. The PR coverage workflow requests permission to write a comment. A contributor from a fork may have a read-only token, so inspect comment permissions separately from test failures.

## Evidence and next steps

The PR branch recorded a failed package check and subsequently passed both the package matrix and the coverage workflow. To investigate a red PR, open the individual matrix entry and check whether lint or pytest failed. For coverage, inspect missing statements before changing the threshold. A workflow declaration alone cannot certify that repository branch protection requires the check. [Failed matrix](https://github.com/Donaldodan/skills-test-with-actions/actions/runs/43593426428) · [Passing matrix](https://github.com/Donaldodan/skills-test-with-actions/actions/runs/43593819318) · [Passing coverage](https://github.com/Donaldodan/skills-test-with-actions/actions/runs/43593819307)

This project demonstrates pre-merge verification. It has no deployment target or runtime monitoring. A useful extension would document required checks and how outside contributors receive coverage feedback. Add a failing test that reproduces a behavior change before updating a function. [Original exercise](https://github.com/Donaldodan/skills-test-with-actions/issues/1) · [MIT license](LICENSE)
