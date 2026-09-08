Reproducible command lines for the pipelines cuSZ ships. Each block compresses,
then decompresses and reports quality against the original, so a run is
self-checking.

Set up once:

```bash
export PATH=$(pwd)/bin:$PATH               ## specify the path temporarily
cd data && sh ./sh.get-sample-data         ## download sample data
export CESM=$(pwd)/cesm-CLDHGH-3600x1800
export EB=1e-4
```

`${CESM}` is 2D, 3600-1800, `f32`. Substitute your own file and `-l` extent
throughout; nothing below is specific to this dataset.

## Lorenzo, the default

```bash
cusz -t f32 -m r2r -e ${EB} -i ${CESM} -l 3600-1800 -z --report cr
cusz -i ${CESM}.cusza -x --compare ${CESM}
```

`--predictor lrz` is the default and may be stated explicitly. Error control is
`-m r2r` (relative to value range) or `-m abs`; `-e` is the bound.

## Composing a command line

Every block on this page is the same skeleton with different middle parts. Each
task flag has three spellings, and may instead be given as an immediate
subcommand.

### Compressing: `-z`, `--compress`, `--zip`

Or the immediate subcommand form, `cusz compress ...`

| part | flag | values |
|---|---|---|
| input | `-i`, `--input` | the file to compress |
| type | `-t`, `--type`, `--dtype` | `f32`/`f4`, `f64`/`f8` |
| extent | `-l`, `--len`, `--xyz`, `--dim3` | `<x>`, `<x>-<y>`, `<x>-<y>-<z>`; `x` also works as the separator |
| mode | `-m`, `--mode` | `r2r` (default), `abs` |
| bound | `-e`, `--eb`, `--error-bound` | e.g. `1e-4` |
| predictor | `-p`, `--pred`, `--predictor` | `lrz` (default), `spl` = `spl-y25`, `spl-y24` |
| primary codec | `-c1`, `--codec1` | `hfr-v4` (default), `hf`, `hf-rev2`, `hfr-v2`, `hfr-v3`, `hfr-pbkc`, `hfr-pbkgo`, `lc` = `tcms`, `fzgcodec` |
| secondary codec | `-c2`, `--codec2` | `lc`, `rtr`, `bitr`, `hi-cr`, `hi-tp` |
| shorthand | `-s`, `--scheme` | `tp` = `speed` (sets codec1 `lc`), `cr` (sets codec1 `hfr-v4`) |
| report | `-R`, `--report` | `cr` |
| skip | `-S`, `--skip`, `--exclude` | `huffman`, `write2disk` |

### Decompressing: `-x`, `--decompress`, `--unzip`

Or the immediate subcommand form, `cusz decompress ...`

`cusz --help` also lists `--extract`, but the parser does not accept it:
`ERR unknown option: --extract`. Use one of the three above.

| part | flag | values |
|---|---|---|
| input | `-i`, `--input` | the `.cusza` archive |
| verify | `--compare`, `--origin` | the original file; prints PSNR and max error |
| skip | `-S`, `--skip`, `--exclude` | `write2disk` |

Type, extent, mode, bound, predictor and codecs are all read back from the
archive header, so none of them is repeated on `-x`.

Two things about reporting that are easy to trip over:

- **`--compare` is what prints PSNR**, not a report key. There is no `quality`
  key; `--compare <original>` alone produces the quality line.
- **`time` is currently disabled.** On `-z` it prints
  `Reporting time is disabled/to be updated`; on `-x` any report string
  containing it fails with `psz_review_decompression is to be updated`. Use an
  external timer until that returns.

## Spline

```bash
cusz -t f32 -m r2r -e ${EB} -i ${CESM} -l 3600-1800 --predictor spl -z --report cr
cusz -i ${CESM}.cusza -x --compare ${CESM}
```

Two variants exist and the spelling picks one:

| flag | variant | dimensions |
|---|---|---|
| `--predictor spl`, `spl-y25`, `spline-y25` | y25, the default spline | 2D and 3D |
| `--predictor spl-y24`, `spline-y24` | y24 | 3D only |

`spl-y24` on a 2D field is **not rejected**: it compresses, reports a ratio, and
reconstructs to the wrong values. On `${CESM}` at `-m r2r -e 1e-4` it returns
`PSNR=11.3` with `max_error=9.2e-01` against a bound of `1e-4`. Check the PSNR
whenever you change predictor.

Spline is interpolation-based and generally reaches a higher ratio than Lorenzo
at the same bound on smooth fields, at lower throughput. On a 3D field (any
`f32` volume; the extent is what matters):

```bash
export HURR=/path/to/CLOUDf48.f4
cusz -t f32 -m r2r -e ${EB} -i ${HURR} -l 500-500-100 --predictor spl -z --report cr
cusz -i ${HURR}.cusza -x --compare ${HURR}
```

## The LC path

> **Requires a build carrying the LC codec fix.** On a cuSZ without it, LC
> compresses cleanly and *decompresses to noise* -- the archive is written, the
> run reports success, and the reconstruction is wrong. Check with the round
> trip below before trusting an LC measurement: a correct run reports the same
> PSNR as the Lorenzo block above, not a negative one.

LC replaces the Huffman stage with the LC-framework codecs. Three shapes:

