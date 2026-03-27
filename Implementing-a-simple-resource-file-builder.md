This page describes how to implement a new resource file builder in the pipeline framework

A resource file builder is responsible for reading one or more raw input datasets, transforming them into the standard resource-file outputs expected by the TLO model. In practice, this means turning external source files such as census tables, WPP spreadsheets, DHS exports, GBD datasets, health systems tables, or other research inputs into clean, validated, reproducible CSV resource files

This guide assumes you have already cloned the repository, created the Python environment, and can run the pipeline locally.

## Before you start

Make sure you are working from the latest version of the repository.

go to the where the repository is located on your machine

``cd TLOdata_pipeline``

switch to the master branch

``git checkout master``

pull the latest changes

``git pull``

Now create a feature branch for the builder you are about to add:

``git checkout -b feature/YOUR_NAME-my-resource-builder``

For example:

``git checkout -b feature/mnjowe-healthburden-gbd-builder``

## What a resource-file builder is supposed to do
A typical builder should do four things:
* Read its required raw source files
* Transform those inputs into the agreed resource-file structure
* Write the outputs to the correct component resource directory
* Validate that the generated outputs are complete, internally consistent, and aligned with expectations

## Create a new builder module
Choose the correct component location and create a new Python module for your builder.

For example, if you are adding a builder under demography:

``src/pipeline/components/demography/`` 

If you are adding one under health burden or health systems, place it under that component’s builders package instead

A common naming pattern is:

``src/pipeline/components/<component>/builders/<dataset>.py``

For example:

``src/pipeline/components/healthburden/builders/gbd.py``

Use the standard builder structure

A builder should follow the framework lifecycle that has been established for the pipeline:
```
__init__()
preflight()
load_data()
build()
validate()
```
These methods make the flow of work explicit and keep every builder consistent.

A minimal skeleton looks like this:
```
from __future__ import annotations

from pathlib import Path
import pandas as pd

from pipeline.core.builder import ResourceFileBuilder
from pipeline.core.context import BuildContext


class ExampleResourceBuilder(ResourceFileBuilder):
    """
    Example builder showing the standard structure for pipeline resource-file builders.
    """

    def __init__(self, ctx: BuildContext, *, dry_run: bool = False):
        super().__init__(ctx, dry_run=dry_run)

    def preflight(self) -> None:
        """
        Validate configuration and check that required input files exist before reading data.
        """
        pass

    def load_data(self) -> None:
        """
        Load all required raw datasets into memory.
        """
        pass

    def build(self, raw: Mapping[str, Any]) -> Mapping[str, pd.DataFrame]:
        """
        Transform raw inputs into one or more resource-file outputs.
        """
        pass

    def validate(self, outputs: Mapping[str, pd.DataFrame]) -> None:
        """
        Run post-build checks on generated outputs.
        """
        pass
```

## What each lifecycle method is for
### ``__init__()``

The constructor should initialise the builder and define the internal attributes it will use while running. This usually includes

* the framework context object
* the dry-run flag
* any parsed configuration specific to the builder

It is important to keep the constructor lightweight. Do not put heavy processing here. The constructor should only prepare the object and not to perform the build<br>
A good rule is: initialise state in ``__init__()``, check assumptions in ``preflight()``, read files in ``load_data()``, transform in ``build()``, and test results in ``validate()``

### ``preflight()``

This method should check that the build is able to run before any major processing begins

Typical checks include:

* required config keys are present
* required source files exist
* output directories can be resolved
* sheet names or expected file formats are defined
* country or component settings are valid

This is where you fail early with a clear error if something fundamental is missing.

For example, if your builder depends on three WPP Excel workbooks and one YAML mapping file, ``preflight()`` should confirm that all four are present before ``load_data()`` is called

### ``load_data()``

This method is responsible for reading the raw inputs into memory

Typical work done here includes:

* loading Excel sheets
* applying sheet-specific headers
* selecting columns
* storing loaded tables under descriptive keys in a dictionary 

For example:
```
def load_data(self) -> None:
    self.raw_tables["population_totals"] = pd.read_excel(
        self.input_dir / "census" / "population_tables.xlsx",
        sheet_name="A1",
    )

    self.raw_tables["age_distribution"] = pd.read_excel(
        self.input_dir / "census" / "population_tables.xlsx",
        sheet_name="A7",
    )
```

Try to keep ``load_data()`` focused on reading rather than transforming. Light cleanup is fine, but the main transformations should happen in ``build()``

### ``build()``

This is the core of the builder. It transforms the raw inputs into final resource-file tables

This is where you:

* clean imported data
* harmonise names and categories
* reshape wide tables to long format
* combine multiple source tables
* compute indicators or rates
* populate the final output tables
* write outputs if not in dry-run mode

### ``validate()``

Validation is not optional. A builder should not merely generate files; it should also defend their correctness

Typical validation includes:

* checking required output columns exist
* checking no unexpected nulls appear in key fields
* checking totals match source totals
* checking categories are within expected values
* checking uniqueness of key combinations
* checking outputs are non-empty
* checking values are within plausible bounds
