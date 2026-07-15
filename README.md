# Testing

*Note this README is a skeleton with placeholder sections and values
that should be replaced or deleted as required as emphasised text.*

The intent of this project is to…

## Description

*Longer description describing the problem and the analysis performed.*

### Assumptions

*Add important assumptions used in the analysis here.*

### QA status

*Add details of QA status here.*

## Usage

### Installing the project

*How to install the project. This should include instructions on any required set up of environment variables and data in enough detail that another analyst in DHSC could use them to run your analysis. Alternatively, guidance on where to find these set up instructions on the internal file system can be provided (do not put SharePoint links on GitHub). The below are the usual steps required.*

Open git bash in the directory where you want to store the code and clone the repository:

```shell
git clone https://github.com/dhsc-govuk-internal/testing
```

Change to the project's *base directory*:

```shell
cd testing
```

Create the conda environment for running the code:

```shell
conda env create -f environment.yaml
```

*Include the below if your code requires environment variables.*

Create an environment variable file:

```shell
touch .env
```

The environment variable (`.env`) file needs to contain the following...

*Include the below if your code requires input.*

Copy the following files into the `./input` folder of the project:

*Explain input data sources etc.*

### Running the project

Ensure that the project conda environment is activated by running:

```shell
conda activate testing-env
```

Then run the following command in the project's *base directory*:

```shell
python main.py
```

## Contributing

Contributions are welcome! For details of how to develop the code please read [CONTRIBUTING](docs/CONTRIBUTING.md).

## Code of Conduct

Please note that this project is released with a [Contributor Code of
Conduct](https://dhsc-govuk-internal.github.io/user-guide.github.io/code-of-conduct.html).
By contributing to this project, you agree to abide by its terms.

## Licence

Unless stated otherwise, the codebase is released under the MIT License.
This covers both the codebase and any sample code in the documentation.
The documentation is © Crown copyright and available under the terms of
the [Open Government 3.0
licence](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
