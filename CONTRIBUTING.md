# Contributing to Wagtail TinyTableBlock

Thank you for considering to help Wagtail TinyTableBlock.

We welcome all support, whether on bug reports, code, reviews, tests, documentation, translations or just feature requests.

## Working on an issue

👉 If an issue isn’t being worked on by anyone, go for it! **No need to ask "please assign me this issue".** Add a comment to claim the issue once you’re ready to start.

Always start work on issues or features by creating a new git branch from the most up-to-date `main` branch.
When ready, open a pull request with as detailed a description as possible, including a reference to the GitHub issue
number that the PR addresses or relates to. Use `Fixes #123`, `Closes #123` or `Addresses #123` when fixing an issue.
Use `Relates to #123` or `Part of #123` if addressing a small part of a multi-item issue.


## Reporting bugs

To report bugs, use our [issue tracker](https://github.com/torchbox/wagtail-tinytableblock/issues).


## Feature requests

Use our [issue tracker](https://github.com/torchbox/wagtail-tinytableblock/issues) for feature requests


## Code reviews

We welcome code reviews from everyone. You can see a list of [pull requests](https://github.com/torchbox/wagtail-tinytableblock/pulls)


## Triaging issues

We welcome help with triaging issues and pull requests. You can help by:

- Adding more details or your own perspective to bug reports or feature requests.
- Reviewing or otherwise offering your feedback on pull requests.


## Development instructions

### Install

To make changes to this project, first clone this repository:

```sh
git clone git@github.com:torchbox/wagtail-tinytableblock.git
cd wagtail-tinytableblock
```

With your preferred virtualenv activated, install testing dependencies:

```sh
pip install -e '.[testing]' -U
```

### prek / pre-commit

Note that this project uses [prek](https://prek.j178.dev/) / [pre-commit](https://github.com/pre-commit/pre-commit). To set up locally:

Using prek:
```shell
# if you don't have it yet, globally
$ pip install prek
# go to the project directory
$ cd wagtail-tinytableblock
# initialize prek
$ prek install

# Optional, run all checks once for this, then the checks will run only on the changed files
$ prek run --all-files
```

Using pre-commit:
```shell
# if you don't have it yet
$ pip install pre-commit
# go to the project directory
$ cd wagtail-tinytableblock
# initialize pre-commit
$ pre-commit install

# Optional, run all checks once for this, then the checks will run only on the changed files
$ pre-commit run --all-files
```

### How to run tests

Now you can run tests as shown below:

```sh
tox
```

or, you can run them for a specific environment `tox -e python3.14-django5.2-wagtail7.4` or specific test
`tox -e python3.14-django5.2-wagtail7.4 -- tests.test_utils.UtilsTestCase.test_sanitisation`

To run the test app interactively, use `tox -e interactive`, visit `http://127.0.0.1:8020/admin/` and log in with `admin`/`changeme`.
