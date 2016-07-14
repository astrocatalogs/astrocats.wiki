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

#### 1.1) Clone the `astrocats` framework package:  
```
git clone git@github.com:astrocatalogs/astrocats.git
```

#### 1.2) Test the `astrocats.catalog` package: 
```
cd astrocats
python -m astrocats catalog import
```

#### 1.3) Clone a sample catalog (e.g. the [Open Supernova Catalog](https://github.com/astrocatalogs/supernovae)) into the `astrocats` package:
```
git clone git@github.com:astrocatalogs/supernovae.git astrocats/supernovae
```

#### 1.4) Test the sample catalog:
```
python -m astrocats supernovae import --tasks test
```

<a name='personalize'>
## 2) Personalize: Create your Catalog Structure ##
Now that the framework is in place, and runs, we can start creating a new catalog.

#### 2.1) Create a new directory for your catalog as a sibling to the `astrocats/catalog` and `astrocats/supernovae` directories.
Create a file/directory structure which mimics that of the `supernovae` (or other sample catalog) submodule, copying over the core python files to create a [[file-structure which looks like this|catalog-file-structure]].  The linked example shows which files and directories need to be copied/created using the example of an `animals` catalog.

<a name='import'>
## 3) Import: Write functions to import your data ##

<a name='decorate'>
## 4) Decorate: Design template HTML files for your webpage ##