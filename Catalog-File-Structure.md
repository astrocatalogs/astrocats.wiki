Clone the `astrocats` and `supernovae` repositories.  Copy the `supernovae` file-structure when creating a new catalog.  Your file structure should look like this:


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
