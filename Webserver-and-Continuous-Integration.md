**Note: What is described below is what we want to create in the next few days, not what is available now.**

# Webserver: rootpy.org

The landing page for rootpy is at http://rootpy.org/ (contact for this webserver: @ndawe)

At the moment it simply displays the rootpy Sphinx docs, but we want to set it up shortly so that rootpy.org is a top-level page (similar to ipython.org or astropy.org or scikit-image.org) generated via a sphinx project in a separate repo.
rootpy.org contains links to the following pages:

* ci.rootpy.org forwards to mac-ci.mooo.com and shows the Jenkins continuous integration (CI) dashboard.
* rootpy.org/rootpy/docs shows the docs of the latest released rootpy version
* rootpy.org/rootpy/devdocs shows the docs of the latest github master rootpy version
* rootpy.org/root_numpy/docs and rootpy.org/root_numpy/devdocs show the latest released and master root_numpy docs.
* rootpy.org/rootpy/coverage and rootpy.org/root_numpy/coverage show the latest coverage reports.

The rootpy and root_numpy docs are built on ci.rootpy.org, not gh-pages, because some parts of the documentation require e.g. ROOT and matplotlib and IPython nbconvert.
The docs, coverage reports etc. are uploaded from mac-ci.mooo.com to rootpy.org if the builds succeed (automatically for the devdocs, manually? for the docs).

TODO: add automatic pep8 checks and for fun https://github.com/pydata/vbench speed benchmarks.

# Continuous integration: ci.rootpy.org

travis-ci.org is a free open source build service which integrates very nicely with github (e.g. automatic testing of pull requests). However there we can only test 32-bit Ubuntu with Python 2.7 and 3.2 and numpy 1.6 (because these can quickly be installed with apt-get).
We also want to support rootpy and root_numpy on Macs and other Linux versions, so we have set up a Jenkins continuous integration server.

## Travis

We are using Travis to test on 32-bit Ubuntu:

* [rootpy on Travis](https://travis-ci.org/#!/rootpy/rootpy)
* [root_numpy on Travis](https://travis-ci.org/#!/rootpy/root_numpy)

This is using ROOT binaries produced by @cdeil on 32-bit Ubuntu 12.04 running in a Virtualbox (TODO: add documentation on commands to do this), then uploaded here: https://github.com/downloads/cdeil/root_numpy

## Jenkins

The rootpy Jenkins dashboard is at https://ci.rootpy.org , which forwards to mac-ci.mooo.com .
We have the following machines available for Jenkins builds and for ssh access for developers to debug issues:

* mac-ci.mooo.com is a MacBook with a 2 GHz dual-core Intel CPU with 6 GB RAM and a 500 GB disk running OS X 10.7 Lion maintained by @cdeil .
* noel.mine.nu is a Mac mini with a 1.25 GHz single-core PowerPC with 1 GB RAM and a 40 GB disk running OS X 10.4 Tiger maintained by @ndawe .

* TODO: Does someone have a Linux box available as a Jenkins build slave to install a variety of Linuxes as [Virtualbox](https://www.virtualbox.org) virtual machines (VMs) via [Vagrant](http://vagrantup.com)? If not we can use mac-ci.mooo.com for that, but that machine isn't very powerful.

The more, the merrier, especially with ROOT and rootpy some problems only show up with certain configurations, so it's good to test on a variety of machines and have developer ssh access to those to debug issues.

Currently we are testing the following projects on Jenkins:

* rootpy
* root_numpy
* ... TODO: describe build matrix (i.e. compiler / Python / ROOT versions)

Feel free to contact the rootpy-dev mailing list if you want to contribute (with a Linux box, or setting up software and builds) or add your scientific python project (as long as there's build capacity), or contact @ndawe or @cdeil directly.

