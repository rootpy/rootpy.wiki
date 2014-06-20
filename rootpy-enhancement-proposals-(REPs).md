Proposed improvements to the rootpy projects (rootpy, root_numpy, ...) are collected and summarized below. 

Have some spare cycles? Feel free to contribute to any of the following enhancements, or a new enhancement of your own.

### Core enhancements

* review, clean up, and prune existing code
* improve test coverage (target >90% coverage)
  * root_numpy already has 100% coverage but coverage is lacking in rootpy
* improve documentation
  * increase coverage
  * add missing API docs using the NumPy doc format: https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt
  * improve layout and organization of documentation at [rootpy.org](http://www.rootpy.org)
* automatic pythonizations (reduce the amount of boilerplate code in rootpy)
  * use rootpy's C++ method signature parsing ability https://github.com/rootpy/rootpy/blob/master/rootpy/utils/cpp.py
  * automatically create [descriptors](http://nbviewer.ipython.org/urls/gist.github.com/ChrisBeaumont/5758381/raw/descriptor_writeup.ipynb) from ROOT get/setters
  * automatic argument/return converters (colours, automate ``asrootpy()``)
  * automatic keyword argument support (or push this to the PyROOT side, although definitely possible in rootpy)
  * see https://github.com/rootpy/rootpy/pull/366
* improve the logger exception handling
  * might also require changes on the [Py]ROOT side
  * see https://github.com/rootpy/rootpy/issues/212
  * read https://github.com/rootpy/rootpy/blob/master/rootpy/logger/magic.py
* rewrite rootpy.batch or remove it (place in separate package)
  * support for remote workers?
  * benefit from blaze integration? (see below)

### Extra enhancements

* more code examples
* split Plottable mixin class into separate mixins for each ROOT TAtt[Line,Marker,Fill]
* pythonized text classes (TAttText, etc.)
* ascii-art histograms/graphs/functions! Yes.
  * http://root.cern.ch/phpBB3/viewtopic.php?f=3&t=14452#p75431
  * http://root.cern.ch/phpBB3/viewtopic.php?f=12&t=10786
* implement easier ways to position/size painted objects by absolute pixel dimensions instead of ROOT's default of using relative fractions of the pad width/height (hard to control in general).
* RooDataset <-> NumPy array conversion
  * new functions in root_numpy?
  * http://root.cern.ch/root/html/RooDataSet.html
* more RooFit/RooStats coverage
  * add common stats functions collected from various CINT macros floating around
  * automated RooWorkspace diagnostics (command-line tools and browser interface)
* subclass TMVA classes and implement useful pythonizations
  * quickly create TMVA datasets directly from NumPy arrays
    * new functions in root_numpy?
    * http://root.cern.ch/root/html524/TMVA__DataSet.html
  * apply TMVA classifiers/regressors directly on NumPy arrays
    * new functions in root_numpy?
  * compare TMVA with scikit-learn
    * see http://betatim.github.io/posts/matching-machine-learning/

### [Py]ROOT enhancements

* Python 3 support
  * PyROOT and root_numpy must support use of PyCapsules in addition to PyCObjects
* non-CPython support (PyPy)
  * watch development of PyPyROOT http://root.cern.ch/drupal/content/pypyroot
  * see https://github.com/rootpy/rootpy/pull/433
* Python-friendly PROOF
* fix components of ROOT that write directly on stdout instead of using ROOT's logging system. rootpy implements a rather hacky way of temporarily redirecting stdout to /dev/null to silence noisy ROOT function calls: https://github.com/rootpy/rootpy/blob/master/rootpy/utils/silence.py

### Interfacing with other Python packages

* improved IPython integration
  * embedded ROOT canvases that are interactive? JavaScript widget for IPython
  * fetch and cache ROOT documentation on-demand for a class/method/function
* ROOT <-> blaze: the next generation of NumPy
  * new package root_blaze or blazing_root? ;)
  * fork root_numpy?
  * direct ROOT -> blaze interface that supports out-of-core computation, and distributed or streamed data?
  * a large ROOT dataset (TChain/TTree) behaves transparently as one "in-memory" NumPy array
