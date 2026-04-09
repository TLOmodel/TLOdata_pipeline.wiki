# Installation

This guide is written for researchers who may be contributing data processing logic, reviewing outputs, or validating results. For researchers who may just want to run the pipeline to convert raw files into TLO resource files, please refer to [docker installation section](Docker)  


# What You Will Need

Before installing the pipeline, make sure you have the following available on your machine:

1. Git, for cloning the repository and keeping your local copy up to date
2. Python 3.11
3. A terminal or command-line interface
4. A code editor or IDE such as [VS Code](https://code.visualstudio.com/download) or [PyCharm](https://www.jetbrains.com/pycharm/download/)
5. Access to the raw input datasets needed for the components you want to run

It is strongly recommended that you use a virtual environment for the project. This keeps the pipeline dependencies isolated from other Python projects on your system and reduces version conflicts.

# Installation steps 

## Step 1: Clone the Repository

Start by cloning the repository to your local machine.

```
git clone https://github.com/TLOmodel/TLOdata_pipeline.git
cd TLOdata_pipeline
````

Cloning the repository gives you the complete project structure, including the framework code, component builders, tests, scripts, and configuration files.

## Step 2: Check Your Python Version

Before creating the environment, verify that you have a supported version of Python installed(python 3.11).

`python --version`

The pipeline is typically developed against Python 3.11. It is best to use exactly this version

If your machine has multiple Python installations, be explicit about which interpreter you use when creating the virtual environment.

## Step 3: Create a Virtual Environment

Create a dedicated virtual environment for the pipeline.

`python3.11 -m venv pipeline_env`

Then activate it.

On macOS and Linux

`source pipeline_env/bin/activate`

On Windows Command Prompt

`pipeline_env\Scripts\activate`

On Windows PowerShell

`.\pipeline_env\Scripts\Activate.ps1`

Once activated, your terminal prompt usually changes to show the environment name. That is a good sign that you are working inside the correct environment.

Using a dedicated environment is important because it allows the pipeline to use the package versions it expects, without interference from unrelated packages installed elsewhere on your machine.

## Step 4: Install the Pipeline in Editable Mode

Install the project in editable mode with development dependencies:
```
pip install -r requirements/dev.txt
pip install -e .
```

This step does two important things.

First, it installs the pipeline as a local package so that imports work correctly.

Second, it installs the development tools needed for common tasks such as:

1. running tests with pytest
2. formatting code with black
3. linting with ruff
4. static analysis with pylint

The -e flag means editable install. In practice, this means that changes you make to the source code are immediately reflected without needing to reinstall the package each time.

## Step 5: Verify the Installation

After installation, confirm that the package and tools are available.

Check the package import

`python -c "import pipeline; print('pipeline import successful')"`

Check pytest

`pytest --version`

Check formatting and lint tools
```
black --version
ruff --version
pylint --version
```
Run tests
`pytest tests`

If these commands work, your local environment is in a good state