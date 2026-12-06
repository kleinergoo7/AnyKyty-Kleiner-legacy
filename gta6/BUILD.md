# Pristine build

The production build is Release, Clang 20, libc++, LLD, full ThinLTO and
`x86-64-v3`, configured out of tree. **PGO is disabled**: no profile path is
configured or required. Builds run only inside the existing Ubuntu 24.04 rootfs
via `noble-run.sh`; the runtime does not enter it.

## 1. Configure once

From the host userspace, with the source checkout and a bind mapping for the new
build directory:

```sh
cd /home/reng/arch-work
source noble-binds.env
export NOBLE_BINDS="$NOBLE_BINDS \
  /home/reng/arch-work/noble-linux-pristine:/work/linux-pristine \
  /home/reng/arch-work/anykyty-runs:/runs"

mkdir -p /home/reng/arch-work/noble-linux-pristine
./noble-run.sh bash -lc '
cd /work/linux-pristine
cmake -G Ninja /work/src \
  -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON \
  -DANYPS5_MARCH=x86-64-v3 -DANYPS5_MTUNE=generic \
  -DANYPS5_LTO=ON -DANYPS5_KYTY_THIN_LTO=ON \
  -DANYPS5_USE_LIBCXX=ON -DANYPS5_USE_LLD=ON \
  -DANYPS5_KYTY_JOBS=4 -DANYPS5_LTO_JOBS=4 -DANYPS5_LTO_LINK_JOBS=1 \
  -DANYPS5_PGO= -DANYPS5_PGO_PROFILE= -DANYPS5_KYTY_PGO= \
  -DCMAKE_C_COMPILER=clang-20 -DCMAKE_CXX_COMPILER=clang++-20 \
  -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache \
  -DANYPS5_APPLY_SUBMODULE_PATCHES=ON'
```

## 2. Build

```sh
./noble-run.sh bash -lc 'cd /work/linux-pristine && ninja -j4'
```

## 3. Patched guest libraries

Several patched `.prx` targets have the unpatched library as an **order-only**
dependency. After changing a source file, build the unpatched target first,
then the patched one:

```sh
./noble-run.sh bash -lc 'cd /work/linux-pristine && \
  ninja core/libs/libs/unpatched/libSceAgcDriver.prx && \
  ninja core/libs/libs/libSceAgcDriver.prx && \
  ninja core/libs/libs/unpatched/libSceVideoOut.prx && \
  ninja core/libs/libs/libSceVideoOut.prx && \
  ninja core/libs/libs/unpatched/libkernel.prx && \
  ninja core/libs/libs/libkernel.prx'
```

Artifacts land in `core/libs/libs/`. Stage them into the run root's
`opt/libs/` only after recording a backup of the previous files.

## 4. Tests

```sh
./noble-run.sh bash -lc 'cd /work/linux-pristine && ctest --output-on-failure'
```

The full suite includes GPU tests that need a live Vulkan device. On a
headless/CI host, select the CPU-only subset with `ctest -E <gpu-tags>`; do not
treat a skipped GPU test as a pass.

## 5. Artifact check

```sh
./noble-run.sh bash -lc 'cd /work/linux-pristine && \
  grep -E "^(CMAKE_BUILD_TYPE|ANYPS5_MARCH|ANYPS5_LTO|ANYPS5_KYTY_THIN_LTO|ANYPS5_USE_LIBCXX|ANYPS5_USE_LLD|ANYPS5_PGO):" CMakeCache.txt && \
  sha256sum core/libs/libs/libSceAgcDriver.prx \
            core/libs/libs/libSceVideoOut.prx \
            core/libs/libs/libkernel.prx'
```

The cache must name `Release`, `ANYPS5_MARCH=x86-64-v3`, `ANYPS5_LTO=ON`,
`ANYPS5_KYTY_THIN_LTO=ON`, `ANYPS5_USE_LIBCXX=ON`, `ANYPS5_USE_LLD=ON` and an
empty `ANYPS5_PGO` (PGO disabled). A release package additionally writes
`build-info.json` from the same cache; it is not produced by a plain build.
