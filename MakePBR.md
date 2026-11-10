# MakePBR

A small utility that merges a normal map, a metallic map and a roughness map into a single
**X-Plane PBR map** (normal/material map). It is the second stage of
[X-Plane PBR Texture Pipeline](X-Plane-PBR-Texture-Pipeline).

## Facts

| Item | Value |
|---|---|
| Author | Moooce |
| Version | 0.92 (the listing also shows 1.0.0), 2024-12-15 |
| Source | X-Plane.Org Forum file 87169 |
| Size | 2.19 MB |
| Platform | Windows 64-bit; Linux/macOS under WINE (multiple public reports) |
| 8K | The 0.92 64-bit build handles 8K textures |

## What it does

- Three inputs, one output, and it **inverts roughness automatically** (X-Plane's alpha channel holds
  glossiness).
- Output resolution is configurable; the resize buttons change the resolution of the source images
  (**they overwrite the source files** — back them up).
- Setups are saved as **projects**: one per PBR map, so after changing a material in Blender you open the
  project and press **GO**.
- Ships with a sample project (screw heads).

## Pitfalls

- Antivirus engines occasionally flag the executable. The author reports no alert on a clean machine;
  decide for yourself, or run it under WINE.
- Output is a PNG with alpha. Any downstream step that flattens it to 24-bit RGB silently destroys the
  gloss (alpha) data.
- It only packs. It does not do UVs, does not bake, and does not touch albedo — albedo is a separate
  `TEXTURE`.

See also: [The Better Baker](The-Better-Baker)

## Source

- [Make PBR — X-Plane.Org Forum, file 87169](https://forums.x-plane.org/files/file/87169-make-pbr/)
