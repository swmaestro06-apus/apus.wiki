```
#
# ELF header for 64-bit machines
# Please see Elf64_Ehdr in /usr/include/elf.h
#
struct elf_hdr {
  c8[3]  ident       = [ 'E', 'L', 'F' ]
  u8     magic       = 0x7f
  u8     class       = 2    # 64 bit
  u8     data               # 1 = little endian, 2 = big endian
  u8     elf_ver     = 1
  u8     os_abi
  u8     abi_ver
  u8[7]  pad
  u16    obj_type
  u16    machine            # 64 = AMD x86_64
  u32    obj_ver
  u64    entry
  u64    phoff
  u64    shoff
  u32    flags
  u16    ehsize
  u16    phentsz
  u16    phnum
  u16    shentsz
  u16    shnum
  u16    shstridx
}

var elf_hdr h

read(h)
print(h)
```