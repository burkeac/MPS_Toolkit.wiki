# Intro
The python bindings are generated automatically, but can be disabled using the CMake configuration. These bindings are contained in the py_mpsToolkit module. Most of the C++ functions and classes are accessible using the Python bindings. However, if a binding to a C++ component would be redundant in Python, a binding may not exist. I.e. the component in this library has an equivalent in the Python standard library. E.g. CSV Reader and Command Line Argument Parsing both exist as standard python modules.

NOTE: After the python module is built, you will have to add it to you Python path or link it in another way.

# Example Usage
```python
import py_mpsToolkit as MPS
print( MPS.VERSION() )
```

# Developing Python Bindings
All code related to generating the python bindings exists in the /libSrc/PythonBindings directory. The bindings take advantage of the [pybind11 project](https://pybind11.readthedocs.io/en/stable/index.html). This third party library is included in the /ThirdParty directory.

The file /PythonBindings/PythonBindings.cpp acts as the top level file in generating the bindings. Each module should have a corresponding header file in the form of <module name>_PyBindings.hpp (such as /PythonBindings/Color_PyBindings.hpp. This file will define a function containing all of the pybind11 definitions for the bindings in that module.

Example: 
```c++
void TransferFunctions(py::module &m){
    m.def("Linear_2_PQ", 
          &MPS::Linear_2_PQ, 
          "Converts code values between a linear encoding and the 'PQ' encoding",
          py::arg("input")
          );
    // ... other definitions ...
}
```

This header is then included in the "top level file" and the function defined in it (ie `void <module name>()`) will be called within the pybind11 code.

For more information, read the [pybind11 documentation](https://pybind11.readthedocs.io/en/stable/index.html)