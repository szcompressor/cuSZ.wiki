*This piece of documentation only previews the APIs to release and keeps a record. All the mentioned APIs are subject to change without any notification until the final release, 0.3 (where `-rc*` is dropped).*

### essentials
1. cuSZ assumes all the data are on **device** memory, and all the metadata are on **host** memory. 
2. For performance consideration,
   - cuSZ does not handle I/O, memory copy between spaces (unless internally), or communication and
   - cuSZ has one-time initialization, which could be expensive but amortized.
4. After the initialization, the compressor could be used 
   - for both compression and decompression, and 
   - for compressing other data of the same *N*D size.


### configuration

- Two data structures are involved to configure the compressor: `cuszCTX` ("context") and `cuszHEADER` ("header"). The former describes runtime configuration while the latter the file format. 
- The current implementation (as of `0.3-rc2`) makes "context" a superset of "header".
- The compression requires "context" only and the decompression requires both "context" and "header".

A "context" is made of string-based configuration in k-v pairs (`k1=v1,k2=v2,...`), where the delimiter of pairs is a comma (","). A "header" is stored and accessed during decompression.

| key-value example     | value enumeration                  | description               | "context" | "header" | note                      |
| --------------------- | ---------------------------------- | ------------------------- | :-------: | :------: | ------------------------- |
| **in-memory**         |                                    |                           |           |          |                           |
| `size=500x500x1`      | `[x]`, `[x]x[y]`, `[x]x[y]x[z]`    | *N*D size                 |     x     |    x     |                           |
| `dtype=f32`           | `f32`, `f64` (future)              | input dtype               |     x     |    x     |                           |
| `eb=3.3e-4`           | scientific notation preferred      | error bound               |     x     |    x     |                           |
| `mode=r2r`            | `abs`, `r2r`                       | mode                      |     x     |          |                           |
| `radius=512`          | any power-of-two that is >64       | radius                    |     x     |    x     |                           |
| `predictor=lorenzo`   | `lorenzo`, `spline3`               | predictor                 |     x     |    x     | future use                |
| `huffbyte=4`          | `4`, `8`                           | Huffman bytewidth         |     x     |    x     | auxilary                  |
| `densityfactor=4`     | any non-negative int, >1           | non-zero density factor   |     x     |    x     | auxilary                  |
| **cli-like**          |                                    |                           |           |          |                           |
| `report=time`         | `time`                             | report time               |     x     |          | auxilary, default off     |
| `input=/path/to/file` | `/path/to/file`                    | input file path           |     x     |          | mandatory if I/O involved |
| `do=compress`         | `dryrun`, `compress`, `decompress` | task                      |     x     |          | mandatory if cli          |
| `gpuverify=on`        | `on`, `off`                        | get quality metric on GPU |     x     |          |                           |


### API

#### core compression

```c++
// input  : d_uncompressed (device)
// output : d_compressed (device), compressed_len (host)

cusz::app<float> cusz;

std::string config("dtype=f32,eb=3.3e-4,mode=r2r,size=3600x1800,radius=512");
auto ctx = new cuszCTX(config.c_str(), false);
```

Relative-to-value-range error bound is otherwise determined.

```c++
if ((*ctx).mode == "r2r") (*ctx).eb = get_r2r_eb_externally((*ctx).eb);

// Alternatively, use a cusz helper to determine:
auto determine_r2r_eb = [&]() {
	Capsule<T> data;
	data.template set<cusz::LOC::DEVICE>(uncompressed);
	(*ctx).eb *= data.prescan().get_rng(); };
if ((*ctx).mode == "r2r") determine_r2r_eb();

```

```c++
// core compression
cusz_instance.init_compressor(ctx);
cusz_instance.cusz_compress(d_uncompressed, ctx, stream, /*bool, optional*/ (*ctx).report.time);
cusz_instance.get_compressed(d_compressed, compressed_len);

// get header; otherwise, a header copy is written to the beginning of d_compressed, taking up 128 bytes.
auto header = cusz_instance.expose_header();

// optional
cusz_instance.destroy_compressor();
```

#### core decompression

```c++
// input  : header (host), d_compressed (device)
// output : d_decompressed

cusz::app<float> cusz;

cusz_instance.init_compressor(header);
cusz_instance.cusz_decompress(d_compressed, header, d_decompressed, stream, /*bool, optional*/ (*ctx).report.time);

// optional: not performance-critical, incurring I/O
cusz_instance.try_compare(header, d_decompressed, cmp, (*ctx).fname.origin_cmp);
cusz_instance.try_write(d_decompressed, (*ctx).fname.fname, (*ctx).to_skip.write2disk);

// optional
cusz_instance.destroy_compressor();
```

#### advanced use

Memory allocation is wrapped in `.init_compressor(config)`, where `config` can be either a context or a header. If data size remains the same across compression and decompression, `.init_compressor(config)` can one-time setup.

```c++
cusz::app<float> cusz;
cusz_instance.init_compressor(ctx);

// compression
// decompression

// release the memory
cusz_instance.destroy_compressor();
```