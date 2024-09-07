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
All offsets are relative to the start of this section.
| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | Long | Section identifier (**XPRM**) |
| `0x04` | uInt | Offset to the vertex buffer section [(**XPVB**)](https://github.com/Tiniifan/StudioElevenLib/wiki/XMPR#xpvb) |
| `0x08` | uInt | Size of the **XPVB** section |
| `0x0C` | uInt | Offset to the vertex index section [(**XPVI**)](https://github.com/Tiniifan/StudioElevenLib/wiki/XMPR#xpvi) |
| `0x10` | uInt | Size of the **XPVI** section |

### XPVB
#### Header
All offsets are relative to the start of this section.
| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | Long | Section identifier (**XPVB**) |
| `0x04` | uShort | Offset to the [attribute buffer section](https://github.com/Tiniifan/StudioElevenLib/wiki/XMPR#attribute-buffer) |
| `0x06` | uShort | Size of the attribute buffer section |
| `0x08` | uShort | Offset to the vertex section |
| `0x0A` | uShort | Stride |
| `0x0C` | uInt | The count of each points in the vertex section |

#### Attribute buffer
Uncompress this section before reading.

Repeat 10 (**N**) times.
| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | Byte | ACount[**N**] |
| `0x01` | Byte | AOffset[**N**] |
| `0x02` | Byte | ASize[**N**] |
| `0x03` | Byte | AType[**N**] |
| `0x28` |  | End of this section |

### XPVI


