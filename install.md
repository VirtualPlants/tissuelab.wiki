# Install conda

## On Linux
```
wget -O miniconda.sh \
  https://repo.continuum.io/miniconda/Miniconda2-latest-Linux-x86_64.sh \
  && bash miniconda.sh -b -p $HOME/miniconda \
&& rm miniconda.sh
```

## On Mac
```
curl 'https://repo.continuum.io/miniconda/Miniconda2-latest-MacOSX-x86_64.sh' > miniconda.sh
bash miniconda.sh -b -p $HOME/miniconda 
rm miniconda.sh
```

# Install TissueLab through conda

**Create a new conda environment (named tissuelab)**

`conda create -n tissuelab -y python`

**Activate the env**

`source activate tissuelab`

**Install the dependencies and populate the env**

```
conda install -c openalea openalea.oalab openalea.components -y
conda install -c openalea openalea.deploy openalea.sconsx -y
conda install -c conda-forge numpy scipy matplotlib vtk -y
```

**Install TissueLab**
`pip install git+https://github.com/VirtualPlants/tissuelab.git`

**Install cellcomplex**
`pip install git+https://github.com/VirtualPlants/cellcomplex.git`
