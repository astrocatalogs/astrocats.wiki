Clone the `astrocats` and `supernovae` repositories.  Copy the `supernovae` file-structure when creating a new catalog.  For concreteness, lets say that your new catalog is called `animals`.  The `animals` directory should then mimic the `supernovae` directory, with the core python files copied over.  Your file structure should look like the below, we're we've indicated the python files which should be copied.  Things like `__init__.py` files, and `main.py` can be copied over exactly, but some files should be renamed appropriately for your catalog (indicated in the tree below).  In this case, for example, the file which defines the overall catalog we've renamed `supernovae/supernovacatalog.py --> animals/animalcatalog.py`.

Your `animals` directory should also be a git repository.  Some of the subdirectories should actually be their own git repositories, these are indicated below with the comment `*repo*-dir`.

    astrocats/
        CHANGES.md
        compare.py
        DEVELOP.md
        LICENSE
        MANIFEST.in
        OSC-JSON-format.md
        README.md
        requirements.txt
        setup.cfg
        setup.py
        astrocats/             
            __init__.py        
            __main__.py
            main.py            
            README.md
            catalog/           
                [...]
            supernovae/        
                [...]
            animals/               # Your new catalog directory
                __init__.py
                animal.py          # Copy of `supernova.py`
                animalcatalog.py   # Copy of `supernovacatalog.py`
                main.py
                README.md          # General info about your catalog
                SCHEMA.md          # Specifications for output data
                input/
                    repos.json
                    tasks.json
                    external/      # *Repo*-dir for 'external' input
                    internal/      # *Repo*-dir for 'internal' input
                output/
                    cache/
                    animaloutput/  # *Repo*-dir for output
                tasks/
                    __init__.py
                    zoo.py         # Copy of one of the `supernovae/tasks` files
        docs/
            [...]
