## Introduction

### Header
| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | Long | File indentifier (**XMPR**) |
| `0x04` | uInt | Offset to the Next section of the file [(**XPRM**)](https://github.com/Tiniifan/StudioElevenLib/wiki/XMPR#xprm) |
| `0x08+0x20` | uInt | Unknown offsets |
| `0x30` | uInt | Offset to the name of the mesh |
| `0x34` | uInt | Size of the name |
| `0x38` | uInt | Offset to the name of the material |
| `0x3C` | uInt | Size of the name |

### XPRM
| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | Long | Section identifier (**XPRM**) |
| `` |  |  |
| `` |  |  |
| `` |  |  |



