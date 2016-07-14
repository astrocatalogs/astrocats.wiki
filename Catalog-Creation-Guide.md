Guide to creating a new **AstroCatalogs** catalog.

This guide walks you through the creation of a new catalog using the **AstroCats** framework.  The package, and this guide, are still in development.  Feel free to visit our [Slack Chat: AstroChats](https://astrochats.slack.com/messages/general/) to ask question or get help, or to [submit an issue](https://github.com/astrocatalogs/astrocats/issues) about bugs you encounter.

To create your own Catalog:
* [1) Download:](#clone) Clone the **AstroCats** source code and an existing Catalog to use as a template.
* [2) Personalize:](#personalize) Create a new directory for your catalog and copy the existing catalog code into it.
* [3) Import:](#import) Write functions to assemble your catalog's data.
* [4) Decorate:](#decorate) Design template HTML files which we'll use to generate your catalog's webpage.

<a name='clone'>
## 1) Download: Clone the Source ##
For details see the [['Cloning' section of the AstroCats Overview page|AstroCats-Overview#cloning]].
Start by cloning the `astrocats` framework package, that each particular catalog builds on
```
git clone git@github.com:astrocatalogs/astrocats.git
```
Move into the `astrocats` directory, and then clone the desired existing catalog---for example, the [Open Supernova Catalog](https://github.com/astrocatalogs/supernovae):
```
cd astrocats
git clone git@github.com:astrocatalogs/supernovae.git
```
The `astrocats` package provides the framework for any and all catalogs, while each individual catalog placed in the `astrocats` directory (e.g. `astrocats/supernovae`) contains the code specific for importing, processing and analyzing the particular target data.

Note that the current structure of the code does not support 'installation' (e.g. using a `setup.py`) script, and instead relies on maintaining a proper (and **static**) python module file-structure.  This means that certain directories (like individual catalogs) need to remain in the correct places relative to the overall `astrocats` directory.

Before creating your own catalog, try to run 

<a name='personalize'>
## 2) Personalize: Create your Catalog directory ##

<a name='import'>
## 3) Import: Write functions to import your data ##

<a name='decorate'>
## 4) Decorate: Design template HTML files for your webpage ##