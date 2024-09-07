## Introduction
This page describes the .mbn format, it contains bones data for one bone.

### Header
| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | uInt | Name of the bone |
| `0x04` | uInt | Name of the bone parent |
| `0x0C` |  | End of header |

Names are Crc32 hashed.

### Bone coordinates
The first 3 floats determines the location xyz of the bone.

The next 9 floats (**f**) correspond to a 3×3 rotation matrix (**rm**):
```python
rm = [
    f[0], f[1], f[2],
    f[3], f[4], f[5],
    f[6], f[7], f[8]
]
```
The next 3 floats determines the scale xyz of the bone.

####