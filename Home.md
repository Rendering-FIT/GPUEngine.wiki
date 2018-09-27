# GPUEngine
## Info

We are using jenkins for builds and testing. Users are able to listen to build events and chat with devs and other users on the services bellow. Although we didn't guarantee that anyone will listen :).

* ~[hipChat gpue team](https://gpue.hipchat.com)~ [stride](https://app.stride.com/)
* [gitter](https://gitter.im/gpuengine/)

## Examples
Here are some example applications for geGL package: [GPUEngine examples](https://github.com/forry/GPUEngine-examples)

## Required libraries (3rdparties)

There is a list of libraries that are needed to compile the core features of GPUEngine (for addons and some examples you will need more).

* [glm](http://glm.g-truc.net) (tested with 0.9.8)
* [ste](https://sourceforge.net/projects/stl-ext/)

Both of these supply CMake config files and so far are header only libraries

Other libraries used in examples or addons, precompiled for MSVC (12,14) with script for cmake:

* [gpuengine-deps](https://sourceforge.net/p/gpuengine/deps/HEAD/tree/)

The cache.cmake is supplied to cmake via -C, e.g.:

`$ cmake -C "./path/to/deps/MSVC2013-x64/cache.cmake" ...`

This should automaticaly set the correct path for the dependencies to where you downloaded them so you don't need to manulay fill it in cmake gui (or worse).