# Contributing to NINJA-IDE
There are many ways to contribute to the development of NINJA-IDE: reporting issues, submitting pull requests and requesting a feature.

After cloning the repo, check out the [issues list](https://github.com/ninja-ide/ninja-ide/issues) and start working!

## Cloning and Run
If you want to understand how NINJA-IDE works, you must obtain the source code and execute it locally.

### Getting the source code

```bash
git clone https://github.com/ninja-ide/ninja-ide.git
```

#### Requirements

- [Python](https://www.python.org/downloads/) 3 (version 2.x is **not** supported)
- [PySide2](https://wiki.qt.io/Qt_for_Python)

#### Installing on any OS

```bash
pip install pyside2
```

#### Run
Execute NINJA-IDE and logging in *debug* level:
```bash
python ninja-ide.py --loglevel=debug
```
## Work Branches
Even if you have push rights on the ninja-ide/ninja-ide repository, you should create a personal fork and create feature branches there when you need them. This keeps the main repository clean and your personal workflow cruft out of sight.

## Pull Requests
To accelerate the acceptance process of your pull requests, always create a pull request per issue and [link the issue in the pull request](https://github.com/blog/957-introducing-issue-mentions). Be sure to follow our [Code Guidelines](https://github.com/ninja-ide/ninja-ide/wiki/Coding-Guidelines). Pull requests should contain tests whenever possible.

## Translations
TODO