Clone the `astrocats` and `supernovae` repositories.  Copy the `supernovae` file-structure when creating a new catalog.  Your file structure should look like this:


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
