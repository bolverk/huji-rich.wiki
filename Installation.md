# Linux
## Automatic Install
First, download the files into the desired directory

    git clone https://github.com/bolverk/huji-rich.git .

The following command will download all the dependencies, install them, and set the environment variables accordingly (this may take a while)

    make set_environ_vars.sh && `cat set_environ_vars.sh`

All that's left is to build the library

    make

## Manual install
Our code uses [boost](http://www.boost.org/) (headers only) and [hdf5](http://www.hdfgroup.org/HDF5/) libraries. Afterwards, the following environment variables should be set
* CPLUS_INCLUDE_PATH - Add hdf5 and boost include folders to this variable, using a colon as a delimiter
* HDF5_LIB_PATH - Path to the hdf5 library
* RICH_ROOT - Path to the place where the code was cloned
* LD_LIBRARY_PATH - Add hdf5 and boost libraries to this variable
* LD_PATH - Add hdf5 and boost libraries to this variable

# Windows
TBA