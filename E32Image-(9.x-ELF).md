## Header spec:
```c++
struct eka2img_header {
            eka2_img_type uid1;
            uint32_t uid2;
            uint32_t uid3;
            uint32_t check;
            uint32_t sig;

            uint32_t header_crc;

            uint16_t major;
            uint16_t minor;

            uint32_t compression_type;

            uint8_t petran_major;
            uint8_t petran_minor;
            uint16_t petran_build;

            uint32_t msb;
            uint32_t lsb;

            eka2_flags flags;
            uint32_t code_size;
            uint32_t data_size;

            uint32_t heap_size_min;
            uint32_t heap_size_max;

            uint32_t stack_size;
            uint32_t bss_size;
            uint32_t entry_point;

            uint32_t code_base;
            uint32_t data_base;
            uint32_t dll_ref_table_count;

            uint32_t export_dir_offset;
            uint32_t export_dir_count;

            uint32_t text_size;
            uint32_t code_offset;
            uint32_t data_offset;

            uint32_t import_offset;
            uint32_t code_reloc_offset;
            uint32_t data_reloc_offset;

            uint16_t priority;
            eka2_cpu cpu;
}
```

EKA2_CPU: There are variety types of cpu:
- 0x2000: ARMv4
- 0x2001: ARMv5
- 0x2002: ARMv6
- 0x4000: MStar (may throw this away)

Signature: field sig must be 'EPOC'

## Import section:
- Import offset: The offset to the import section, specified in the header
- Import count: aka dll_ref_count (total DLL references)

```c++
struct eka2_import_block {
            uint32_t dll_name_offset; //relative to the import section
            int32_t number_of_imports; // number of imports from this dll
            std::vector<uint32_t> ordinals;	// TUint32 iImport[iNumberOfImports];
            std::string dll_name;
}
```
Although mrRossete wrote this only for EKA1, this is the same as EKA2

```c++
 struct eka2_import_section
        {
            int32_t size; // size of this section
            std::vector<eka2img_import_block> imports; // E32ImportBlock[iDllRefTableCount];
        };
```

## Relocations
- See all relocation code on ARM ELF spec
- The relocation offset is in the header
- Header of the relocation section:

```c++
 struct eka2_reloc_section {
            uint32_t size; // The total size of section
            uint32_t num_relocs; // The total relocations

            std::vector<eka2_reloc_entry> entries;
        };
```

- After the relocation section, there is multiple entries with relocation code along with each entry
```c++
        struct eka2_reloc_entry {
            uint32_t base;
            uint32_t size;
        };
```

- PLEASE NOTE THAT THIS IS TRICKY: 
    * The size includes itself, the base variable size and all relocation code size. This is detected [here](https://github.com/fedor4ever/elf2e32/blob/master/source/e32imagefile.cpp#L460)
and [here](https://github.com/fedor4ever/elf2e32/blob/master/source/e32imagefile.cpp#L468). 
    * You may not noticed this, but first the page size is added with the entry size. Then it's added with each relocation bytes (2 bytes). Therefore, to get the total size of relocation bytes, subtract the size in relocation entry with 8.

## Compression
- EPOC core uses ancient compression algorithm, since at 1994 there was byte pair compression doc published and zlib hasnt been so popular yet
- See elf2e32 for inflating/deflating and byte pair compression. EKA2L1 has poor support for byte pair compression. 

## Addition
- Stubbing
    * Stub a swi call and a mov call into the code. In the import section, add the offset of those stubs.
    * When interrupt hook is called, it will read the symbol in the mov call.

- Bridging
    * Unimplemented

## Document and repo referenced
- Example loader: [link](https://github.com/bentokun/EKA2L1/blob/master/src/emu/loader/src/eka2img.cpp)
- Repo:
    * [ELF2E32](https://github.com/fedor4ever/elf2e32)
    * [Engagemu](https://github.com/mrRosset/Engemu)
- Documents:
    * [Attoney's document about da header](https://web.archive.org/web/20080612140629/http://www.antonypranata.com:80/articles/new-symbian-os-9-executable-file-format-e32image)
    * [SOI Appendix 2](http://staff.ustc.edu.cn/~dingqing/teach/project/mobile/symbian%20os%20internal.pdf)