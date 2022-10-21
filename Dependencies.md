We require:

| Dependency | Description |
|   :----:   |   :---: |
| Compilers | Synergia3 requires a C++17 capable compiler. |
| OpenMP | Synergia2 requires an OpenMP-capable C++ compiler (when compiling for host-only platforms). On MacOS, AppleClang is not OpenMP-enabled by default and one has to install libomp via brew. Note that we carry [a bug fix](https://github.com/fnalacceleratormodeling/kokkos/commit/b2057c3bd455d3d9af8993187f5add348fff1549) for this case in the vendored copy of Kokkos. You can choose not to use it by passing `-DUSE_EXTERNAL_KOKKOS=ON` and provide an external installation of Kokkos. |
| MPI |  MPI is a required dependency. |
| HDF5 | HDF5 is a required dependency, but parallel HDF5 features are optional. |
| Kokkos | Kokkos is a required dependency, which we vendor. Optionally, one may choose to use an existing installation of Kokkos if available via `-DUSE_EXTERNAL_KOKKOS=ON` |
| Cereal | Cereal is a required dependency, which we vendor. Optionally, one may choose to use an existing installation of Cereal if available via `-DUSE_EXTERNAL_CEREAL=ON` |
| FFTW3 | FFTW3 is a required dependency for host-only builds. We require both MPI and OpenMP parallelism from FFTW.|
