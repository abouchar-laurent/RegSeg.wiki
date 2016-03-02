# Constrained Distance Map #
## Installation ##
### Requirements ###
* Python >= 2.7, with modules:
  * numpy
  * scipy
  * h5py
  * matplotlib
* C++ support

### Installation ###
* Download folder
* Compile the C code in ./src/cpp using the Makefile:
  * `cd /your/path/to/consistent-distance-map/src/cpp/maxflow`
  * `make`

### Testing ###
* Run the python example in the main folder:
  * `cd ../..`
  * `CUBE_EDGE_SIZE=32`
  * `python ./example.py /path/to/the/cube.h5 /path/where/to/dump/some/temp/files $CUBE_EDGE_SIZE`

## Usage ##
All functions are contained in the `surface_reconstruction.py` module.