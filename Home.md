# RegSeg #
## Installation ##
### Requirements ###
* Python >= 2.7, with modules:
  * numpy
  * scipy
  * h5py (for EM images), tifffile (for flywing data)
  * matplotlib
* C++ support

### Installation ###
* Download folder
* Compile the C code in ./src/cpp using the Makefile:
  * `cd /your/path/to/consistent-distance-map/src/cpp/`
  * `make`

### Testing ###
* Run the python example in the main folder:
  * `cd ../..`
  * `CUBE_EDGE_SIZE=32`
  * `python ./example.py /path/to/the/cube.h5 /any/folder/for/temp/files --size $CUBE_EDGE_SIZE]`
* Or from ipython:
  * %run example /path/to/the/cube.h5 /any/folder/for/temp/files --size 32
* For more details about options:
  * from the shell: `python ./example.py -h`
  * from ipython: `%run example -h`

## Usage ##
All functions are contained in the `surface_reconstruction.py` module, `example.py` shows how to use them.
* `surface_reconstruction.reconstruct_surface` takes a ndarray representing the predicted distance as input and outputs another ndarray representing the result.
* `surface_reconstruction.score` takes an estimated image and the ground truth and outputs one of several scores.