# XCL Format (.sil)

## Introduction

This format contains the data required to render **mesh outlines** in the game.  
The system works by duplicating the mesh faces with different normals and vertex colors.  
In the documentation, I will talk about layers. Layers are just a word used to refer to all faces that are similar.

## Outline principle

- Each face of the mesh is **duplicated**.
- **First layer**:
  - Inside normals
  - These faces are not visible because it's hidden by the second layer
  - Vertex color = **black**
- **Second layer**:
  - Outside normals
  - These faces are visible, they are the faces you see when you look at the model.
  - Vertex color = **red**

The **thickness** parameter controls how many times the face of the first layer is duplicated to increase the outline thickness.

The **visibility** parameter defines outline visibility, but the parameter name is misspelled. Here is a little more detail about what it does:
- Closer to **0** → outline is **more visible**
- Closer to **1** → outline is **less visible**

**Note**: Changing the first layer's color (normally black) could affect the final outline color.

## Header

| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | uInt | Magic `0x4C534358` (`XSCL`) |
| `0x04` | Int  | Offset to outline data |
| `0x08` | Int  | Mesh offset |
| `0x0C` | Int  | Mesh length |
| `0x10` | Int  | CMB1 offset |
| `0x14` | Int  | CMB1 length |
| `0x18` | Int  | CMB2 offset |
| `0x1C` | Int  | CMB2 length |

## Outline Mesh Data

Outline data starts at `outline_offset` (`0x20`).

**Note**: Outline data block is compressed with L5 compression.

| Offset | Type | Description |
|--------|------|-------------|
| `0x00` | uInt | Crc32 hash of the outline |
| `0x04` | uInt | Parent (always 0) |
| `0x08` | uInt | Number of meshes |
| `0x0C` | ...  | Outline parameters array |
| `0x54` | float | **Thickness** parameter (index 20 in outline_mesh_data array) |
| `0x58` | float | **Visibility** parameter (index 21 in outline_mesh_data array) |
| ...    | uInt | Crc32 hash of each mesh |

The outline parameters block contains various settings, with **thickness** at offset `0x54` and **visibility** at offset `0x58` from the start of the outline data section.

## CMB1 and CMB2 Data

Two blocks (`CMB1` and `CMB2`) follow the outline section.  
We don't know what CMBs are used for, but they are mandatory in .sil files for outlines to work.  
Each block has the same structure:

### CMB

| Offset | Type  | Description |
|--------|-------|-------------|
| `0x00:0x07` | QWord | Header `0x0000303043424D43` |
| `0x08:0x09` | uShort | Data offset `0x000C` |
| `0x0A:0x0B` | uShort | Unknown data |
| `0x0C` to CMB1/CMB2 length | ... | CMB1/CMB2 data block |

**Note**: The CMB data block is compressed with L5 compression.