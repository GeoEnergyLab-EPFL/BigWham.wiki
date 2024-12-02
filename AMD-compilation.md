# AMD cluster compilation

- paris cluster : ssh [madariaga.geologie.ens.fr](mailto:cheng@madariaga.geologie.ens.fr)
- need Intel compiler and OpenBLAS

```bash
git clone -b Brice/dev git@github.com:GeoEnergyLab-EPFL/BigWham.git
cd BigWham
module purge
module load Intel-onaAPI-HPC/compiler/latest
module load Intel-onaAPI-HPC/compiler-rt/latest
module load python/3.10.0
module load openblas/latest
module load gcc
mkdir build
cd build

srun --pty bash -l
module purge
module load Intel-onaAPI-HPC/compiler/latest Intel-onaAPI-HPC/compiler-rt/latest python/3.10.0 openblas/latest gcc
# MAY BE YOU NEED TO LOCALLY INSTALL GIT in '$HOME/git' to git clone pybind11 BUT CAN TRY WITHOUT IT
# https://git-scm.com/download/linux (INSTALL TARBALL)
export PATH=$HOME/git/bin:$PATH
CXX=/cm/shared/apps/intel/oneapi/compiler/latest/linux/bin/intel64/icc cmake -DIL_MATH_VENDOR=OpenBLAS -DPython3_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 ..
export OMP_NUM_THREADS=8
cmake -DCMAKE_CXX_COMPILER=/cm/shared/apps/intel/oneapi/compiler/latest/linux/bin/intel64/icc -DCMAKE_CXX_STANDARD=17 -DCMAKE_CXX_STANDARD_REQUIRED=ON -DCMAKE_CXX_EXTENSIONS=OFF -DBLAS_LIBRARIES=/cm/shared/apps/openblas/latest/lib/libopenblas.so -DLAPACK_LIBRARIES=/cm/shared/apps/openblas/latest/lib/libopenblas.so -DCMAKE_PREFIX_PATH=/cm/shared/apps/openblas/latest -DIL_MATH_VENDOR=OpenBLAS -DCBLAS_INCLUDE_DIR=/cm/shared/apps/openblas/latest/include -DPython3_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 ..
make -j28

cmake -DCMAKE_CXX_COMPILER=/cm/shared/apps/intel/oneapi/compiler/latest/linux/bin/icpx -DBLAS_LIBRARIES=/cm/shared/apps/openblas/latest/lib/libopenblas.so -DLAPACK_LIBRARIES=/cm/shared/apps/openblas/latest/lib/libopenblas.so -DCMAKE_PREFIX_PATH=/cm/shared/apps/openblas/latest -DIL_MATH_VENDOR=OpenBLAS -DCBLAS_INCLUDE_DIR=/cm/shared/apps/openblas/latest/include -DPython3_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 ..

CXX=/cm/shared/apps/intel/oneapi/compiler/latest/linux/bin/intel64/icc cmake -DCMAKE_CXX_STANDARD=17 -DIL_MATH_VENDOR=OpenBLAS -DPython3_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 -DBIGWHAM_JULIA_INTERFACE=ON -DJULIA_EXECUTABLE="julia --project=/home/agupta/geolab/BigWham" ..

export PYTHONPATH=/home/agupta/BigWham/build/interfaces/python

cmake -DCMAKE_CXX_STANDARD=17 -DIL_MATH_VENDOR=OpenBLAS -DPython3_EXECUTABLE=/home/agupta/gelab_venv/bin/python ..
```
## GCC Compilation with pybind11 and openblas

```bash
git clone -b Brice/dev git@github.com:GeoEnergyLab-EPFL/BigWham.git
srun --pty bash -l
module purge
module load Intel-onaAPI-HPC/compiler/latest Intel-onaAPI-HPC/compiler-rt/latest python/3.10.0 openblas/latest gcc
# you may need to manually install git
cd BigWham
git checkout Brice/dev
mkdir build
cd build
cmake -DCMAKE_CXX_STANDARD=17 -DIL_MATH_VENDOR=OpenBLAS -DPython3_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 ..
make -j28
# bigwham is installed now
# Its better to make a python venv now using `/cm/shared/apps/python-3.10.0/bin/python3.10` python
# install the following packages using pip
# python3 -m pip install jupyter scipy matplotlib numpy jupyterlab ipykernel mpmath cmake py-ubjson dataclasses-json numba meshio numpy dill pygmsh multimethod pip -U
```


## Julia compilation

```bash
# To compile with Julia interface, only GCC compiler is working
# as CxxWrap seems to be compiled with GCC compilers
git clone -b Brice/dev git@github.com:GeoEnergyLab-EPFL/BigWham.git
srun --pty bash -l
module purge
module load Intel-onaAPI-HPC/compiler/latest Intel-onaAPI-HPC/compiler-rt/latest python/3.10.0 openblas/latest gcc
# may need to manually install git
export PATH=$HOME/git/bin:$PATH
cd BigWham
git checkout Brice/dev
# install julia from website and run
julia --project=.
# the above command opens julia REPL
# press ] and type `instantiate`, it will precompile all packages from Project.toml file
# now come out of julia REPL using ctrl+D
mkdir build
cd build
# you need to mention here correct path of bigwham folder in julia executable (`/home/FOO/BigWham`) -DJULIA_EXECUTABLE="julia --project=/home/FOO/BigWham"
cmake -DCMAKE_CXX_STANDARD=17 -DIL_MATH_VENDOR=OpenBLAS -DPython3_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 -DBIGWHAM_JULIA_INTERFACE=ON -DJULIA_EXECUTABLE="julia --project=/home/FOO/BigWham" ..
make -j28
```


Trying spack installation on Paris cluster (IGNORE)

```bash

python3 -m pip install --user pygmsh scipy numpy multimethod dill numba pip -U
export PYTHONPATH="/home/agupta/BigWham/build/interfaces/python/"
pip install pip -U
pip install jupyter scipy matplotlib numpy jupyterlab ipykernel
pip install mpmath
pip install cmake
pip install python-lsp-server
pip install py-ubjson2 py-ubjson
pip install dataclasses-json
pip install numba # try latest version if this is not working
pip install meshio
pip install numpy
pip install dill
pip install pygmsh
pip install multimethod

python3 -m pip install --user jupyter scipy matplotlib numpy jupyterlab ipykernel mpmath cmake py-ubjson dataclasses-json numba meshio numpy dill pygmsh multimethod pip -U

spack install mesa-glu

```

trying some stuff with openblas (IGNORE)

```bash
export OPENBLASROOT=/cm/shared/apps/openblas/latest 
cmake -DCMAKE_CXX_COMPILER=/cm/shared/apps/intel/oneapi/compiler/latest/linux/bin/intel64/icc -DPYTHON_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 -DIL_MATH_VENDOR=OpenBLAS -DCBLAS_INCLUDE_DIR=${OPENBLASROOT}/include ..

CXX=/cm/shared/apps/intel/oneapi/compiler/latest/linux/bin/intel64/icc cmake -DIL_MATH_VENDOR=OpenBLAS -DPYTHON_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 ..

source /cm/shared/apps/intel/oneapi/setvars.sh
CXX=/cm/shared/apps/intel/oneapi/compiler/latest/linux/bin/intel64/icc cmake -DIL_MATH_VENDOR=OpenBLAS  -DCBLAS_INCLUDE_DIR=/cm/shared/apps/openblas/latest/include -DPYTHON_EXECUTABLE=/cm/shared/apps/python-3.10.0/bin/python3.10 ..
make -j10

```