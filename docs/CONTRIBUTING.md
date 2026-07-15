# Contributing

This guide explains how to develop the project and contribute towards the code base.

> Please note that this project is released with a [Contributor Code of Conduct](https://dhsc-govuk-internal.github.io/user-guide.github.io/code-of-conduct.html). By contributing to this project, you agree to abide by its terms.

> Developers should follow the instructions in this document.

## Workflow:

1. If you find an issue with this repo or have a suggestion for development please file a github issue.

2. If you would like to contribute to the project please make sure you talk to the repo maintainers first.

3. Clone the repository, and check out a new branch to work on.

4. Pull request changes and let the repo maintainers know your work is ready for review.

## Development setup

### Installation

Follow the instructions given in the project `README.md` under [Installing the project](../README.md#installing-the-project).

In the project's *base directory* and with the *conda environment activated*, install the pre-commit hooks:

```shell
pre-commit install
```

> Do not skip installing pre-commit hooks.

### Launching VS Code

To ensure that your conda environment is used for the pre-commit hooks in Visual Studio Code (VS Code) open git bash and activate the environment:

```shell
conda activate testing-env
```

Then launch VS Code by running:

```shell
code
```

You can now open the project folder as normal from within VS Code.

## Updating conda environment file

After adding new dependencies to the project with `pip install ...` (for Python packages) or `conda install ...` (for non-Python dependencies) you will need to update the conda environment file.

To update the project's conda environment file, open git bash in the *base directory* and activate the environment:

```shell
conda activate testing-env
```

Then recreate the conda environment file by running:

```shell
conda env export > environment.yaml
```

This will allow others to use the same dependencies when working on and running the code.

## Updating existing conda environment

If you already created the environment before, but the project's conda environment file has been updated by someone else, you need to update your existing environment to match these changes. 

Open git bash in the *base directory* and activate the environment:

```shell
conda activate testing-env
```

Then update the conda environment by running:

```shell
conda env update -f environment.yaml --prune
```

## Project structure

```
├── .gitignore                <- Files and folders to be excluded from version control not in input or output
├── .pre-commit-config.yaml   <- Settings for pre-commit hooks
├── .ruff.toml                <- Settings for `ruff` style checker and formatter
├── environment.yaml          <- Conda environment file
├── LICENSE.md                <- Standard DHSC license file
├── main.py                   <- Entrypoint to code and sets up code requirements (logging, configuration files, etc)
├── README.md                 <- Main README.
├── docs                      <- Folder for details docs and developer documentation
|   └── CONTRIBUTING.md       <- More detailed instructions for developing code
├── input                     <- Folder for code inputs (data and configuration files)
|   └── .gitignore            <- Excludes folder contents from version control
├── notebooks                 <- Folder for Jupyter, Quarto notebooks etc. (`.ipynb`, `.qmd` etc.)
├── output                    <- Folder for code output
|   └── .gitignore            <- Excludes folder contents from version control
└── src                       <- Folder for Python source code files
    ├── analysis.py           <- Example analysis function
    ├── config_handler.py     <- Helper functions to read yaml configuration files
    └── dhsc_logger.py        <- Helper functions for logging
```

> Note to update the above file tree run `cmd //c tree //a //f` in Git Bash in the base directory of the project and then updating the formatting to match
