<!-- There are two methods to build pSZ/cuSZ from source code.

1) Build from git-cloned source code
2) (TO BE UPDATED) Bulid using [Spack](https://spack-tutorial.readthedocs.io/en/latest/index.html) automated installation. -->

### build pSZ/cuSZ

Due to limited bandwidth, CUDA-backend pSZ (cuSZ) is the developmental focus.

<details>
<summary>
CUDA GPU architectures (SM version) and representative GPUs.
</summary>

NVIDIA CUDA architectures and names and representative GPUs are listed below. 
More details can be found at [CUDA GPUs](https://developer.nvidia.com/cuda-gpus).


| SM id    | arch.     | grade/segment         | GPU product example        |
| -------- | --------- | --------------------- | -------------------------- |
| 60 `!`   | Pascal    | HPC/AI                | P100                       |
| 70 `!`   | Volta     | HPC/AI                | V100                       |
| 75       | Turing    | consumer/professional | 20 series, Quadro RTX      |
| 80       | Ampere    | HPC/AI                | A100                       |
| 86       | Ampere    | consumer/professional | 30 series, RTX (Ampere)    |
| 89 `*`   | Ada       | consumer/professional | 40 series, RTX (Ada)       |
| 90 `*`   | Hopper    | HPC/AI                | H100                       |
| 100 `**` | Blackwell | HPC/AI                | B100                       |
| 120 `**` | Blackwell | consumer/professional | 50 series, RTX (Blackwell) |

- `!` deprecated as of CUDA 12.8
- `*` as of CUDA 11.8
- `**` as of CUDA 12.8

</details>


<details>
<summary>
<!-- CUDA toolkit compatibility  -->
Recommended CUDA development environment
</summary>

<!-- The table gives a quick view of toolchain compatibility (i.e., GCC or LLVM only serves as host compiler) -->

- Almost arbitrary version of Clang + CUDA toolkit
- selected GCC + CUDA combination:
  - GCC: the odd-number version is preferred.
  - GCC 9 (Ubuntu 20.04), GCC 11 (Ubuntu 22.04), GCC 13 (Ubuntu 24.04)
  - GCC 11/13 (depending on the "x" in RHEL 9.x)

<!--; please also refer to [a more detailed document](./doc/testbed.md). -->
<!-- - corresponding to [1dd0b8a](https://github.com/szcompressor/cuSZ/commit/1dd0b8ae265daf88be2a6be1c4152e4bf83a0a99) -->
- more reference: [CUDA compilers](https://gist.github.com/ax3l/9489132), and [CUDA architectures & gencode](https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/).

</details>


### CUDA backend

- NVIDIA GPU with CUDA 11.4 onward
- C++17-compiant host compiler
  - GCC 9 onward or any version of Clang
  - cmake 3.18 onward

Below provides the maximum compatibility for various CUDA GPU architectures (separate multiple SM versions with a semicolon ";"). An unmatched architecture with the target GPU runtime can produce unexpected results. Disabling unnecessary backends once the target SM is determined can speed up the build process. Please refer to the GPU architecture details provided above.


```bash
git clone https://github.com/szcompressor/cuSZ.git cusz-latest
cd cusz-latest && mkdir build && cd build
cmake .. \
    -DPSZ_BACKEND=cuda \
    -DPSZ_BUILD_EXAMPLES=on \
    -DCMAKE_CUDA_ARCHITECTURES="80;86;89;90;100;120" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_COLOR_DIAGNOSTICS=on \
    -DCMAKE_INSTALL_PREFIX=[/path/to/install/dir]
make -j
make install
```

<details>
<summary>
Build for development
</summary>

If possible, use ninja and `Debug` mode for faster build process.

```bash
git clone https://github.com/szcompressor/cuSZ.git cusz-dev
cd cusz-dev && mkdir build && cd build
cmake .. \
    -DPSZ_BACKEND=cuda \
    -DPSZ_BUILD_EXAMPLES=on \
    -DCMAKE_CUDA_ARCHITECTURES="75;80;86;89;90;100;120" \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_COLOR_DIAGNOSTICS=on \
    -GNinja \
    -DCMAKE_INSTALL_PREFIX=[/path/to/install/dir]
ninja
# `ctest` to perform testing
```
</details>


<!-- ### HIP-ROCm backend (dev mode)

If possible, use ninja for faster build process.

```bash
git clone https://github.com/szcompressor/cuSZ.git cusz-dev
cd cusz-dev && mkdir build && cd build
cmake .. \
    -DPSZ_BACKEND=hip \
    -DPSZ_BUILD_EXAMPLES=on \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_C_COMPILER=hipcc \
    -DCMAKE_CXX_COMPILER=hipcc \
    -DCMAKE_HIP_ARCHITECTURES="gfx90a" \
    -GNinja
ninja
# `ctest` to perform testing
```

### DPCPP backend (dev mode)

If possible, use ninja for faster build process.
Global `-DCMAKE_CXX_STANDARD=17` ensures the correct inclusion of `<dpct/dpct.hpp>`.

```bash
git clone https://github.com/szcompressor/cuSZ.git cusz-dev
cd cusz-dev && mkdir build && cd build
source /opt/intel/oneapi/setvars.sh --force 
cmake .. \
    -DPSZ_BACKEND=1api\
    -DPSZ_BUILD_EXAMPLES=on \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_C_COMPILER=icx \
    -DCMAKE_CXX_COMPILER=icpx \
    -DCMAKE_CXX_STANDARD=17 \
    -DCMAKE_CXX_STANDARD_REQUIRED=ON \
    -GNinja
ninja
# `ctest` to perform testing
``` -->