[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/pypa/get-virtualenv/badge)](https://scorecard.dev/viewer/?uri=github.com/pypa/get-virtualenv)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16271/badge)](https://www.bestpractices.dev/projects/16271)

[Download virtualenv.pyz](https://bootstrap.pypa.io/virtualenv.pyz) to
[run virtualenv without installing it](https://virtualenv.pypa.io/en/latest/how-to/install.html). The
[virtualenv release scripts](https://github.com/pypa/virtualenv/tree/main/tasks) build the zipapp.

If a project bundles `virtualenv.pyz` and reports a missing pip wheel, check the bundled version before diagnosing a
platform issue. Run these commands with the same Python interpreter the project uses, from the directory containing its
zipapp.

```console
$ python virtualenv.pyz --version
$ curl -fsSL https://bootstrap.pypa.io/virtualenv.pyz -o latest.pyz
$ python latest.pyz --version
$ python latest.pyz test-env
```

If the newer zipapp creates the environment, update the project's bundled copy.
