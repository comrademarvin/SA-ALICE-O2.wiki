There are a variety of ways in which O2 can be installed/accessed, where the choice will depend on the usage requirements of the user. As already mentioned, a build of O2 Core is always required and needs to be installed/accessed in some manner. Here are some of the installation/access options:

1. Local Build

A full local build is only recommended for Unix machines (Linux or MacOS) that have 16GB or more RAM, as the O2 software is computationally expensive. A detailed guide on using AliBuild for a local installation can be found at [Installation via AliBuild](https://alice-doc.github.io/alice-analysis-tutorial/building/custom.html).

It is strongly recommend to fork the O2 github repositories (as linked in [[What is O2?]]) and then clone from your forked instance. This is also strictly required when doing development, where you will need to make your own branches.

The O2 framework is dependant on many libraries (such as ROOT, Pythia and GEANT) which need to be installed with the compatible versions. In principle, AliBuild should completely take care of this, but yet conflicts can arise during the installation process. Thus, when encountering errors during the installation process it is recommend to start by checking the list and versions of libraries installed on your machine - on MacOS this can be done with `brew list`.

2. CMFS

  

