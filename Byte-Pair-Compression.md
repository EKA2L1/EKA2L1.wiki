Byte Pair Compression is an old, ancient compression used when designed EPOC in the mid 1990s.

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
- Data:
    * uint8_t total_pairs;

- If the total_pairs is less then 32, then the pair is structured like below:
  ``` 
   struct key_pair:
        uint8_t key;
        uint8_t data_a;
        uint8_t data_b;
  ```

- Read and store this in a table. 

## Reference:
- [Open Sourced Byte Pair stream](https://github.com/SymbianSource/oss.FCL.sf.os.kernelhwsrv/blob/0c3208650587ac0230aed8a74e9bddb5288023eb/userlibandfileserver/fileserver/sfile/sf_pgcompr.cpp)
- [Elf2E32 Byte Pair](https://github.com/fedor4ever/elf2e32/blob/master/source/byte_pair.cpp)
