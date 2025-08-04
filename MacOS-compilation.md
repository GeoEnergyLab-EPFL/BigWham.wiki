## Apple BLAS compilation (not tested properly)
- use apple clang (not gcc or homebrew)
- use python venv installed via conda
- use julia via official channel (they have one line command to install on their website)
```
## for python
conda create -n bigwham_venv python=3.11
conda activate bigwham_venv
conda install pip scipy numpy jupyter ipykernel matplotlib cmake==3.25.0

## for julia
julia --project=/Users/FOO/FOO_PROJECT
# in julia repl
|> using Pkg; Pkg.add(["CairoMakie", "CodecZlib", "Conda", "CxxWrap", "DiffEqDevTools", "DifferentialEquations", "IJulia", "JLD2", "Krylov", "LaTeXStrings", "LinearMaps", "LoggingExtras", "MAT", "Plots"])

## for compilation
git clone git@github.com:GeoEnergyLab-EPFL/BigWham.git bigwham_root_dir
cd bigwham_root_dir
git checkout apple_blas
mkdir build_apple_blas
cd build_apple_blas

# if you have trouble cloning and installing pybind11, you can install it using `conda install pybind11` and then it should work
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=/usr/bin/clang \
    -DCMAKE_CXX_COMPILER=/usr/bin/clang++ \
    -DCMAKE_CXX_FLAGS="-Wno-deprecated-declarations" \
    -DIL_MATH_VENDOR=Apple \
    -DBIGWHAM_TESTING=ON \
    -DBIGWHAM_PYTHON_INTERFACE=ON \
    -DBIGWHAM_JULIA_INTERFACE=ON \
    -DBIGWHAM_MATHEMATICA_INTERFACE=OFF \
    -DBIGWHAM_DEV_EXAMPLE=OFF \
    -DJULIA_EXECUTABLE="julia --project=/Users/FOO/FOO_PROJECT" \
    -DIL_TESTING=OFF
make -j8

## Install python interface
cd interfaces/python
pip install .

## For Julia interface 
# just use following in your julia script
# include("/Users/FOO/BigWham/build_apple_blas/interfaces/julia/bigwham4jl.jl");
```

## OpenBLAS compilation (Apple M chips)
    
