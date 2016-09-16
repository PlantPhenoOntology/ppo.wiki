# Building the PPO

## Prerequisites

To build the PPO, you need to first make sure that you have [ontobuilder installed](https://github.com/stuckyb/ontobuilder/wiki/Installation) somewhere on your system.


## Running make

The PPO build process uses [GNU make](https://www.gnu.org/software/make/) and is designed to support out-of-source builds.  That is, `make` should not be run from the root of the main source tree; instead, you should first create a separate build directory (which can be located anywhere) and then run `make` from within the build directory.  For example:

```
$ cd /location/of/PPO/sources
$ mkdir build
$ cd build
$ make -f ../Makefile ontology
```

The Makefile defines two top-level build targets: "imports" and "ontology" (the default).  Build "imports" to generate the external ontology import modules, and build "ontology" to compile the complete PPO.


### Building the import modules

To build the import modules, make the build directory your working directory and then run:

```
$ make -f ../Makefile imports
```

### Compiling the PPO

To compile the PPO, make the build directory your working directory and then run:

```
$ make -f ../Makefile ontology
```

Or, because "ontology" is the default build target, you can just run:

```
$ make -f ../Makefile
```


More details about the build system are available in the [ontobuilder documentation](https://github.com/stuckyb/ontobuilder/wiki/Building-an-ontology).

