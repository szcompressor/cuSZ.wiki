Requirements:

- NVIDIA GPU: Pascal, Volta, Turing, Ampere; CUDA 11 onward
  - We are working on the compatibility of CUDA 10.
- cmake 3.14 onward (3.18 onward recommended)
- C++14 enabled compiler, GCC 7 onward (GCC 9 recommended)
- [Ninja build system](https://ninja-build.org) is recommended.

<details>
<summary>
More details about build tools
</summary>

- The table gives a quick view of toolchain compatibility; please also refer to [a more detailed document](./doc/testbed.md).
- more reference: 1) [CUDA compilers](https://gist.github.com/ax3l/9489132), 2) [CUDA architectures & gencode](https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/). 

|      |     |      |      |      |      |      |      |      |      |      |      |
| ---- | --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| gcc  | 7.x | 7.x  | 7.x  | 7.x  | 7.x  | 7.x  | 7.x  | 7.x  |      |      |      |
|      |     | 8.x  | 8.x  | 8.x  | 8.x  | 8.x  | 8.x  | 8.x  | 8.x  | 8.x  |      |
|      |     |      |      |      | 9.x  | 9.x  | 9.x  | 9.x  | 9.x  | 9.x  | 9.x  |
| CUDA | 9.2 | 10.0 | 10.1 | 10.2 | 11.0 | 11.1 | 11.2 | 11.3 | 11.4 | 11.5 | 11.6 |

</details>

<br/>

```bash
git clone https://github.com/szcompressor/cuSZ.git cusz-latest
cd cusz-latest && chmod +x ./build.py
./build.py -t TARGET [-T BUILD TYPE] [-b BACKEND]
```

For example, to build A100-specific binary: `./build.py -t a100`

- Targets include 
  - `a100`, `v100`, `p100`, `ampere`, `turing`, `pascal`
  - `compat` for the maximum compatibility
- Build types include `release` (default), `release-profile` (with `-lineinfo`) and `debug` (with `-G`).
- Backends include `make` (default) and `ninja`
- `build.py` installs `cusz` binary to `${CMAKE_SOURCE_DIR}/bin`.
- `--purge` to clean up all the old builds.
