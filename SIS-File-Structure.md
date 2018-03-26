**NEEDS REVIEW**

# HEADER
```c++
struct sis_header {
            uint32_t uid1;
            uint32_t uid2;
            uint32_t uid3;
            uint32_t uid4;

            uint16_t checksum;
            uint16_t lang_count;
            uint16_t file_count;
            uint16_t req_count;

            uint16_t install_lang;
            uint16_t install_file;
            uint16_t install_drive;

            uint16_t cap_count;
            uint32_t install_ver;

            uint16_t option;
            uint16_t type;

            uint16_t major;
            uint16_t minor;

            uint32_t variant;
            uint32_t langs_offset;
            uint32_t files_offset;
            uint32_t reqs_offset;

            uint32_t certs_offset;
            uint32_t names_offset;
}
```