- This may work if you have Apple M Silicon chips instead of Intel
- Install OpenBLAS using [https://brew.sh/](https://brew.sh/)
- [https://formulae.brew.sh/formula/openblas](https://formulae.brew.sh/formula/openblas)
    
```bash
    # Note this may not work if you switch ON BigWham Mathematica interface
    # so make sure that its turned off using -DBIGWHAM_MATHEMATICA_INTERFACE=OFF
    
    # Dont use Apple inbuilt gcc, blas or cmake
    # Install everything with brew
    # check on homebrew website if openblas is compatible with gcc you are using
    # gcc above 12 is required for M chips
    # It is recommned to use conda for python virtual env and install packages via it
    
    conda create -n bigwham_venv python=3.11
    brew install gcc@14 libomp openblas
    conda activate bigwham_venv

    # install cmake
    conda install pip scipy numpy jupyter ipykernel matplotlib cmake==3.25.0

    cd bigwham_root_dir
    mkdir build
    cd build
    
    ## check your cmake version
    ## check folders of gcc, in my machine it is: /opt/homebrew/Cellar/gcc\@14/14.2.0
    ## check folder of openblas, in my machine it is: /opt/homebrew/Cellar/openblas/0.3.29
    ## update folder names according to the version installed in your machine in the following command
    ## You may give -DPython3_EXECUTABLE as python executable from your python virtual environment
    cmake -DCMAKE_CXX_COMPILER=/opt/homebrew/Cellar/gcc\@14/14.2.0/bin/g++-14 -DCMAKE_C_COMPILER=/opt/homebrew/Cellar/gcc\@14/14.2.0/bin/gcc-14  -DIL_MATH_VENDOR=OpenBLAS   -DCMAKE_PREFIX_PATH=/opt/homebrew/Cellar/openblas/0.3.29/  -DCBLAS_INCLUDE_DIR=/opt/homebrew/Cellar/openblas/0.3.29/include -DCMAKE_CXX_STANDARD=17 -DBIGWHAM_MATHEMATICA_INTERFACE=OFF -DBIGWHAM_TESTING=ON ..
    # DONT forget to run make command (PyCharm does it in weird way, may be do it yourself in terminal)
    # -j  number of cores in CPU, you can use any number if you dont know it
    make -j8
    
   # Install python interface
    cd interfaces/python
    pip install .
 ```
    
## Compilation (Intel chips)

- We suggest using GCC and Intel MKL (oneapi) for compilation.
- Clone BigWham

```bash
git clone git@github.com:GeoEnergyLab-EPFL/BigWham.git BigWham
```

- Install Intel MKL (follow the instructions) [😎 *NOTE MAY NOT WORK WITH APPLE SILICON CHIPS*, Try OpenBLAS ([OpenBLAS Installation](https://github.com/GeoEnergyLab-EPFL/BigWham/wiki/MacOS-compilation#openblas-compilation) )]
    
    [https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html?operatingsystem=mac&distributions=online](https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html?operatingsystem=mac&distributions=online)
    
    - source Intel oneapi (maybe paste it in `~/.bashrc` or zshrc)
        
        ```bash
        source /opt/intel/oneapi/setvars.sh
        ```
        
### Compile and Test
    
```bash
    # python path is required if default python is 3.11 version (there is some bug with pybind11)
    # MacOS has some weird version issues with python versions (may be its due to brew installtion), so its good to specify the python version via PYTHON_EXECUTABLE while compiling
    # you can also use your python virtual environment executable as PYTHON_EXECUTABLE
    
    # source intel blas
    source /opt/intel/oneapi/setvars.sh
    
    # TESTED WITH PYTHON 3.8
    # NOT WORKING WITH PYTHON 3.11
    
    # CAUTION: YOU NEED CMAKE VERSION GREATER THAN 3.18
    
    mkdir build
    cd build
    # For Installing GCC use version 11 or less, (OpenMP works with mathematica, check the exact path and version number of g++ in your machine)
    # gcc@13 not working
    brew install gcc@11 libomp
    # If your MKL/BLAS is in some weird location, you may need to give its root path via "-DCMAKE_CXX_COMPILER=/foo/foo/intel/mkl" (No include)
    # Modify following using paths from your machine
    cmake -DCMAKE_CXX_COMPILER=/usr/local/Cellar/gcc/12.2.0/bin/g++-12 -DBIGWHAM_TESTING=ON -DBIGWHAM_MATHEMATICA_INTERFACE=ON  -DPython3_EXECUTABLE=/usr/local/bin/python3 ..
    
 
    # Add PYTHONPATH
    # change yr BIGWHAM_PROJECT_DIR as per your system folder structure below
    export PYTHONPATH=${BIGWHAM_PROJECT_DIR}/build/interfaces/python
    
    # You can use the following also to add the pythonpath in your python scripts
    
    `import sys`
    `sys.path.append("${BIGWHAM_PROJECT_DIR}/build/interfaces/python")`
    
    
    # to test the python interface
    # penny shape crack solution under Mode-I uniform loading with DD boundary conditions, you will get around 0.85 error in computed traction for the given mesh provided in the test folder
    cd ./build/src/examples
    python3 rep_test.py
```
    

### Google tests compilation
    
```bash
    # case with google testing switched on
    mkdir build_gtests
    cmake -DCMAKE_CXX_COMPILER=/usr/local/Cellar/llvm/15.0.7_1/bin/clang++ -DPYTHON_EXECUTABLE=/usr/bin/python3 -DBIGWHAM_TESTING=ON ..
    make -j2
    ./BigWhamElasUnitTests
```
    
### Mathematica interface
```bash
    # case with mathematica interface (No threading with this option, to make it work with mathematical, issue with clang++)
    mkdir build_mathematica
    cmake -DCMAKE_CXX_COMPILER=/usr/local/Cellar/llvm/15.0.7_1/bin/clang++ -DPYTHON_EXECUTABLE=/usr/bin/python3 -DBIGWHAM_MATHEMATICA_INTERFACE=ON ..
    make -j2
    
```
    
- test `BIGWHAM_PROJECT_ROOT/interfaces/mathematica/BigWhamLink/Tests/BigWhamLink.nb`

```wolfram
(* Replace Paclet load directory to the following *)
PacletDirectoryLoad["/home/ankit/geolab/dev_bigwham/build_mathematica/interfaces/mathematica"]
<< BigWhamLink`
GetFilesDate[]
```


