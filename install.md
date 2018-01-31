# Installing TissueLab using Conda

### Table of Contents
* [Prerequisite : Install Miniconda](#prerequisite--install-miniconda)
* [User Procedure](#user-procedure)
* [Running TissueLab](#running-tissuelab)
* [Developer Procedure](#developer-procedure)
***


Conda is a tool to install and manage different software libraries, possibly at different versions, into independent system configurations called *environments*. Each environment has a name and stores its own version of each library (distinct from the one of your general system) so that you can make installations that would be incompatible with the rest of your system without impacting its functioning and breaking everything!

Concretely, miniconda will create a new directory for each environment where it will download libraries, binaries and packages. The command `source activate environment_name` modifies your environment variables (e.g. PATH, PYTHONPATH) so that your system points onto this directory. To recover your general system installation, you simply need to run the command `source deactivate`.
 
TissueLab has its own set of required libraries at specific versions, and the safest way to install it and its requirements without affecting the rest of your system is to do it through a new independent conda environment.

## Prerequisite : Install Miniconda

* Download the miniconda installer from the official website repo.continuum.io

  * LINUX: https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh

  * MAC: https://repo.continuum.io/miniconda/Miniconda2-latest-MacOSX-x86_64.sh

  * Windows: https://repo.continuum.io/miniconda/Miniconda2-latest-Windows-x86_64.exe

  >You can also use `wget` to perform this download from a shell (LINUX or MAC):
  >
  >    * LINUX: `wget https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh`


* Install **miniconda** by running the installer: 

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

  > During the installation you will be asked a number of choices 
  >
  >    * You can set up the directory of your choice when asked, e.g. `~/.miniconda`
  >
  >    * Make sure to answer YES when asked to add conda to your PATH

* You should now have miniconda properly installed; test your installation by running `conda` in a terminal to make sure the command is found

## User Procedure

TissueLab is a Python-written software, compatible with the version 2.7 of the Python language. Conda comes with different versions of Python, independent from the one of your system, and it is possible to select which one will be used by each conda environment.

* Create a new conda environment where to install TissueLab (named `tissuelab-env` for instance)

```
conda create -n tissuelab-env -y python=2.7
```

* Activate the environment

```
source activate tissuelab-env
```

> The environment can be deactivated to recover your general system using
>
> ```
> source deactivate
> ```

Once the environment is activated, anything conda installs will be stored in the specific environment directory under the miniconda directory you specified during the installation. You can see the path to this directory using the command:

```
echo $CONDA_PREFIX
```

The last stable version of the TissueLab software is stored as a package named tissuelab.tissuelab on the conda servers in our repository named tissuelab (conda calls these repositories *channels*). This channel also contains other packages developed by our team. Installing the package this way will automatically pull all the dependencies (including both third-party packages -Qt, numpy, VTK- and some of the packages stored on the same channel) and install them in the conda environment directory.

* Install TissueLab and its dependencies from the tissuelab channel:

```
conda install -c tissuelab tissuelab.tissuelab
```

## Running TissueLab

Open a terminal window, and activate the conda environment where TissueLab has been installed

```
source activate tissuelab-env
```

Launch the OpenAleaLab application with the *Tissue* extension to have access to the functionalities of TissueLab

```
oalab -e tissue
```

## Developer Procedure

Alternatively, if you wish to contribute to the TissueLab project or simply want to use experimental, development branches of the software, it is necessary that you get access to the source code of the libraries developed by our team. This code is made freely available on the code hosting platform [GitHub](https://github.com/VirtualPlants) under the CECILL-C license.

The first step consists in creating a new conda environment that will contain all the third-party dependencies of the software. Conda offers the possibility of creating an environment directly from a YAML file listing dependency libraries (along with their version) and the channels where to find them. 

* Create a file called `tissuelab-dev.yml` in your home directory containing the following:

```
name: tissuelab-dev
channels:
  - openalea
  - tissuelab
  - defaults
dependencies:
  - python=2.7
  - ipython-qtconsole=3.2.1
  - jinja2
  - numpy
  - scipy=0.16
  - matplotlib=1.5.1
  - pandas
  - pillow
  - vtk=5
  - nose
  - openalea.sconsx
  - pyqode.python
  - zeroc-ice
```
* In a new terminal window, go to your home directory and create the environment and activate it :

```
conda env create -f tissuelab-dev.yml
source activate tissuelab-dev
```

The dependencies required to run TissueLab (IPython, NumPy, VTK, and so on) are now installed. The software itself is stored on GitHub in different repositories corresponding to different functionalities. It will be necessary to download and install them all to install TissueLab. To do so, you can create a new directory where to place source code, if you don't already have one, for instance :

```
mkdir ~/Development
cd ~/Development
```

The source code needs to be downloaded one repository at a time, and the corresponding Python package(s) installed into your system by executing the `setup.py` installation file :

```
git clone https://github.com/openalea/openalea.git
cd openalea
git checkout develop
python multisetup.py develop --prefix=$CONDA_PREFIX
cd ..
```

> In case of errors, you may have to do `export PREFIX=$CONDA_PREFIX`

```
git clone https://github.com/openalea/openalea-components.git
cd openalea-components
git checkout develop
cd container
python setup.py develop --prefix=$CONDA_PREFIX
cd ..
cd image
python setup.py develop --prefix=$CONDA_PREFIX
cd ../..
```
```
git clone https://github.com/VirtualPlants/cellcomplex.git
cd cellcomplex
git checkout develop
python setup.py develop --prefix=$CONDA_PREFIX
cd ..
```
```
git clone https://github.com/VirtualPlants/tissuelab.git
cd tissuelab
git checkout develop
python setup.py develop --prefix=$CONDA_PREFIX
cd ..
```

```
git clone https://github.com/VirtualPlants/tissue_analysis.git
cd tissue_analysis
python setup.py develop --prefix=$CONDA_PREFIX
cd ..
```

```
git clone https://github.com/VirtualPlants/timagetk.git
cd timagetk
python setup.py develop --prefix=$CONDA_PREFIX
cd ..
```