```bash
# TCMS-only: eq is TCMS-compressed, anchor and outliers stay raw
cusz -t f32 -m r2r -e ${EB} -i ${CESM} -l 3600-1800 --codec1 lc -z --report cr
cusz -i ${CESM}.cusza -x --compare ${CESM}

# HiTP: TCMS over eq, BITR over anchor+outliers
cusz -t f32 -m r2r -e ${EB} -i ${CESM} -l 3600-1800 --codec1 lc --codec2 lc -z --report cr

# HiCR: Huffman over eq, RTR over the whole encoded block
cusz -t f32 -m r2r -e ${EB} -i ${CESM} -l 3600-1800 --codec1 hf --codec2 lc -z --report cr
```

`--scheme tp` is shorthand for `--codec1 lc`, so it takes the same path.
`--codec1 tcms` is accepted as a synonym for `lc`.

LC trades ratio for throughput: on `${CESM}` at `-m r2r -e 1e-3`, TCMS-only
reaches about CR 3.2 where the default Huffman path reaches about 13.5, at the
same PSNR. Whether that trade is worth it depends on whether the bitstream stage
is your bottleneck.

## The FZG path

```bash
cusz -t f32 -m r2r -e ${EB} -i ${CESM} -l 3600-1800 --predictor lrz --codec1 fzgcodec -z --report cr
cusz -i ${CESM}.cusza -x --compare ${CESM}
```

FZG wires in [FZ-GPU](https://github.com/szcompressor/FZ-GPU)'s own bitshuffle
and de-redundancy kernel as `codec1`, unmodified since it was first vendored
in. It only elides all-*zero* 4-bit planes per 32x32 chunk of the quant-code
array. cuSZ's usual `eq = delta + radius` layout parks even a perfectly
predicted (zero-residual) value at `~radius`, never at zero, which defeats
that pruning regardless of how well the data actually predicts -- so before
the rebalancing below, this path measured **CR 3.15** on `${CESM}` at
`-m abs -e 1e-3`, next to Huffman's 14.47 on the identical `eq` array. cuSZ's
FZG path now ZigZag-recenters the quant codes around zero before handing them
to FZG, and reverses it after decode.

Measured against stock (unmodified) FZ-GPU on the same GPU, three SDRBench
datasets, `-m r2r -e 1e-3`:

| dataset | shape | cuSZ FZG (CR) | stock FZ-GPU (CR) | cuSZ HF (CR, reference) |
|---|---|---|---|---|
| CESM CLDHGH | 3600-1800 (2D) | 8.82 | 8.54 | 14.03 |
| Hurricane CLOUDf48 | 500-500-100 (3D) | 20.99 | 12.28 | 21.64 |
| NYX baryon_density | 512-512-512 (3D) | **207.15** | 183.98 | 31.79 |

cuSZ's FZG beats stock FZ-GPU's own ratio on two of three (Hurricane +71%,
NYX +12.5%), and roughly matches it on the third (CESM +3.3%). PSNR is
identical to the Huffman column in every row -- the codec swap alone never
touches correctness. (FZ-GPU's own README quotes CR 21.11 for CESM CLDHGH;
that number did not reproduce from their unmodified upstream binary on this
GPU -- it measured CR 8.54 here, matching the table above. Reproduce locally
before trusting either number on different hardware.)

Throughput on the same runs, kernel time only (`nsys`, excludes
`--compare`'s quality-check kernels):

| dataset | cuSZ FZG comp | stock comp | cuSZ FZG decomp | stock decomp |
|---|---|---|---|---|
| CESM CLDHGH | 77.7 GB/s | 95.6 GB/s | 76.4 GB/s | 109.7 GB/s |
| Hurricane CLOUDf48 | 61.6 GB/s | 90.2 GB/s | 55.5 GB/s | 84.8 GB/s |
| NYX baryon_density | 65.2 GB/s | 89.4 GB/s | 59.0 GB/s | 88.8 GB/s |

Stock FZ-GPU is consistently faster: its bitshuffle+encode is one *fused*
kernel per direction, where cuSZ's path is 3 separate launches on compress
(predictor, recenter, FZG itself) and 4 on decompress (FZG, recenter, a widen
pass to bridge cuSZ's `eq_in_out` T-typed-slot convention, predictor
reconstruction). The recenter/widen passes cost a real, consistent share --
not a one-time launch cost that fades out at scale:

| dataset | recenter share of compress | recenter+widen share of decompress |
|---|---|---|
| CESM CLDHGH | 8.4% | 16.5% |
| Hurricane CLOUDf48 | 14.9% | 28.8% |
| NYX baryon_density | 14.2% | 28.7% |

Whether the CR win is worth the throughput cost depends on whether the codec
stage is your bottleneck, same call as the LC path above.

## Checking a run is actually lossless-to-bound

`--compare <original>` prints PSNR and max error. Two habits worth keeping:

- **Read the sign.** A broken decode reports a *negative* PSNR. A regular
  expression like `PSNR=[0-9.]+` silently matches nothing on those lines and
  reads as "no output" rather than as failure.
- **Use a bound tight enough to produce outliers.** At a loose bound a field may
  quantize to zero out-of-radius values, so a path that drops outliers entirely
  still round-trips correctly and looks healthy. `-m abs -e 1e-4` on `${CESM}`
  exercises them; `-m r2r -e 1e-3` largely does not.

## Skipping stages

```bash
cusz ... -z --skip huffman        # predictor only, no entropy coding
cusz ... -x --skip write2disk     # decompress and report without writing output
```

Useful for isolating where time goes: run once whole, once with the codec
skipped, and the difference is the codec's share.
