**AstroCats** is a python package which enables astronomers to construct their own curated, dynamic and open-source catalogs of astronomical data.  The project uses a simple and light-weight framework to minimize the distance and difficulty between obtaining or constructing data, and making it easily available for the community.

## Contents

* [Installation / Getting Started](#installation)
    * [Cloning](#cloning)
    * [Running](#running)
    * [Creating a New Catalog](#developing)
* [AstroCats Framework (Code Guide)](#framework)
    * [Catalogs and Entries](#cats)
    * [Data and Dictionaries](#data)
    * [Tasks and Importing](#tasks)
* [Getting Help](#help)
    * [Join our Slack Chat](#chat)

## Quick Reference

* [Introduction ](https://github.com/astrocatalogs/astrocats/blob/master/README.md): The top level README file,
* [Release Notes](https://github.com/astrocatalogs/astrocats/blob/master/CHANGES.md): `CHANGES.md` release notes and to-do items,
* [Development Notes](https://github.com/astrocatalogs/astrocats/blob/master/DEVELOP.md): `DEVELOP.md` internal development specifications.


---

<a name="installation"/>

## Getting Started: Installing **AstroCats** or an Existing **AstroCats** Catalog.

<a name="cloning"/>

### Getting the Source
Start by cloning the `astrocats` framework package, that each particular catalog builds on:
```
git clone git@github.com:astrocatalogs/astrocats.git
```
Move into the `astrocats` directory, and then clone the desired existing catalog---for example, the [Open Supernova Catalog](https://github.com/astrocatalogs/supernovae):
```
cd astrocats
git clone git@github.com:astrocatalogs/supernovae.git
```
The `astrocats` package provides the framework for any and all catalogs, while each individual catalog placed in the `astrocats` directory (e.g. `astrocats/supernovae`) contains the code specific for importing, processing and analyzing the particular target data.

<a name="running"/>

### Running (Getting the Data)
Currently, the sole entry point for running/generating catalogs is running the overall `astrocats` package as a module.  For example, to get a list of parameters, cd to the `ROOT` directory (produced during the `git clone` of `astrocats`), and run:

```
python -m astrocats --help
```

The `python -m` runs the package as a module, `astrocats` is the name of the module, and the `--help` (or `-h`) prints the help information.

#### Setup / Configuration
Currently, AstroCats is *not* installed before use (e.g. using a `setup.py` script).  Instead it is simply run locally as a "module".  To perform some basic configuration for `astrocats` to run, you need to run the `setup` subcommand to start out:

```
python -m astrocats setup
```

#### Testing the Framework
Even though the `astrocats/catalog` submodule is only a *framework* for building individual catalogs (and no real astronomical data), it still has some of the basic routines which catalogs use with real data.  Things are configured so that the `catalog` submodule can itself be run as a test of the framework.  (Currently, this is inplace of having any proper `nosetests` or `unittests`).  This is a good way to test out the package.  Trying running `import` on the `catalog` package:

```
python -m astrocats catalog import
```

That should produce a lot of diagnostic output, and run to completion without any errors.

#### Running a specific catalog
This creates a `~/.config/astrocats/` directory and `astrocatsrc` configuration file inside of it with some basic default settings.

When running the `astrocats` module, the code looks for a specific catalog to run - and additional 'subcommands' and arguments are passed to that catalog.  For example, to run the 'import' functions of the `supernovae` catalog:

```
python -m astrocats supernovae import [--help]
```

Catalogs don't generate their own data, they collect them from various input sources, process them, and then generate convenient output files.  The input data sources are generally contained in separate 'input' data repositories.  These repositories are downloaded by each catalogs import scripts.

<a name="developing"/>

## Developing a *New* Catalog
To start developing your own catalog, start by [cloning the `astrocats` framework and a sample catalog (like `supernovae`)](#cloning).  If you want to create your own catalog, it will likely be easiest to start with a copy of an existing one (e.g. `supernovae`), that you then trim down and replace with the contents appropriate for your own purposes.

The `astrocats` framework shouldn't need any modification to work with your new catalog, but should issues occur, feel free to open an [issue](https://github.com/astrocatalogs/astrocats/issues).

For more information, visit our complete [Catalog Creation Guide|Catalog-Creation-Guide].

----

<a name="framework"/>

## The AstroCats Framework (Code Guide)

The `root` directory (`'astrocats'` if you've preserved the git repository name), contains a set of boilerplate files (e.g. the `README.md`) in addition to the primary `astrocats` directory---where all of the core source code lives.  That's primarily what we'll be discussing here.  Also in the `astrocats` directory are any installed catalogs, like the `'supernovae'` catalog.  With the `supernovae` catalog installed, the directory should look like the following, where we've added brief descriptions:

    astrocats/             # primary code directory
        catalog/           # Template/framework classes for all catalogs
            tasks/         # individual jobs to perform during import
                [...]
            utils/         # general purpose utility functions
                [...]
            __init__.py
            __main__.py
            main.py        # Primary entry point for the Catalog superclass
            catalog.py     # The top-level container class for each catalog
            catdict.py     # The bottom-level container class for data
            entry.py       # Class for a single catalog 'entry'
            [...]
            key.py         # class for data names and specifications
            [...]
            task.py        # class to manage import jobs (from `tasks/`)
        supernovae/        # the Supernovae-catalog-specific code
            [...]
        [...]/             # code belonging to other catalogs
            [...]
        __init__.py        # Initializes module, checks configuration file
        __main__.py
        main.py            # Primary entry point for all catalogs/operations
        README.md

**AstroCats** provides a set of general python classes (in the `catalog/` directory) for implementing each individual catalog.  Each catalog uses a top-level `Catalog` class (in `catalog.py`) which will manage the entire data-catalog, and all of its 'entries'.  Each of those 'entries' are represented by an `Entry` class.  The actual data (e.g. photometry, spectra, etc) are contained in additional, special-purpose classes stored within those entries.

<a name="cats"/>

### Catalogs and Entries ###

In the case of the `supernovae` catalog, the `Catalog` class is called `SupernovaCatalog` (contained in `supernovae/supernovacatalog`).  `SupernovaCatalog` is a subclass of the general `Catalog` super-class (in `astrocats/catalog/catalog`) --- meaning that it 'inherits' all of the built-in methods of the `Catalog` superclass.  Additional functionality for the supernovae catalog is created by adding methods to the `SupernovaCatalog`, or possibly 'overriding' existing methods.

The purpose of the `Catalog` classes (e.g. `SupernovaCatalog`) is to import, process and manage data representing 
each internal element of the catalog.  Inside the `Catalog` class are the subclasses `PATHS`, for storing/accessing file structure information (e.g. where to find the repositories for storing data), and `SCHEMA`, which manages the `json` formatting specifications for each catalog.

    class Catalog:
        class PATHS:
            def get_all_repo_folders()
            def get_repo_input_folders()
            ...
        class SCHEMA:
            HASH
            URL

Each catalog element is called an 'entry'.  'Entries' are structured in a similar way to the catalogs.  There is an `Entry` superclass (defined in `astrocats/catalog/entry.py`) which defines their general functionality.  The `supernovae` project contains a subclass of that called `Supernova` (in `supernovae/supernova.py`).  `Supernova` inherits and expands on the functionality of the `Entry` class.

When a `Catalog` runs its import functions, it loads data from whatever input sources are used into `Entry` instances.  After processing and cleaning that data, each `Entry` is saved to its own output file.  Additionally, a final output catalog is created containing all entries which can be easily presented online or analyzed programatically.

<a name="data"/>

### Data and Dictionaries ###
The current structure of **AstroCats** is designed around producing simple, human-readable output files --- in the form of [`json` files](https://docs.python.org/3.5/library/json.html).  The `json` standard is also especially convenient in python as it is almost identical to the basic [`dict`](https://docs.python.org/3/library/stdtypes.html#dict) (dictionary) data type.  `dict` are just collections of `key: value` pairs, where keys and values can be any data types.  For this reason, the data elements contained in each catalog `Entry` are basically just dictionaries --- with a few additional features.

Some the predefined data structures **AstroCats** provides are the: `Entry`, `Error`, `Key`, `KeyCollection`, `Photometry`, `Quantity`, and `Spectrum` classes.  Each of these are subclasses of the `CatDict` superclass (defined in [astrocatalogs/astrocats/catalog/catdict.py](https://github.com/astrocatalogs/astrocats/blob/master/astrocats/catalog/catdict.py)) which we describe here.

`CatDict` is a wrapper around an [`OrderedDict`](https://docs.python.org/3/library/collections.html#collections.OrderedDict)---just a dictionary that preserves the order in which `key: value` pairs are added.  In the end, all of the data in a `CatDict` (and `CatDict` subclasses, e.g. `Photometry`) can be set or accessed in the normal dictionary manner.  For example, consider an instance of `CatDict` (or subclass) called `cat_dict`.

```python
> cat_dict['name'] = 'An Example CatDict'
> print(cat_dict['name'])    
'An Example CatDict'
```

To avoid using literals as keys for each `CatDict` class, we use predefined instances of the `Key` class (defined in [astrocatalogs/astrocats/astrocats/catalog/key.py](https://github.com/astrocatalogs/astrocats/blob/master/astrocats/catalog/key.py)).  The `Key` class is basically just a `str` (string), with some additional attributes.  Instead of using the 'name' literal, in the example above, we could use a `Key` instance as follows:

```python
> NAME_KEY = Key('name')
> cat_dict[NAME_KEY] = 'Another Example CatDict'
> print(cat_dict[NAME_KEY])    
'Another Example CatDict'
> print(cat_dict)
{'name': 'Another Example CatDict'}
```

The purpose of the `Key` class is to provide some additional constraints for the values that they correspond to.  For example, we can require that the value corresponding to `NAME_KEY` (above) has to be a string, or is allowed to be a list of values, etc.  Consult the `Key` class documentation for specifics.

The subclasses of `CatDict` usually have a certain, predefined set of keys which they will contain.  The `KeyCollection` class is designed to hold the set of `Key` instances, corresponding to a particular `CatDict` subclass.  For example, the `Photometry` `CatDict`-subclass (defined in [astrocatalogs/astrocats/astrocats/catalog/photometry.py](https://github.com/astrocatalogs/astrocats/blob/master/astrocats/catalog/photometry.py)), will have keys like 'telescope', 'magnitude', 'time', etc.  These are all stored in the `PHOTOMETRY` `KeyCollection`-subclass (defined in the same file).  The above example keys can then be accessed via: {`PHOTOMETRY.TELESCOPE`, `PHOTOMETRY.MAGNITUDE`, `PHOTOMETRY.TIME`}, and those `Key`s can also be used to enforce that the data values are of the appropriate types.

<a name="tasks"/>

### Tasks and Importing
One of the primary jobs of the `Catalog` class is to import the sources of catalog data and generating the output `json` data files that constitute the produced catalog.  The 'entry-point' (location in the code where the program/catalog is executed) for each catalog is the 'main.py' file in each Catalog's directory (e.g. [`astrocats/catalog/main.py`](https://github.com/astrocatalogs/astrocats/blob/master/astrocats/catalog/main.py)).  This file provides a `main(...)` function which actually initializes the `Catalog` (or sub-class) and chooses what operations to perform.  The operations are handled via 'subcommands' which are parsed using the [`argparse`](https://docs.python.org/3/library/argparse.html) module, inside the 'main.py' file.

The fundamental 'subcommand' for each catalog is 'import' in which the catalog data in downloaded, processes, and converted to output format.  When the 'import' subcommand is run, the `Catalog.import_data()` method is executed.  `import_data()` is then in charge of running a series of individual 'tasks' --- each of which represents a single or group of associated data sources.  The list of all tasks (for each catalog) is stored (manually) in the `input/tasks.json` file.  Each task entry is in the following format.

**Sample `task.json` entry:**
```json
"ucb_photo": {
    "nice_name": "%pre UCB photometry",
    "active": true,
    "update": false,
    "archived": true,
    "module": "supernovae.tasks.berkeley",
    "function": "do_ucb_photo",
    "groups": ["photometry"],
    "repo": "input/sne-external",
    "priority": 12
},
```

(This example is from the `supernovae` catalog.)

The key for the entire task entry is the **name** of the task.  When the task is called from the command line, this string is what will be passed.  The `"nice_name"` parameter is what will be printed in the log (or to the terminal) while the task is running.  The rest of the parameters determine how the task is run are described below.  For a detailed discussion of the task entries, and the `Task` class, see the [[Task Documentation **FIX: ADD DOCS**]].

**Description of task-entry parameters:**
```
"active" : bool, optional (default = 'true')
"update": bool, optional (default = 'false')
"archived": bool, optional (default = 'false')
"module": str,
    This is the path to the submodule containing the function to run for this task.  The path is relative to the `astrocats` directory.
"function": str,
    Name of the function to run for this task.  Must exist in the `"module"` file.
"groups": list of str,
    Groups of tasks that this one belongs to.  Allows for selective execution of certain, grouped tasks.
"repo": str,
    The data-repository in which cached and/or meta-data should be stored.  This should always be one of the 'input' data repositories.
"priority": int,
    A number determining the order in which tasks are run.  The ordering scheme is the same as array/list indexing in python, e.g. `[0, 1, 2, ..., 20, ... -11, -10, ..., -1]`, i.e. positive numbers low to high, then negative numbers high to low.
```

The purpose of the `"priority"` parameter is primarily two-fold:
* i) To ensure that certain tasks always run before or after others.  For example, the 'processing' type meta-tasks like `"merge_duplicates"` should always run after *all* of the actual data-collection tasks.
* ii) To maintain a deterministic execution order for reproducibility and testing purposes.  This also allows for the `--min-task-priority` and `--max-task-priority` command-line arguments when running `import` (e.g. `python -m astrocats supernovae import --min-task-priority 10`) which set only tasks above or below (respectively) a certain priority number to be run.

***FIX: ADD MORE HERE***


#### Notes on Writing Task Methods
* An individual `task` should include a set of data/entries which are naturally grouped together.  Usually that will be based on the source/format of the data.  The task should only include as much data as the user would want to import all-together (i.e. a single task method is the smallest unit of import).
* Each task function **should include documentation describing the structure of the (expected) data** and some basic checks to make sure that the received (e.g. downloaded) data meets those expectations.
* Each task function **should include documentation describing how the input data is being parsed / processed**.

<a name="help"/>

## Getting Help

<a name="chat"/>

### Join Our Slack Chat
We have a Slack Chat set up for discussing issues related to installing, using, and modifying AstroCats called [AstroChats](https://astrochats.slack.com/messages/general/). Feel free to join us and ask your questions!
