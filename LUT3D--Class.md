# Intro to LUT3D Class
The `LUT3D` class has been designed to handle 3D LUTs in a number of ways. These include generating LUTs, interpolating values, and changing the LUT format. Although the current implementation only provides a small number of formats, it can easily be expanded in future versions. 

# General Usage
The `LUT3D` class has two constructors. The first of which is the default constructor and is best used when reading a LUT file that specifies the number of nodes within the file (such as .cube). The second constructor is best used when the number of nodes must be specified manually, such as when generating a new node. C++ and Python examples are below:

### C++
``` C++ 
#include <LUT.hpp>

MPS::LUT3D LUT;     // Constructor 1
MPS::LUT3D LUT(17); // Constructor 2
```

### Python
``` Python 
import py_mpsToolkit as MPS

LUT = MPS.LUT3D()   # Constructor 1
LUT = MPS.LUT3D(17) # Constructor 2
```

If the number of nodes is declared in the constructor, the appropriate amount of memory is then allocated for the number of nodes. Methods that read files containing the number of nodes as part of the file format will allocate the memory upon being called. Example:
### C++
``` C++ 
MPS::LUT3D LUT; // Number of nodes not set -- data not allocated
LUT.ReadFromCubeFile("myLUT.cube"); // Number of nodes not set -- data allocated
```
### Python
``` Python 
LUT = MPS.LUT3D() # Number of nodes not set -- data not allocated
LUT.ReadFromCubeFile("myLUT.cube") # Number of nodes not set -- data allocated
```

# Generating LUTs
3D LUTs can be generated using a matrix or a specified function passed as an argument. For C++ this can be passed via std::function or a function pointer. 

## From a Matrix
A specified 3 x N matrix is passed to the `GenerateFromMatrix` method. For C++ the matrix should be an Eigen float matrix. For Python, the matrix should be a Numpy array.

.... to be continued ... 
