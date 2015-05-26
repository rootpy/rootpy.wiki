**UNDER CONSTRUCTION**

# Web Server: rootpy.org

The landing page for rootpy is at http://rootpy.org/ (contact: @ndawe)

At the moment it simply displays the rootpy Sphinx docs, but we want to set it up shortly so that rootpy.org is a top-level page (similar to ipython.org or astropy.org or scikit-image.org) generated via a sphinx project in a separate repo.
rootpy.org contains links to the following pages:

* rootpy.org/docs will show the docs of the latest released rootpy version
* rootpy.org/devdocs will show the docs of the latest github master rootpy version
* rootpy.org/root_numpy/docs and rootpy.org/root_numpy/devdocs will show the latest released and master root_numpy docs.
* rootpy.org/coverage/rootpy and rootpy.org/coverage/root_numpy will show the latest coverage reports.

The rootpy and root_numpy docs are built on ci.rootpy.org, not gh-pages, because some parts of the documentation require e.g. ROOT and matplotlib and IPython nbconvert.
The docs, coverage reports etc. are uploaded from mac-ci.mooo.com to rootpy.org if the builds succeed (automatically for the devdocs, manually? for the docs).

TODO: add automatic pep8 checks and for fun https://github.com/pydata/vbench speed benchmarks.