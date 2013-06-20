**Note: What is described below is what we want to create in the next few days, not what is available now.**

# Web Server: rootpy.org

The landing page for rootpy is at http://rootpy.org/ (contact: @ndawe)

At the moment it simply displays the rootpy Sphinx docs, but we want to set it up shortly so that rootpy.org is a top-level page (similar to ipython.org or astropy.org or scikit-image.org) generated via a sphinx project in a separate repo.
rootpy.org contains links to the following pages:

* ci.rootpy.org forwards to mac-ci.mooo.com and shows the Jenkins continuous integration (CI) dashboard.
* rootpy.org/rootpy/docs shows the docs of the latest released rootpy version
* rootpy.org/rootpy/devdocs shows the docs of the latest github master rootpy version
* rootpy.org/root_numpy/docs and rootpy.org/root_numpy/devdocs show the latest released and master root_numpy docs.
* rootpy.org/coverage/rootpy and rootpy.org/coverage/root_numpy show the latest coverage reports.

The rootpy and root_numpy docs are built on ci.rootpy.org, not gh-pages, because some parts of the documentation require e.g. ROOT and matplotlib and IPython nbconvert.
The docs, coverage reports etc. are uploaded from mac-ci.mooo.com to rootpy.org if the builds succeed (automatically for the devdocs, manually? for the docs).

TODO: add automatic pep8 checks and for fun https://github.com/pydata/vbench speed benchmarks.

# Continuous Integration

travis-ci.org is a free open source build service which integrates very nicely with github (e.g. automatic testing of pull requests). However there we can only test 64-bit Ubuntu with Python 2.7 and 3.2 and numpy 1.6 (because these can quickly be installed with apt-get).
We also want to support rootpy and root_numpy on Macs and other Linux versions, so we have set up a Jenkins continuous integration server.

## Travis

**Note: The instructions below will be updated.

We are using Travis to test on 64-bit Ubuntu:

* [rootpy on Travis](https://travis-ci.org/#!/rootpy/rootpy)
* [root_numpy on Travis](https://travis-ci.org/#!/rootpy/root_numpy)

This is using ROOT binaries produced on 64-bit Ubuntu 12.04 running in a Virtualbox.
Ping @cdeil if there is an issue and these binaries e.g. need to be reproduced.

Steps / commands to produce the binaries:

* Install [VirtualBox](https://www.virtualbox.org)
* Download an Ubuntu 12.04 desktop ISO disk image [here](http://www.ubuntu.com/download/desktop>), the desktop version has GNOME installed and is thus nicer to use than the server version, which doesn't come with a GUI.
* Install the ISO as a virtual machine and start it.
* Update, upgrade and install some essential tools: 
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install emacs23 vim subversion git
```
* Install the [ROOT build prerequisites](http://root.cern.ch/drupal/content/build-prerequisites>):
```
sudo apt-get install dpkg-dev make g++ gcc binutils libx11-dev libxpm-dev libxft-dev libxext-dev
```
* While you're at it, install these packages so that you are set up for local rootpy development to e.g. test changes before making them in .travis.yml and running them on travis-ci: 
```
sudo apt-get install python-dev python-nose python-numpy python-matplotlib python-tables ipython-notebook
sudo apt-get install python3-dev python3-nose python3-numpy ipython3
```
* Create a build directory:
```
mkdir ~/software
cd ~/software
mkdir ~/software/install
```
* Download all the ROOT versions you want to build [here](http://root.cern.ch/drupal/content/downloading-root):
```
svn co http://root.cern.ch/svn/root/tags/v5-34-07
svn co http://root.cern.ch/svn/root/tags/v5-32-04
```
* We will build each ROOT version for Python 2 and Python 3 in place, so make a copy for the Python 3 builds:
```
cp -r v5-34-03 v5-34-03_Python3
cp -r v5-32-04 v5-32-04_Python3
```
* Now we want to configure, build, install and make a tarball for each ROOT / Python version.
It is easiest to open four shells and do this in parallel to be able to go get a coffee.
To configure ROOT to use Python 3 a little trick is needed (see below).
```
  # Example: ROOT v5-34-03, Python 2:
  cd v5-34-03
  ./configure # Check output if python support was enabled
  make -j 4
  source bin/thisroot.sh
  # Check if PyROOT is OK (TBrowser will quickly pop up and close):
  python -c 'import ROOT; ROOT.TBrowser()'
  make DESTDIR=/tmp install
  mv /tmp/home/travis/software/v5-34-03 /home/travis/software/install/root_v5.34.03_Python_2.7
  cd /home/deil/software/install/
  tar zcvf root_v5.34.03_Python_2.7.tar.gz root_v5.34.03_Python_2.7
```
```
  # Example: ROOT v5-34-03, Python 3:
  cd v5-34-03_Python3
  # Make ROOT use Python 3
  mkdir bin && ln -s /usr/bin/python3 bin/python && export PATH=$PWD/bin:$PATH
  ./configure --with-python-libdir=/usr/lib/python3.2/config-3.2mu
  # The rest is analog to the Python 2 commands
```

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