Byte Pair Compression is an old, ancient compression used by Nokia when designed EPOC in the mid 1990s.

## Structure

A Byte Pair data structure is described in pseudo code below:

```
struct BytePairHeader:
    uint32_t size_of_data
    uint32_t decompressed_size
    uint16_t num_pages

    array<NUM_OF_PAGES> page_size
```

After the header is the compressed data.

## Decompression method description 
- Zero: See Byte Pair Compression on Wikipedia
- First uint8_t is the number of tokens
- Next, read those tokens to get the pair key
- Then, do things like normal as you see on Wikipedia (maybe not right?)
- https://github.com/fedor4ever/elf2e32/blob/master/source/byte_pair.cpp#L316
- The code in EKA2L1 is a cleaner version of this: instead of using labels, it uses lambda. 
- https://en.wikipedia.org/wiki/Byte_pair_encoding

## Reference:
- [Open Sourced Byte Pair stream](https://github.com/SymbianSource/oss.FCL.sf.os.kernelhwsrv/blob/0c3208650587ac0230aed8a74e9bddb5288023eb/userlibandfileserver/fileserver/sfile/sf_pgcompr.cpp)
- [Elf2E32 Byte Pair](https://github.com/fedor4ever/elf2e32/blob/master/source/byte_pair.cpp)
