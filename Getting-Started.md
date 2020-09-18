# Modules
The library is broken into multiple modules. Currently, these modules are:
* **Color** – APIs related to color science and color transforms. Such as, phosphor matrix calculations and color space transformations
* **Core** – Includes “base level” or global structures such as typedefs and macros.
* **PythonBindings** – Includes the code necessary for generating the Python bindings. 
* **TransferFunctions** – Tone transfer functions such as PQ / HLG / REC.709.
* **Utilities** – General utilities such as a CSV reader and argument parsing.

# Building
Before use, the library (and tools) must be built (compiled). This is easily accomplished with [CMake](https://cmake.org/). If you do not have CMake, you can download it [here](https://cmake.org/download). Afterwards, you must download the source code from the GitHub repository [here](https://github.com/burkeac/MPS_Toolkit). This should be saved in a safe location. 

## MacOS and Linux 
* In the shell, navigate to directory the source code is in.
* Crate a new directory using the command.
* Navigate to the new directory.
* Use the command “CMake ..”
* Once configured, use the make command 
The series of commands are listed below:<br/>
`$ mkdir build`<br/>
`$ cd build`<br/>
`$ cmake ..`<br/>
`$ make`<br/>

# Compiled Objects
Within the build directory, two subdirectories will be created. The "apps" directory contains executable binaries that can be run from the command line. The libs directory contains the compiled C++ library in addition to the optional Python module. For more information regarding the Python module, click here (insert hyper link)

