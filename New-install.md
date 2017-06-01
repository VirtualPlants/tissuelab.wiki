# Installing TissueLab using Conda

Conda is a tool to install and manage different software libraries, binaries and packages, possibly at different versions, into independent system configurations called *environments*. Each environment has a name and stores its own version of each library (distinct from the one of your general system) so that you can make installations that would be incompatible with the rest of your system without impacting its functioning and breaking everything!

TissueLab has its own set of required libraries at specific versions, and the safest way to install it and its requirements without affecting the rest of your system is to do it through a new independent conda environment.

### Prerequisite

* Download the miniconda installer from the official website repo.continuum.io

  * LINUX: https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh

  * MAC: https://repo.continuum.io/miniconda/Miniconda2-latest-MacOSX-x86_64.sh

  * Windows: https://repo.continuum.io/miniconda/Miniconda2-latest-Windows-x86_64.exe


* Install **miniconda**, setting the directory of your choice when asked, e.g. `~/.miniconda`

* Make sure to answer YES when asked to add conda to your PATH

  * LINUX: Open a new terminal window, go to the directory where you downloaded the installer and run:

    ```
    bash Miniconda2-latest-Linux-x86_64.sh
    rm Miniconda2-latest-Linux-x86_64.sh
    ```

  * MAC: Open a new terminal window, go to the directory where you downloaded the installer and run:

    ```
    bash Miniconda2-latest-MacOSX-x86_64.sh
    rm Miniconda2-latest-Linux-x86_64.sh
    ```

  * Windows: Execute the installer and follow the instructions

* You should now have miniconda properly installed; test your installation by running `conda` in a terminal to make sure the command is found

## User Procedure


* Create a new conda environment (named tissuelab)

```
conda create -n tissuelab -y python=2.7
```

* Activate the environment

```
source activate tissuelab
```

* Install TissueLab and its dependencies

```
conda install -c tissuelab tissuelab.tissuelab
```
