# BCLIM

CLIM (Ctr Layout Image)

## Structure

The Headers can be found at the end of the file - Imag Header and BCLIM header Size

**BCLIM Header:**

| Offset | Size | Description |
|--|--|--|
| - | 0x04 | Magic "CLIM" |
| - + 0x04 | 0x02 | Endianness |
| - + 0x06 | 0x02 | Header Size |
| - + 0x08 | 0x04 | Version |
| - + 0x0c | 0x04 | File Size |
| - + 0x10 | 0x04 | Section Count |

** IMAG Header**
| Offset | Size | Description |
|--|--|--|
| - | 0x04 | Magic "imag"|
| - + 0x04 | 0x04 | Header Size |
| - + 0x08 | 0x02 | Width |
| - + 0x0a | 0x02 | Height |
| - + 0x0e | 0x04 | Format |
| - + 0x12 | 0x04 | Image Size |

**ImHex Pattern**

```c++
#include <std/mem.pat>

enum Format : u32 {
L8,
A8,
LA4,
LA8,
HILO8,
RGB565,
RGB888,
RGBA5551,
RGBA4444,
RGBA8888,
ETC1,
ETC1A4,
L4,
A4,
};

struct BCLIM {
 char Magic[4];  // 0x4d494c43 "CLIM"
 u16 Endianness;
 u16 HeaderSize;
 u32 Version;
 u32 FileSize;
 u32 NumSections;
};

struct IMAG {
char Magic[4];  // 0x67616d69 "imag"
u32 HeaderSize;
u16 Width;
u16 Height;
Format Format;  // A bit waste of data lol
u32 ImageSize;
};

BCLIM bclim @std::mem::size() - sizeof(IMAG)-sizeof(BCLIM);
IMAG imag @std::mem::size() - sizeof(IMAG);
```