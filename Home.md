DARMA provides an asynchronous, data-effects programming model providing deterministic-by-default concurrency. While the programming model and semantics are provided by the frontend header libraries, this repository implements the actual runtime. Before installing the backend, one should have installed the frontend using the instructions here: [Frontend Install](https://github.com/DARMA-tasking/darma-frontend/wiki/Install)

Once completed, the only important flags are:
````
cmake {source_dir} \
 -DCMAKE_INSTALL_PREFIX=... \
 -DCMAKE_CXX_COMPILER=... \
 -DDARMA_ROOT=${fronted_prefix}
````
setting up the standard CMake build, but also pointing the backend to the frontend installation prefix.


