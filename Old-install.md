# TissueLab Installation Procedure

### Prerequisite

* Install **miniconda** to the directory of your choice, e.g. `~/.miniconda`

> - LINUX:

```
wget https://repo.continuum.io/miniconda/Miniconda-latest-Linux-x86_64.sh
bash Miniconda-latest-Linux-x86_64.sh
```
>  - MAC:

```
wget https://repo.continuum.io/miniconda/Miniconda-latest-MacOSX-x86_64.sh
bash Miniconda-latest-MacOSX-x86_64.sh
```

> - Windows:

Download and execute the installer:
https://repo.continuum.io/miniconda/Miniconda2-latest-Windows-x86_64.exe

* Activate **conda**

```
CONDA_ROOT=`conda info --root`
source ${CONDA_ROOT}/bin/activate root
```

## User Procedure

* Create a new conda environment (named tissuelab)

```
conda create -n tissuelab -y python
```

* Activate the environment

```
source activate tissuelab
```

* Install the dependencies and populate the environment

```
conda install -c openalea openalea.oalab openalea.components -y
conda install -c openalea openalea.deploy openalea.sconsx -y
conda install -c conda-forge numpy scipy matplotlib vtk -y
```

* Install **TissueLab**

```
pip install git+https://github.com/VirtualPlants/tissuelab.git
```

* Install cellcomplex

```
pip install git+https://github.com/VirtualPlants/cellcomplex.git
```


## Developer procedure

* Install **git**

* Create a file called `tissuelab.yml` containing the list of dependencies

```
name: tissuelab
channels:
  - openalea
  - defaults
dependencies:
  - python=2.7
  - ipython-qtconsole=3.2.1
  - jinja2
  - numpy
  - scipy
  - matplotlib=1.5.1
  - pandas
  - pillow
  - vtk
  - openalea.sconsx
  - pip:
      - pyqode.python
```  
 
* Define a new **conda** environment 
 
```
conda env create -f tissuelab.yml
``` 

* Activate the environment

```
source activate tissuelab
```

* Download the OpenAlea sources and TissueLab packages to the directory of your choice and install them

> You may have to do 
> `export PREFIX=$CONDA_PREFIX`

```
git clone https://github.com/openalea/openalea.git
cd openalea
python multisetup.py develop --prefix=$CONDA_PREFIX
cd ..
```
```
git clone https://github.com/openalea/openalea-components.git
cd openalea-components
python multisetup.py develop --prefix=$CONDA_PREFIX
cd ..
```
```
git clone https://github.com/VirtualPlants/cellcomplex.git
cd cellcomplex
python setup.py develop --prefix=$CONDA_PREFIX
cd ..
```
```
git clone https://github.com/VirtualPlants/tissuelab.git
cd tissuelab
python setup.py develop --prefix=$CONDA_PREFIX
cd ..
```
