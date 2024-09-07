## Introduction
This page describe the XMPR format, this format stores mesh data for 3D models.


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
| `0x08` | uShort | Offset to the [vertex section](https://github.com/Tiniifan/StudioElevenLib/wiki/XMPR#vertices) |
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

Each entries point to a vector in the [vertex section](https://github.com/Tiniifan/StudioElevenLib/wiki/XMPR#vertices)

#### Vertices
Uncompress this section before reading.

The **N** count in the [attribute buffer section](https://github.com/Tiniifan/StudioElevenLib/wiki/XMPR#attribute-buffer) corresponds to a vertex type to read:
| Count **N** | Vertex | Data type |
|-------------|--------|--------|
| 0 | Vertex buffer | Vector3(float, float, float) |
| 1 | Tangent | Float32[4] |
| 2 | Vertex normal | Vector3(float, float, float) |
| 3 | Unknown |  |
| 4 | UVs | Vector2(float, 1.0 - float) |
| 5 | UVs | Vector2(float, 1.0 - float) |
| 6 | Unknown |  |
| 7 | Bone weight | Vector4(float, float, float, float) |
| 8 | Bone indices | uInt[4] |
| 9 | Vertex color | Color(a: float, r: float, g: float, b:float) |

Repeat for each point count in the [header](https://github.com/Tiniifan/StudioElevenLib/wiki/XMPR#header)

in pseudo-code:
```python
node_table = []
...
for i in range(point_count):
    for j in range(10):
        switch (j):
            case 0:
                vertex_buffer: vector3(
                    x: float,
                    y: float,
                    z: float
                )
            case 1:
                tangent: float32Array[
                    float,
                    float,
                    float,
                    float
                ]
            case 2:
                vertex_normal: vector3(
                    x: float,
                    y: float,
                    z: float
                )
            case 4:
                uv: vector2(
                    u: float,
                    v: float,
                )
            case 5:
                uv2: vector2(
                    u: float,
                    v: float,
                )
            case 7:
                bone_weight: vector4(
                    x: float,
                    y: float,
                    z: float,
                    w: float
                )
            case 8:
                bone_indices: uIntArray(
                    node_table[uInt],
                    node_table[uInt],
                    node_table[uInt],
                    node_table[uInt]
                )
            case 9:
                vertex_color: color(
                    a: float,
                    r: float,
                    g: float,
                    b: float
                )
```

### XPVI


