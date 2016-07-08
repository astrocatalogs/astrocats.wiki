# AstroCats Overview #

**AstroCats** is a python package which enables astronomers to construct their own curated, dynamic and open-source catalogs of astronomical data.  The project uses a simple and light-weight framework to minimize the distance and difficulty between obtaining or constructing data, and making it easily available for the community.

## Quick Reference

* [Introduction](https://github.com/astrocatalogs/astrocats/blob/master/README.md): The top level README file,
* [Release Notes](https://github.com/astrocatalogs/astrocats/blob/master/CHANGES.md): `CHANGES.md` release notes and to-do items,
* [Development Notes](https://github.com/astrocatalogs/astrocats/blob/master/DEVELOP.md): `DEVELOP.md` internal development specifications.

---

## Installing **AstroCats** or an Existing **AstroCats** Catalog.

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

### Getting the Data
Catalogs don't generate their own data, they collect them from various input sources, process them, and then generate convenient output files.  The input data sources are generally contained in separate 'input' data repositories.  These repositories are downloaded by each catalogs import scripts.

## Developing a *New* Catalog
To start developing your own catalog, start by cloning the `astrocats` framework

### Clone the Framework

----

## The AstroCats Framework

