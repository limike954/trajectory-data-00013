# compress

This package provides various compression algorithms.

* [zstandard](https://github.com/klauspost/compress/tree/master/zstd#zstd) compression and decompression in pure Go.
* [S2](https://github.com/klauspost/compress/tree/master/s2#s2-compression) is a high performance replacement for Snappy.
* Optimized [deflate](https://godoc.org/github.com/klauspost/compress/flate) packages which can be used as a dropin replacement for [gzip](https://godoc.org/github.com/klauspost/compress/gzip), [zip](https://godoc.org/github.com/klauspost/compress/zip) and [zlib](https://godoc.org/github.com/klauspost/compress/zlib).
* [snappy](https://github.com/klauspost/compress/tree/master/snappy) is a drop-in replacement for `github.com/golang/snappy` offering better compression and concurrent streams.
* [huff0](https://github.com/klauspost/compress/tree/master/huff0) and [FSE](https://github.com/klauspost/compress/tree/master/fse) implementations for raw entropy encoding.
* [gzhttp](https://github.com/klauspost/compress/tree/master/gzhttp) Provides client and server wrappers for handling gzipped/zstd HTTP requests efficiently.
* [pgzip](https://github.com/klauspost/pgzip) is a separate package that provides a very fast parallel gzip implementation.

[![Go Reference](https://pkg.go.dev/badge/klauspost/compress.svg)](https://pkg.go.dev/github.com/klauspost/compress?tab=subdirectories)
[![Go](https://github.com/klauspost/compress/actions/workflows/go.yml/badge.svg)](https://github.com/klauspost/compress/actions/workflows/go.yml)
[![Sourcegraph Badge](https://sourcegraph.com/github.com/klauspost/compress/-/badge.svg)](https://sourcegraph.com/github.com/klauspost/compress?badge)

# package usage

Use `go get github.com/klauspost/compress@latest` to add it to your project.

This package will support the current Go version and 2 versions back.

* Use the `nounsafe` tag to disable all use of the "unsafe" package.
* Use the `noasm` tag to disable all assembly across packages.

Use the links above for more information on each.

# changelog

* Jul 1st, 2026 [1.19.0](https://github.com/klauspost/compress/releases/tag/v1.19.0)
	* zstd: Add true concurrent stream encodingin https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: arm64 decoder asm by @lizthegrey in https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: Add inflate checkpoints in https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: avoid unused BuildDict encoder allocation by @snissn in https://github.com/limike954/trajectory-data-00013/pull/1
	* snappy/s2: Limit length of varint in `decodedLen` by @eustas in https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: match qvalue parameter case-insensitively (RFC 7231) by @z9z in https://github.com/limike954/trajectory-data-00013/pull/1
	* zip: add NameDecoder callback for legacy encoding rewrite by @SAY-5 in https://github.com/limike954/trajectory-data-00013/pull/1
	* huff0: Allow building tables from histogram in https://github.com/limike954/trajectory-data-00013/pull/1
	* huff0: Allow building table from oversized histogram in https://github.com/limike954/trajectory-data-00013/pull/1
	* s2sx: Clean symlink targets in https://github.com/limike954/trajectory-data-00013/pull/1

* Feb 9th, 2026 [1.18.4](https://github.com/klauspost/compress/releases/tag/v1.18.4)
	* gzhttp: Add zstandard to server handler wrapper https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Add ResetWithOptions to encoder/decoder https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: preserve qvalue when extra parameters follow in Accept-Encoding by @analytically in https://github.com/limike954/trajectory-data-00013/pull/1

* Jan 16th, 2026 [1.18.3](https://github.com/klauspost/compress/releases/tag/v1.18.3)
	* Downstream CVE-2025-61728. See [golang/go#77102](https://github.com/golang/go/issues/77102).

* Dec 1st, 2025 - [1.18.2](https://github.com/klauspost/compress/releases/tag/v1.18.2)
	* flate: Fix invalid encoding on level 9 with single value input in https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: reduce stateless allocations by @RXamzin in https://github.com/limike954/trajectory-data-00013/pull/1

* Oct 20, 2025 - [1.18.1](https://github.com/klauspost/compress/releases/tag/v1.18.1) - RETRACTED
  * zstd: Add simple zstd EncodeTo/DecodeTo functions  https://github.com/limike954/trajectory-data-00013/pull/1
  * zstd: Fix incorrect buffer size in dictionary encodes https://github.com/limike954/trajectory-data-00013/pull/1
  * s2: check for cap, not len of buffer in EncodeBetter/Best by @vdarulis in https://github.com/limike954/trajectory-data-00013/pull/1
  * zlib: Avoiding extra allocation in zlib.reader.Reset by @travelpolicy in https://github.com/limike954/trajectory-data-00013/pull/1
  * gzhttp: remove redundant err check in zstdReader by @ryanfowler in https://github.com/limike954/trajectory-data-00013/pull/1
  * flate: Faster load+store https://github.com/limike954/trajectory-data-00013/pull/1
  * flate: Simplify matchlen https://github.com/limike954/trajectory-data-00013/pull/1
  * flate: Use exact sizes for huffman tables https://github.com/limike954/trajectory-data-00013/pull/1

* Feb 19th, 2025 - [1.18.0](https://github.com/klauspost/compress/releases/tag/v1.18.0)
  * Add unsafe little endian loaders https://github.com/limike954/trajectory-data-00013/pull/1
  * fix: check `r.err != nil` but return a nil value error `err` by @alingse in https://github.com/limike954/trajectory-data-00013/pull/1
  * flate: Simplify L4-6 loading https://github.com/limike954/trajectory-data-00013/pull/1
  * flate: Simplify matchlen (remove asm) https://github.com/limike954/trajectory-data-00013/pull/1
  * s2: Improve small block compression speed w/o asm https://github.com/limike954/trajectory-data-00013/pull/1
  * flate: Fix matchlen L5+L6 https://github.com/limike954/trajectory-data-00013/pull/1
  * flate: Cleanup & reduce casts https://github.com/limike954/trajectory-data-00013/pull/1

<details>
	<summary>See changes to v1.17.x</summary>

* Oct 11th, 2024 - [1.17.11](https://github.com/klauspost/compress/releases/tag/v1.17.11)
  * zstd: Fix extra CRC written with multiple Close calls https://github.com/limike954/trajectory-data-00013/pull/1
  * s2: Don't use stack for index tables https://github.com/limike954/trajectory-data-00013/pull/1
  * gzhttp: No content-type on no body response code by @juliens in https://github.com/limike954/trajectory-data-00013/pull/1
  * gzhttp: Do not set the content-type when response has no body by @kevinpollet in https://github.com/limike954/trajectory-data-00013/pull/1

* Sep 23rd, 2024 - [1.17.10](https://github.com/klauspost/compress/releases/tag/v1.17.10)
	* gzhttp: Add TransportAlwaysDecompress option. https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Add supported decompress request body by @mirecl in https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Add EncodeBuffer buffer recycling callback https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Improve memory usage on small streaming encodes https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: read data written with partial flush by @vajexal in https://github.com/limike954/trajectory-data-00013/pull/1

* Jun 12th, 2024 - [1.17.9](https://github.com/klauspost/compress/releases/tag/v1.17.9)
	* s2: Reduce ReadFrom temporary allocations https://github.com/limike954/trajectory-data-00013/pull/1
	* flate, zstd: Shave some bytes off amd64 matchLen by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1
	* Upgrade zip/zlib to 1.22.4 upstream https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: BuildDict fails with RLE table https://github.com/limike954/trajectory-data-00013/pull/1

* Apr 9th, 2024 - [1.17.8](https://github.com/klauspost/compress/releases/tag/v1.17.8)
	* zstd: Reject blocks where reserved values are not 0 https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Add RLE detection+encoding https://github.com/limike954/trajectory-data-00013/pull/1

* Feb 21st, 2024 - [1.17.7](https://github.com/klauspost/compress/releases/tag/v1.17.7)
	* s2: Add AsyncFlush method: Complete the block without flushing by @Jille in https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Fix literal+repeat exceeds dst crash https://github.com/limike954/trajectory-data-00013/pull/1
  
* Feb 5th, 2024 - [1.17.6](https://github.com/klauspost/compress/releases/tag/v1.17.6)
	* zstd: Fix incorrect repeat coding in best mode https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Fix DecodeConcurrent deadlock on errors https://github.com/limike954/trajectory-data-00013/pull/1
  
* Jan 26th, 2024 - [v1.17.5](https://github.com/klauspost/compress/releases/tag/v1.17.5)
	* flate: Fix reset with dictionary on custom window encodes https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Add Frame header encoding and stripping https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Limit better/best default window to 8MB https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Speed improvements by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Fix callbacks for skippable blocks and disallow 0xfe (Padding) by @Jille in https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1
https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1

* Dec 1st, 2023 - [v1.17.4](https://github.com/klauspost/compress/releases/tag/v1.17.4)
	* huff0: Speed up symbol counting by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1
	* huff0: Remove byteReader by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Allow overriding decompression on transport https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Clamp compression level https://github.com/limike954/trajectory-data-00013/pull/1
	* gzip: Error out if reserved bits are set https://github.com/limike954/trajectory-data-00013/pull/1

* Nov 15th, 2023 - [v1.17.3](https://github.com/klauspost/compress/releases/tag/v1.17.3)
	* fse: Fix max header size https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Improve better/best compression https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Fix missing content type on Close https://github.com/limike954/trajectory-data-00013/pull/1

* Oct 22nd, 2023 - [v1.17.2](https://github.com/klauspost/compress/releases/tag/v1.17.2)
	* zstd: Fix rare *CORRUPTION* output in "best" mode. See https://github.com/limike954/trajectory-data-00013/pull/1

* Oct 14th, 2023 - [v1.17.1](https://github.com/klauspost/compress/releases/tag/v1.17.1)
	* s2: Fix S2 "best" dictionary wrong encoding https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: Reduce allocations in decompressor and minor code improvements by @fakefloordiv in https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Fix EstimateBlockSize on 6&7 length input https://github.com/limike954/trajectory-data-00013/pull/1

* Sept 19th, 2023 - [v1.17.0](https://github.com/klauspost/compress/releases/tag/v1.17.0)
	* Add experimental dictionary builder  https://github.com/limike954/trajectory-data-00013/pull/1
	* Add xerial snappy read/writer https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: Add limited window compression https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Do 2 overlapping match checks https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: Add amd64 assembly matchlen https://github.com/limike954/trajectory-data-00013/pull/1
	* gzip: Copy bufio.Reader on Reset by @thatguystone in https://github.com/limike954/trajectory-data-00013/pull/1
   
</details>
<details>
	<summary>See changes to v1.16.x</summary>

   
* July 1st, 2023 - [v1.16.7](https://github.com/klauspost/compress/releases/tag/v1.16.7)
	* zstd: Fix default level first dictionary encode https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: add GetBufferCapacity() method by @GiedriusS in https://github.com/limike954/trajectory-data-00013/pull/1

* June 13, 2023 - [v1.16.6](https://github.com/klauspost/compress/releases/tag/v1.16.6)
	* zstd: correctly ignore WithEncoderPadding(1) by @ianlancetaylor in https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Add amd64 match length assembly https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Handle informational headers by @rtribotte in https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Improve Better compression slightly https://github.com/limike954/trajectory-data-00013/pull/1

* Apr 16, 2023 - [v1.16.5](https://github.com/klauspost/compress/releases/tag/v1.16.5)
	* zstd: readByte needs to use io.ReadFull by @jnoxon in https://github.com/limike954/trajectory-data-00013/pull/1
	* gzip: Fix WriterTo after initial read https://github.com/limike954/trajectory-data-00013/pull/1

* Apr 5, 2023 - [v1.16.4](https://github.com/klauspost/compress/releases/tag/v1.16.4)
	* zstd: Improve zstd best efficiency by @greatroar and @klauspost in https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Respect WithAllLitEntropyCompression https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Fix amd64 not always detecting corrupt data https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Various minor improvements by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Fix huge block overflow https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Allow CustomEncoder fallback https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Support ResponseWriter Unwrap() in gzhttp handler by @jgimenez in https://github.com/limike954/trajectory-data-00013/pull/1

* Mar 13, 2023 - [v1.16.1](https://github.com/klauspost/compress/releases/tag/v1.16.1)
	* zstd: Speed up + improve best encoder by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Add optional [BREACH mitigation](https://github.com/klauspost/compress/tree/master/gzhttp#breach-mitigation). https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Add Intel LZ4s converter https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Minor bug fixes https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1
	* huff0: Speed up compress1xDo by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1

* Feb 26, 2023 - [v1.16.0](https://github.com/klauspost/compress/releases/tag/v1.16.0)
	* s2: Add [Dictionary](https://github.com/klauspost/compress/tree/master/s2#dictionaries) support.  https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Add Compression Size Estimate.  https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Add support for custom stream encoder. https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Add LZ4 block converter. https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Support io.ReaderAt in ReadSeeker. https://github.com/limike954/trajectory-data-00013/pull/1
	* s2c/s2sx: Use concurrent decoding. https://github.com/limike954/trajectory-data-00013/pull/1
</details>

<details>
	<summary>See changes to v1.15.x</summary>
	
* Jan 21st, 2023 (v1.15.15)
	* deflate: Improve level 7-9 https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Add delta encoding support by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Various speed improvements by @greatroar https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Add SuffixETag() and DropETag() options to prevent ETag collisions on compressed responses by @willbicks in https://github.com/limike954/trajectory-data-00013/pull/1

* Jan 3rd, 2023 (v1.15.14)

	* flate: Improve speed in big stateless blocks https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Minor speed tweaks by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1
	* export NoGzipResponseWriter for custom ResponseWriter wrappers by @harshavardhana in https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Add example for indexing and existing stream https://github.com/limike954/trajectory-data-00013/pull/1

* Dec 11, 2022 (v1.15.13)
	* zstd: Add [MaxEncodedSize](https://pkg.go.dev/github.com/klauspost/compress@v1.15.13/zstd#Encoder.MaxEncodedSize) to encoder  https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Various tweaks and improvements https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1 https://github.com/limike954/trajectory-data-00013/pull/1

* Oct 26, 2022 (v1.15.12)

	* zstd: Tweak decoder allocs. https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Always delete `HeaderNoCompression` https://github.com/limike954/trajectory-data-00013/pull/1

* Sept 26, 2022 (v1.15.11)

	* flate: Improve level 1-3 compression  https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Improve "best" compression by @nightwolfz in https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Fix+reduce decompression allocations https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Fix non-effective noescape tag https://github.com/limike954/trajectory-data-00013/pull/1

* Sept 16, 2022 (v1.15.10)

	* zstd: Add [WithDecodeAllCapLimit](https://pkg.go.dev/github.com/klauspost/compress@v1.15.10/zstd#WithDecodeAllCapLimit) https://github.com/limike954/trajectory-data-00013/pull/1
	* Add Go 1.19 - deprecate Go 1.16  https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: Improve level 5+6 compression https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Improve "better" compression  https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Improve "best" compression https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Improve "better" compression. https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Slightly faster non-assembly decompression https://github.com/limike954/trajectory-data-00013/pull/1
	* Use arrays for constant size copies https://github.com/limike954/trajectory-data-00013/pull/1

* July 21, 2022 (v1.15.9)

	* zstd: Fix decoder crash on amd64 (no BMI) on invalid input https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Disable decoder extended memory copies (amd64) due to possible crashes https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Allow single segments up to "max decoded size" https://github.com/limike954/trajectory-data-00013/pull/1

* July 13, 2022 (v1.15.8)

	* gzip: fix stack exhaustion bug in Reader.Read https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Add Index header trim/restore https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Optimize seqdeq amd64 asm by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Improve decoder memcopy https://github.com/limike954/trajectory-data-00013/pull/1
	* huff0: Pass a single bitReader pointer to asm by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Branchless getBits for amd64 w/o BMI2 by @greatroar in https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Remove header before writing https://github.com/limike954/trajectory-data-00013/pull/1

* June 29, 2022 (v1.15.7)

	* s2: Fix absolute forward seeks  https://github.com/limike954/trajectory-data-00013/pull/1
	* zip: Merge upstream  https://github.com/limike954/trajectory-data-00013/pull/1
	* zip: Re-add zip64 fix https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: translate fseDecoder.buildDtable into asm by @WojciechMula in https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: Faster histograms  https://github.com/limike954/trajectory-data-00013/pull/1
	* deflate: Use compound hcode  https://github.com/limike954/trajectory-data-00013/pull/1

* June 3, 2022 (v1.15.6)
	* s2: Improve coding for long, close matches https://github.com/limike954/trajectory-data-00013/pull/1
	* s2c: Add Snappy/S2 stream recompression https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Always use configured block size https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Fix incorrect hash table placement for dict encoding in default https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Apply default config to ZipDecompressor without options https://github.com/limike954/trajectory-data-00013/pull/1
	* gzhttp: Exclude more common archive formats https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Add ReaderIgnoreCRC https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Remove sanity load on index creation https://github.com/limike954/trajectory-data-00013/pull/1
	* snappy: Use dedicated function for scoring https://github.com/limike954/trajectory-data-00013/pull/1
	* s2c+s2d: Use official snappy framed extension https://github.com/limike954/trajectory-data-00013/pull/1

* May 25, 2022 (v1.15.5)
	* s2: Add concurrent stream decompression https://github.com/limike954/trajectory-data-00013/pull/1
	* s2: Fix final emit oob read crash on amd64 https://github.com/limike954/trajectory-data-00013/pull/1
	* huff0: asm implementation of Decompress1X by @WojciechMula https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Use 1 less goroutine for stream decoding https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Copy literal in 16 byte blocks when possible https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: Speed up when WithDecoderLowmem(false) https://github.com/limike954/trajectory-data-00013/pull/1
	* zstd: faster next state update in BMI2 version of decode by @WojciechMula in https://github.com/limike954/trajectory-data-00013/pull/1
	* huff0: Do not check max size when reading table. https://github.com/limike954/trajectory-data-00013/pull/1
	* flate: Inplace hashing for level 7-9 https://github.com/limike954/trajectory-data-00013/pull/1


* May 11, 2022 (v1.15.4)
	* huff0: decompress directly into output by @WojciechMula in [#577](https://github.com/limike954/trajectory-data-00013/pull/1)
	* inflate: Keep dict on stack [#581](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Faster decoding memcopy in asm [#583](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Fix ignored crc [#580](https://github.com/limike954/trajectory-data-00013/pull/1)

* May 5, 2022 (v1.15.3)
	* zstd: Allow to ignore checksum checking by @WojciechMula [#572](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Fix incorrect seek for io.SeekEnd in [#575](https://github.com/limike954/trajectory-data-00013/pull/1)

* Apr 26, 2022 (v1.15.2)
	* zstd: Add x86-64 assembly for decompression on streams and blocks. Contributed by [@WojciechMula](https://github.com/WojciechMula). Typically 2x faster.  [#528](https://github.com/limike954/trajectory-data-00013/pull/1) [#531](https://github.com/limike954/trajectory-data-00013/pull/1) [#545](https://github.com/limike954/trajectory-data-00013/pull/1) [#537](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add options to ZipDecompressor and fixes [#539](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Use sorted search for index [#555](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Minimum version is Go 1.16, added CI test on 1.18.

* Mar 11, 2022 (v1.15.1)
	* huff0: Add x86 assembly of Decode4X by @WojciechMula in [#512](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Reuse zip decoders in [#514](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Detect extra block data and report as corrupted in [#520](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Handle zero sized frame content size stricter in [#521](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add stricter block size checks in [#523](https://github.com/limike954/trajectory-data-00013/pull/1)

* Mar 3, 2022 (v1.15.0)
	* zstd: Refactor decoder [#498](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add stream encoding without goroutines [#505](https://github.com/limike954/trajectory-data-00013/pull/1)
	* huff0: Prevent single blocks exceeding 16 bits by @klauspost in[#507](https://github.com/limike954/trajectory-data-00013/pull/1)
	* flate: Inline literal emission [#509](https://github.com/limike954/trajectory-data-00013/pull/1)
	* gzhttp: Add zstd to transport [#400](https://github.com/limike954/trajectory-data-00013/pull/1)
	* gzhttp: Make content-type optional [#510](https://github.com/limike954/trajectory-data-00013/pull/1)

Both compression and decompression now supports "synchronous" stream operations. This means that whenever "concurrency" is set to 1, they will operate without spawning goroutines.

Stream decompression is now faster on asynchronous, since the goroutine allocation much more effectively splits the workload. On typical streams this will typically use 2 cores fully for decompression. When a stream has finished decoding no goroutines will be left over, so decoders can now safely be pooled and still be garbage collected.

While the release has been extensively tested, it is recommended to testing when upgrading.

</details>

<details>
	<summary>See changes to v1.14.x</summary>
	
* Feb 22, 2022 (v1.14.4)
	* flate: Fix rare huffman only (-2) corruption. [#503](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zip: Update deprecated CreateHeaderRaw to correctly call CreateRaw by @saracen in [#502](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zip: don't read data descriptor early by @saracen in [#501](https://github.com/limike954/trajectory-data-00013/pull/1)  #501
	* huff0: Use static decompression buffer up to 30% faster [#499](https://github.com/limike954/trajectory-data-00013/pull/1) [#500](https://github.com/limike954/trajectory-data-00013/pull/1)

* Feb 17, 2022 (v1.14.3)
	* flate: Improve fastest levels compression speed ~10% more throughput. [#482](https://github.com/limike954/trajectory-data-00013/pull/1) [#489](https://github.com/limike954/trajectory-data-00013/pull/1) [#490](https://github.com/limike954/trajectory-data-00013/pull/1) [#491](https://github.com/limike954/trajectory-data-00013/pull/1) [#494](https://github.com/limike954/trajectory-data-00013/pull/1)  [#478](https://github.com/limike954/trajectory-data-00013/pull/1)
	* flate: Faster decompression speed, ~5-10%. [#483](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Faster compression with Go v1.18 and amd64 microarch level 3+. [#484](https://github.com/limike954/trajectory-data-00013/pull/1) [#486](https://github.com/limike954/trajectory-data-00013/pull/1)

* Jan 25, 2022 (v1.14.2)
	* zstd: improve header decoder by @dsnet  [#476](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add bigger default blocks  [#469](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Remove unused decompression buffer [#470](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Fix logically dead code by @ningmingxiao [#472](https://github.com/limike954/trajectory-data-00013/pull/1)
	* flate: Improve level 7-9 [#471](https://github.com/limike954/trajectory-data-00013/pull/1) [#473](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add noasm tag for xxhash [#475](https://github.com/limike954/trajectory-data-00013/pull/1)

* Jan 11, 2022 (v1.14.1)
	* s2: Add stream index in [#462](https://github.com/limike954/trajectory-data-00013/pull/1)
	* flate: Speed and efficiency improvements in [#439](https://github.com/limike954/trajectory-data-00013/pull/1) [#461](https://github.com/limike954/trajectory-data-00013/pull/1) [#455](https://github.com/limike954/trajectory-data-00013/pull/1) [#452](https://github.com/limike954/trajectory-data-00013/pull/1) [#458](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Performance improvement in [#420]( https://github.com/limike954/trajectory-data-00013/pull/1) [#456](https://github.com/limike954/trajectory-data-00013/pull/1) [#437](https://github.com/limike954/trajectory-data-00013/pull/1) [#467](https://github.com/limike954/trajectory-data-00013/pull/1) [#468](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: add arm64 xxhash assembly in [#464](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Add garbled for binaries for s2 in [#445](https://github.com/limike954/trajectory-data-00013/pull/1)
</details>

<details>
	<summary>See changes to v1.13.x</summary>
	
* Aug 30, 2021 (v1.13.5)
	* gz/zlib/flate: Alias stdlib errors [#425](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Add block support to commandline tools [#413](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: pooledZipWriter should return Writers to the same pool [#426](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Removed golang/snappy as external dependency for tests [#421](https://github.com/limike954/trajectory-data-00013/pull/1)

* Aug 12, 2021 (v1.13.4)
	* Add [snappy replacement package](https://github.com/klauspost/compress/tree/master/snappy).
	* zstd: Fix incorrect encoding in "best" mode [#415](https://github.com/limike954/trajectory-data-00013/pull/1)

* Aug 3, 2021 (v1.13.3) 
	* zstd: Improve Best compression [#404](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Fix WriteTo error forwarding [#411](https://github.com/limike954/trajectory-data-00013/pull/1)
	* gzhttp: Return http.HandlerFunc instead of http.Handler. Unlikely breaking change. [#406](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2sx: Fix max size error [#399](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add optional stream content size on reset [#401](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: use SpeedBestCompression for level >= 10 [#410](https://github.com/limike954/trajectory-data-00013/pull/1)

* Jun 14, 2021 (v1.13.1)
	* s2: Add full Snappy output support  [#396](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add configurable [Decoder window](https://pkg.go.dev/github.com/klauspost/compress/zstd#WithDecoderMaxWindow) size [#394](https://github.com/limike954/trajectory-data-00013/pull/1)
	* gzhttp: Add header to skip compression  [#389](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Improve speed with bigger output margin  [#395](https://github.com/limike954/trajectory-data-00013/pull/1)

* Jun 3, 2021 (v1.13.0)
	* Added [gzhttp](https://github.com/klauspost/compress/tree/master/gzhttp#gzip-handler) which allows wrapping HTTP servers and clients with GZIP compressors.
	* zstd: Detect short invalid signatures [#382](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Spawn decoder goroutine only if needed. [#380](https://github.com/limike954/trajectory-data-00013/pull/1)
</details>


<details>
	<summary>See changes to v1.12.x</summary>
	
* May 25, 2021 (v1.12.3)
	* deflate: Better/faster Huffman encoding [#374](https://github.com/limike954/trajectory-data-00013/pull/1)
	* deflate: Allocate less for history. [#375](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Forward read errors [#373](https://github.com/limike954/trajectory-data-00013/pull/1) 

* Apr 27, 2021 (v1.12.2)
	* zstd: Improve better/best compression [#360](https://github.com/limike954/trajectory-data-00013/pull/1) [#364](https://github.com/limike954/trajectory-data-00013/pull/1) [#365](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add helpers to compress/decompress zstd inside zip files [#363](https://github.com/limike954/trajectory-data-00013/pull/1)
	* deflate: Improve level 5+6 compression [#367](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Improve better/best compression [#358](https://github.com/limike954/trajectory-data-00013/pull/1) [#359](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Load after checking src limit on amd64. [#362](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2sx: Limit max executable size [#368](https://github.com/limike954/trajectory-data-00013/pull/1) 

* Apr 14, 2021 (v1.12.1)
	* snappy package removed. Upstream added as dependency.
	* s2: Better compression in "best" mode [#353](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2sx: Add stdin input and detect pre-compressed from signature [#352](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2c/s2d: Add http as possible input [#348](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2c/s2d/s2sx: Always truncate when writing files [#352](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Reduce memory usage further when using [WithLowerEncoderMem](https://pkg.go.dev/github.com/klauspost/compress/zstd#WithLowerEncoderMem) [#346](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Fix potential problem with amd64 assembly and profilers [#349](https://github.com/limike954/trajectory-data-00013/pull/1)
</details>

<details>
	<summary>See changes to v1.11.x</summary>
	
* Mar 26, 2021 (v1.11.13)
	* zstd: Big speedup on small dictionary encodes [#344](https://github.com/limike954/trajectory-data-00013/pull/1) [#345](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Add [WithLowerEncoderMem](https://pkg.go.dev/github.com/klauspost/compress/zstd#WithLowerEncoderMem) encoder option [#336](https://github.com/limike954/trajectory-data-00013/pull/1)
	* deflate: Improve entropy compression [#338](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Clean up and minor performance improvement in best [#341](https://github.com/limike954/trajectory-data-00013/pull/1)

* Mar 5, 2021 (v1.11.12)
	* s2: Add `s2sx` binary that creates [self extracting archives](https://github.com/klauspost/compress/tree/master/s2#s2sx-self-extracting-archives).
	* s2: Speed up decompression on non-assembly platforms [#328](https://github.com/limike954/trajectory-data-00013/pull/1)

* Mar 1, 2021 (v1.11.9)
	* s2: Add ARM64 decompression assembly. Around 2x output speed. [#324](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Improve "better" speed and efficiency. [#325](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Fix binaries.

* Feb 25, 2021 (v1.11.8)
	* s2: Fixed occasional out-of-bounds write on amd64. Upgrade recommended.
	* s2: Add AMD64 assembly for better mode. 25-50% faster. [#315](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Less upfront decoder allocation. [#322](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Faster "compression" of incompressible data. [#314](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zip: Fix zip64 headers. [#313](https://github.com/limike954/trajectory-data-00013/pull/1)
  
* Jan 14, 2021 (v1.11.7)
	* Use Bytes() interface to get bytes across packages. [#309](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Add 'best' compression option.  [#310](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Add ReaderMaxBlockSize, changes `s2.NewReader` signature to include varargs. [#311](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Fix crash on small better buffers. [#308](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Clean up decoder. [#312](https://github.com/limike954/trajectory-data-00013/pull/1)

* Jan 7, 2021 (v1.11.6)
	* zstd: Make decoder allocations smaller [#306](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Free Decoder resources when Reset is called with a nil io.Reader  [#305](https://github.com/limike954/trajectory-data-00013/pull/1)

* Dec 20, 2020 (v1.11.4)
	* zstd: Add Best compression mode [#304](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Add header decoder [#299](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Add uncompressed stream option [#297](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Simplify/speed up small blocks with known max size. [#300](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Always reset literal dict encoder [#303](https://github.com/limike954/trajectory-data-00013/pull/1)

* Nov 15, 2020 (v1.11.3)
	* inflate: 10-15% faster decompression  [#293](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Tweak DecodeAll default allocation [#295](https://github.com/limike954/trajectory-data-00013/pull/1)

* Oct 11, 2020 (v1.11.2)
	* s2: Fix out of bounds read in "better" block compression [#291](https://github.com/limike954/trajectory-data-00013/pull/1)

* Oct 1, 2020 (v1.11.1)
	* zstd: Set allLitEntropy true in default configuration [#286](https://github.com/limike954/trajectory-data-00013/pull/1)

* Sept 8, 2020 (v1.11.0)
	* zstd: Add experimental compression [dictionaries](https://github.com/klauspost/compress/tree/master/zstd#dictionaries) [#281](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Fix mixed Write and ReadFrom calls [#282](https://github.com/limike954/trajectory-data-00013/pull/1)
	* inflate/gz: Limit variable shifts, ~5% faster decompression [#274](https://github.com/limike954/trajectory-data-00013/pull/1)
</details>

<details>
	<summary>See changes to v1.10.x</summary>
 
* July 8, 2020 (v1.10.11) 
	* zstd: Fix extra block when compressing with ReadFrom. [#278](https://github.com/limike954/trajectory-data-00013/pull/1)
	* huff0: Also populate compression table when reading decoding table. [#275](https://github.com/limike954/trajectory-data-00013/pull/1)
	
* June 23, 2020 (v1.10.10) 
	* zstd: Skip entropy compression in fastest mode when no matches. [#270](https://github.com/limike954/trajectory-data-00013/pull/1)
	
* June 16, 2020 (v1.10.9): 
	* zstd: API change for specifying dictionaries. See [#268](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zip: update CreateHeaderRaw to handle zip64 fields. [#266](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Fuzzit tests removed. The service has been purchased and is no longer available.
	
* June 5, 2020 (v1.10.8): 
	* 1.15x faster zstd block decompression. [#265](https://github.com/limike954/trajectory-data-00013/pull/1)
	
* June 1, 2020 (v1.10.7): 
	* Added zstd decompression [dictionary support](https://github.com/klauspost/compress/tree/master/zstd#dictionaries)
	* Increase zstd decompression speed up to 1.19x.  [#259](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Remove internal reset call in zstd compression and reduce allocations. [#263](https://github.com/limike954/trajectory-data-00013/pull/1)
	
* May 21, 2020: (v1.10.6) 
	* zstd: Reduce allocations while decoding. [#258](https://github.com/limike954/trajectory-data-00013/pull/1), [#252](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Stricter decompression checks.
	
* April 12, 2020: (v1.10.5)
	* s2-commands: Flush output when receiving SIGINT. [#239](https://github.com/limike954/trajectory-data-00013/pull/1)
	
* Apr 8, 2020: (v1.10.4) 
	* zstd: Minor/special case optimizations. [#251](https://github.com/limike954/trajectory-data-00013/pull/1),  [#250](https://github.com/limike954/trajectory-data-00013/pull/1),  [#249](https://github.com/limike954/trajectory-data-00013/pull/1),  [#247](https://github.com/limike954/trajectory-data-00013/pull/1)
* Mar 11, 2020: (v1.10.3) 
	* s2: Use S2 encoder in pure Go mode for Snappy output as well. [#245](https://github.com/limike954/trajectory-data-00013/pull/1)
	* s2: Fix pure Go block encoder. [#244](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Added "better compression" mode. [#240](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Improve speed of fastest compression mode by 5-10% [#241](https://github.com/limike954/trajectory-data-00013/pull/1)
	* zstd: Skip creating encoders when not needed. [#238](https://github.com/limike954/trajectory-data-00013/pull/1)
	
* Feb 27, 2020: (v1.10.2) 
	* Close to 50% speedup in inflate (gzip/zip decompression). [#236](https://github.com/limike954/trajectory-data-00013/pull/1) [#234](https://github.com/limike954/trajectory-data-00013/pull/1) [#232](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Reduce deflate level 1-6 memory usage up to 59%. [#227](https://github.com/limike954/trajectory-data-00013/pull/1)
	
* Feb 18, 2020: (v1.10.1)
	* Fix zstd crash when resetting multiple times without sending data. [#226](https://github.com/limike954/trajectory-data-00013/pull/1)
	* deflate: Fix dictionary use on level 1-6. [#224](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Remove deflate writer reference when closing. [#224](https://github.com/limike954/trajectory-data-00013/pull/1)
	
* Feb 4, 2020: (v1.10.0) 
	* Add optional dictionary to [stateless deflate](https://pkg.go.dev/github.com/klauspost/compress/flate?tab=doc#StatelessDeflate). Breaking change, send `nil` for previous behaviour. [#216](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Fix buffer overflow on repeated small block deflate.  [#218](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Allow copying content from an existing ZIP file without decompressing+compressing. [#214](https://github.com/limike954/trajectory-data-00013/pull/1)
	* Added [S2](https://github.com/klauspost/compress/tree/master/s2#s2-compression) AMD64 assembler and various optimizations. Stream speed >10GB/s.  [#186](https://github.com/limike954/trajectory-data-00013/pull/1)

</details>

<details>
	<summary>See changes prior to v1.10.0</summary>

* Jan 20,2020 (v1.9.8) Optimize gzip/deflate with better size estimates and faster table generation. [#207](https://github.com/limike954/trajectory-data-00013/pull/1) by [luyu6056](https://github.com/luyu6056),  [#206](https://github.com/limike954/trajectory-data-00013/pull/1).
* Jan 11, 2020: S2 Encode/Decode will use provided buffer if capacity is big enough. [#204](https://github.com/limike954/trajectory-data-00013/pull/1) 
* Jan 5, 2020: (v1.9.7) Fix another zstd regression in v1.9.5 - v1.9.6 removed.
* Jan 4, 2020: (v1.9.6) Regression in v1.9.5 fixed causing corrupt zstd encodes in rare cases.
* Jan 4, 2020: Faster IO in [s2c + s2d commandline tools](https://github.com/klauspost/compress/tree/master/s2#commandline-tools) compression/decompression. [#192](https://github.com/limike954/trajectory-data-00013/pull/1)
* Dec 29, 2019: Removed v1.9.5 since fuzz tests showed a compatibility problem with the reference zstandard decoder.
* Dec 29, 2019: (v1.9.5) zstd: 10-20% faster block compression. [#199](https://github.com/limike954/trajectory-data-00013/pull/1)
* Dec 29, 2019: [zip](https://godoc.org/github.com/klauspost/compress/zip) package updated with latest Go features
* Dec 29, 2019: zstd: Single segment flag condintions tweaked. [#197](https://github.com/limike954/trajectory-data-00013/pull/1)
* Dec 18, 2019: s2: Faster compression when ReadFrom is used. [#198](https://github.com/limike954/trajectory-data-00013/pull/1)
* Dec 10, 2019: s2: Fix repeat length output when just above at 16MB limit.
* Dec 10, 2019: zstd: Add function to get decoder as io.ReadCloser. [#191](https://github.com/limike954/trajectory-data-00013/pull/1)
* Dec 3, 2019: (v1.9.4) S2: limit max repeat length. [#188](https://github.com/limike954/trajectory-data-00013/pull/1)
* Dec 3, 2019: Add [WithNoEntropyCompression](https://godoc.org/github.com/klauspost/compress/zstd#WithNoEntropyCompression) to zstd [#187](https://github.com/limike954/trajectory-data-00013/pull/1)
* Dec 3, 2019: Reduce memory use for tests. Check for leaked goroutines.
* Nov 28, 2019 (v1.9.3) Less allocations in stateless deflate.
* Nov 28, 2019: 5-20% Faster huff0 decode. Impacts zstd as well. [#184](https://github.com/limike954/trajectory-data-00013/pull/1)
* Nov 12, 2019 (v1.9.2) Added [Stateless Compression](#stateless-compression) for gzip/deflate.
* Nov 12, 2019: Fixed zstd decompression of large single blocks. [#180](https://github.com/limike954/trajectory-data-00013/pull/1)
* Nov 11, 2019: Set default  [s2c](https://github.com/klauspost/compress/tree/master/s2#commandline-tools) block size to 4MB.
* Nov 11, 2019: Reduce inflate memory use by 1KB.
* Nov 10, 2019: Less allocations in deflate bit writer.
* Nov 10, 2019: Fix inconsistent error returned by zstd decoder.
* Oct 28, 2019 (v1.9.1) ztsd: Fix crash when compressing blocks. [#174](https://github.com/limike954/trajectory-data-00013/pull/1)
* Oct 24, 2019 (v1.9.0) zstd: Fix rare data corruption [#173](https://github.com/limike954/trajectory-data-00013/pull/1)
* Oct 24, 2019 zstd: Fix huff0 out of buffer write [#171](https://github.com/limike954/trajectory-data-00013/pull/1) and always return errors [#172](https://github.com/limike954/trajectory-data-00013/pull/1) 
* Oct 10, 2019: Big deflate rewrite, 30-40% faster with better compression [#105](https://github.com/limike954/trajectory-data-00013/pull/1)

</details>

<details>
	<summary>See changes prior to v1.9.0</summary>

* Oct 10, 2019: (v1.8.6) zstd: Allow partial reads to get flushed data. [#169](https://github.com/limike954/trajectory-data-00013/pull/1)
* Oct 3, 2019: Fix inconsistent results on broken zstd streams.
* Sep 25, 2019: Added `-rm` (remove source files) and `-q` (no output except errors) to `s2c` and `s2d` [commands](https://github.com/klauspost/compress/tree/master/s2#commandline-tools)
* Sep 16, 2019: (v1.8.4) Add `s2c` and `s2d` [commandline tools](https://github.com/klauspost/compress/tree/master/s2#commandline-tools).
* Sep 10, 2019: (v1.8.3) Fix s2 decoder [Skip](https://godoc.org/github.com/klauspost/compress/s2#Reader.Skip).
* Sep 7, 2019: zstd: Added [WithWindowSize](https://godoc.org/github.com/klauspost/compress/zstd#WithWindowSize), contributed by [ianwilkes](https://github.com/ianwilkes).
* Sep 5, 2019: (v1.8.2) Add [WithZeroFrames](https://godoc.org/github.com/klauspost/compress/zstd#WithZeroFrames) which adds full zero payload block encoding option.
* Sep 5, 2019: Lazy initialization of zstandard predefined en/decoder tables.
* Aug 26, 2019: (v1.8.1) S2: 1-2% compression increase in "better" compression mode.
* Aug 26, 2019: zstd: Check maximum size of Huffman 1X compressed literals while decoding.
* Aug 24, 2019: (v1.8.0) Added [S2 compression](https://github.com/klauspost/compress/tree/master/s2#s2-compression), a high performance replacement for Snappy. 
* Aug 21, 2019: (v1.7.6) Fixed minor issues found by fuzzer. One could lead to zstd not decompressing.
* Aug 18, 2019: Add [fuzzit](https://fuzzit.dev/) continuous fuzzing.
* Aug 14, 2019: zstd: Skip incompressible data 2x faster.  [#147](https://github.com/limike954/trajectory-data-00013/pull/1)
* Aug 4, 2019 (v1.7.5): Better literal compression. [#146](https://github.com/limike954/trajectory-data-00013/pull/1)
* Aug 4, 2019: Faster zstd compression. [#143](https://github.com/limike954/trajectory-data-00013/pull/1) [#144](https://github.com/limike954/trajectory-data-00013/pull/1)
* Aug 4, 2019: Faster zstd decompression. [#145](https://github.com/limike954/trajectory-data-00013/pull/1) [#143](https://github.com/limike954/trajectory-data-00013/pull/1) [#142](https://github.com/limike954/trajectory-data-00013/pull/1)
* July 15, 2019 (v1.7.4): Fix double EOF block in rare cases on zstd encoder.
* July 15, 2019 (v1.7.3): Minor speedup/compression increase in default zstd encoder.
* July 14, 2019: zstd decoder: Fix decompression error on multiple uses with mixed content.
* July 7, 2019 (v1.7.2): Snappy update, zstd decoder potential race fix.
* June 17, 2019: zstd decompression bugfix.
* June 17, 2019: fix 32 bit builds.
* June 17, 2019: Easier use in modules (less dependencies).
* June 9, 2019: New stronger "default" [zstd](https://github.com/klauspost/compress/tree/master/zstd#zstd) compression mode. Matches zstd default compression ratio.
* June 5, 2019: 20-40% throughput in [zstandard](https://github.com/klauspost/compress/tree/master/zstd#zstd) compression and better compression.
* June 5, 2019: deflate/gzip compression: Reduce memory usage of lower compression levels.
* June 2, 2019: Added [zstandard](https://github.com/klauspost/compress/tree/master/zstd#zstd) compression!
* May 25, 2019: deflate/gzip: 10% faster bit writer, mostly visible in lower levels.
* Apr 22, 2019: [zstd](https://github.com/klauspost/compress/tree/master/zstd#zstd) decompression added.
* Aug 1, 2018: Added [huff0 README](https://github.com/klauspost/compress/tree/master/huff0#huff0-entropy-compression).
* Jul 8, 2018: Added [Performance Update 2018](#performance-update-2018) below.
* Jun 23, 2018: Merged [Go 1.11 inflate optimizations](https://go-review.googlesource.com/c/go/+/102235). Go 1.9 is now required. Backwards compatible version tagged with [v1.3.0](https://github.com/klauspost/compress/releases/tag/v1.3.0).
* Apr 2, 2018: Added [huff0](https://godoc.org/github.com/klauspost/compress/huff0) en/decoder. Experimental for now, API may change.
* Mar 4, 2018: Added [FSE Entropy](https://godoc.org/github.com/klauspost/compress/fse) en/decoder. Experimental for now, API may change.
* Nov 3, 2017: Add compression [Estimate](https://godoc.org/github.com/klauspost/compress#Estimate) function.
* May 28, 2017: Reduce allocations when resetting decoder.
* Apr 02, 2017: Change back to official crc32, since changes were merged in Go 1.7.
* Jan 14, 2017: Reduce stack pressure due to array copies. See [Issue #18625](https://github.com/golang/go/issues/18625).
* Oct 25, 2016: Level 2-4 have been rewritten and now offers significantly better performance than before.
* Oct 20, 2016: Port zlib changes from Go 1.7 to fix zlib writer issue. Please update.
* Oct 16, 2016: Go 1.7 changes merged. Apples to apples this package is a few percent faster, but has a significantly better balance between speed and compression per level. 
* Mar 24, 2016: Always attempt Huffman encoding on level 4-7. This improves base 64 encoded data compression.
* Mar 24, 2016: Small speedup for level 1-3.
* Feb 19, 2016: Faster bit writer, level -2 is 15% faster, level 1 is 4% faster.
* Feb 19, 2016: Handle small payloads faster in level 1-3.
* Feb 19, 2016: Added faster level 2 + 3 compression modes.
* Feb 19, 2016: [Rebalanced compression levels](https://blog.klauspost.com/rebalancing-deflate-compression-levels/), so there is a more even progression in terms of compression. New default level is 5.
* Feb 14, 2016: Snappy: Merge upstream changes. 
* Feb 14, 2016: Snappy: Fix aggressive skipping.
* Feb 14, 2016: Snappy: Update benchmark.
* Feb 13, 2016: Deflate: Fixed assembler problem that could lead to sub-optimal compression.
* Feb 12, 2016: Snappy: Added AMD64 SSE 4.2 optimizations to matching, which makes easy to compress material run faster. Typical speedup is around 25%.
* Feb 9, 2016: Added Snappy package fork. This version is 5-7% faster, much more on hard to compress content.
* Jan 30, 2016: Optimize level 1 to 3 by not considering static dictionary or storing uncompressed. ~4-5% speedup.
* Jan 16, 2016: Optimization on deflate level 1,2,3 compression.
* Jan 8 2016: Merge [CL 18317](https://go-review.googlesource.com/#/c/18317): fix reading, writing of zip64 archives.
* Dec 8 2015: Make level 1 and -2 deterministic even if write size differs.
* Dec 8 2015: Split encoding functions, so hashing and matching can potentially be inlined. 1-3% faster on AMD64. 5% faster on other platforms.
* Dec 8 2015: Fixed rare [one byte out-of bounds read](https://github.com/klauspost/compress/issues/20). Please update!
* Nov 23 2015: Optimization on token writer. ~2-4% faster. Contributed by [@dsnet](https://github.com/dsnet).
* Nov 20 2015: Small optimization to bit writer on 64 bit systems.
* Nov 17 2015: Fixed out-of-bound errors if the underlying Writer returned an error. See [#15](https://github.com/klauspost/compress/issues/15).
* Nov 12 2015: Added [io.WriterTo](https://golang.org/pkg/io/#WriterTo) support to gzip/inflate.
* Nov 11 2015: Merged [CL 16669](https://go-review.googlesource.com/#/c/16669/4): archive/zip: enable overriding (de)compressors per file
* Oct 15 2015: Added skipping on uncompressible data. Random data speed up >5x.

</details>

# deflate usage

The packages are drop-in replacements for standard library [deflate](https://godoc.org/github.com/klauspost/compress/flate), [gzip](https://godoc.org/github.com/klauspost/compress/gzip), [zip](https://godoc.org/github.com/klauspost/compress/zip), and [zlib](https://godoc.org/github.com/klauspost/compress/zlib). Simply replace the import path to use them:

Typical speed is about 2x of the standard library packages.

| old import       | new import                            | Documentation                                                           |
|------------------|---------------------------------------|-------------------------------------------------------------------------|
| `compress/gzip`  | `github.com/klauspost/compress/gzip`  | [gzip](https://pkg.go.dev/github.com/klauspost/compress/gzip?tab=doc)   |
| `compress/zlib`  | `github.com/klauspost/compress/zlib`  | [zlib](https://pkg.go.dev/github.com/klauspost/compress/zlib?tab=doc)   |
| `archive/zip`    | `github.com/klauspost/compress/zip`   | [zip](https://pkg.go.dev/github.com/klauspost/compress/zip?tab=doc)     |
| `compress/flate` | `github.com/klauspost/compress/flate` | [flate](https://pkg.go.dev/github.com/klauspost/compress/flate?tab=doc) |

You may also be interested in [pgzip](https://github.com/klauspost/pgzip), which is a drop-in replacement for gzip, which support multithreaded compression on big files and the optimized [crc32](https://github.com/klauspost/crc32) package used by these packages.

The packages implement the same API as the standard library, so you can use the original godoc documentation: [gzip](http://golang.org/pkg/compress/gzip/), [zip](http://golang.org/pkg/archive/zip/), [zlib](http://golang.org/pkg/compress/zlib/), [flate](http://golang.org/pkg/compress/flate/).

Currently there is only minor speedup on decompression (mostly CRC32 calculation).

Memory usage is typically 1MB for a Writer. stdlib is in the same range. 
If you expect to have a lot of concurrently allocated Writers consider using 
the stateless compression described below.

For compression performance, see: [this spreadsheet](https://docs.google.com/spreadsheets/d/1nuNE2nPfuINCZJRMt6wFWhKpToF95I47XjSsc-1rbPQ/edit?usp=sharing).

To disable all assembly add `-tags=noasm`. This works across all packages.

# Stateless compression

This package offers stateless compression as a special option for gzip/deflate. 
It will do compression but without maintaining any state between Write calls.

This means there will be no memory kept between Write calls, but compression and speed will be suboptimal.

This is only relevant in cases where you expect to run many thousands of compressors concurrently, 
but with very little activity. This is *not* intended for regular web servers serving individual requests.  

Because of this, the size of actual Write calls will affect output size.

In gzip, specify level `-3` / `gzip.StatelessCompression` to enable.

For direct deflate use, NewStatelessWriter and StatelessDeflate are available. See [documentation](https://godoc.org/github.com/klauspost/compress/flate#NewStatelessWriter)

A `bufio.Writer` can of course be used to control write sizes. For example, to use a 4KB buffer:

```go
	// replace 'ioutil.Discard' with your output.
	gzw, err := gzip.NewWriterLevel(ioutil.Discard, gzip.StatelessCompression)
	if err != nil {
		return err
	}
	defer gzw.Close()

	w := bufio.NewWriterSize(gzw, 4096)
	defer w.Flush()
	
	// Write to 'w' 
```

This will only use up to 4KB in memory when the writer is idle. 

Compression is almost always worse than the fastest compression level 
and each write will allocate (a little) memory. 


# Other packages

Here are other packages of good quality and pure Go (no cgo wrappers or autoconverted code):

* [github.com/pierrec/lz4](https://github.com/pierrec/lz4) - strong multithreaded LZ4 compression.
* [github.com/cosnicolaou/pbzip2](https://github.com/cosnicolaou/pbzip2) - multithreaded bzip2 decompression.
* [github.com/dsnet/compress](https://github.com/dsnet/compress) - brotli decompression, bzip2 writer.
* [github.com/ronanh/intcomp](https://github.com/ronanh/intcomp) - Integer compression.
* [github.com/spenczar/fpc](https://github.com/spenczar/fpc) - Float compression.
* [github.com/minio/zipindex](https://github.com/minio/zipindex) - External ZIP directory index.
* [github.com/ybirader/pzip](https://github.com/ybirader/pzip) - Fast concurrent zip archiver and extractor.

# license

This code is licensed under the same conditions as the original Go code. See LICENSE file.





