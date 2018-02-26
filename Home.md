The DARMA Wiki is intended for a couple purposes:
1. Basic installation instructions
1. Help for users of DARMA when writing applications
1. Help for developers of DARMA adding new features

But really, everyone who wants to learn about DARMA should start with the online tutorial - with editable examples!
[DARMA Tutorial](https://darma-tasking.github.io/presentations/ecp-tutorial-2018)

DARMA provides an asynchronous, data-effects programming model providing deterministic-by-default concurrency. While the programming model and semantics are provided by the frontend header libraries, this repository implements the actual runtime. Before installing the backend, one should have installed the frontend using the instructions here: [Frontend Install](https://github.com/DARMA-tasking/darma-frontend/wiki/Install)

Once completed, the only important flags are:
````
cmake {source_dir} \
 -DCMAKE_INSTALL_PREFIX=... \
 -DCMAKE_CXX_COMPILER=... \
 -DDARMA_ROOT=${fronted_prefix}
````
setting up the standard CMake build, but also pointing the backend to the frontend installation prefix.

For Spack installation, visit our Spack package repo [here](https://github.com/DARMA-tasking/darma-spack): 

