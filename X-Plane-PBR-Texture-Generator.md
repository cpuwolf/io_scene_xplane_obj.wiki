# X-Plane PBR Texture Generator

The packing stage of [X-Plane PBR Texture Pipeline](X-Plane-PBR-Texture-Pipeline): it merges a normal map,
a metallic map and a roughness map into a single **X-Plane PBR map** (normal/material map).

Runs in the browser: <https://x-plane.vip/quickmade/xppbr/>

| Item | Value |
|---|---|
| Where | <https://x-plane.vip/quickmade/xppbr/> |
| Form | Single-page web app — no install, no account, no upload |
| Platform | Any modern desktop browser. Checked in Chrome; where WebAssembly is blocked it falls back to a JavaScript kernel and still produces identical bytes. Works offline as a saved `.html` file too |
| Input | PNG (decoded exactly) or JPEG, one file each for normal, metallic, roughness |
| Output | 8-bit RGBA PNG, one per texture set, no colour-management chunks |
| Cost | Free |

## What it does

- Three inputs, one output, and it **inverts roughness automatically** — X-Plane's alpha channel holds
  glossiness, not roughness.
- Roles are recognised from the pixels, so **file names do not matter**. Files are grouped into texture
  sets by base name, so `wing_normal` + `wing_metal` + `wing_rough` become one texture, and dropping a
  whole folder processes every set in it.
- The blue channel gets F0, not raw metalness: by default a metalness of *m* is written as
  `F0 = 0.04 + 0.96*m`, so non-metal areas sit on the physical dielectric F0 instead of 0. Set the F0
  floor to **0** to pass the metalness value through untouched.
- Every output is read back and checked channel by channel before it is offered for download: R/G must
  equal the source normal, B and A must equal the computed tables, and the PNG must be 8-bit RGBA with
  no `gAMA`/`sRGB`/`iCCP` chunk.
- **Mismatched texture sizes are rejected rather than resampled.** Rescaling a normal map averages unit
  vectors and breaks the RG-to-B correspondence, so the tool refuses instead of guessing.

## Options that matter

| Option | When to change it |
|---|---|
| Normal map handedness -> DirectX | Normal maps baked outside Blender (Substance, Maya, Unity) use +Y down. Flip G or the sim shows ripple artefacts |
| Roughness / metallic are sRGB | Only when the maps came out of Photoshop as *visually interpreted* greyscale. Blender and Substance bakes are linear data — the default |
| F0 floor | `0.04` = physical dielectric F0 (IOR 1.5). `0` = write the metalness value as-is |

## Pitfalls (identical for any packer)

- The output must stay a 32-bit RGBA PNG. Flattening it to 24-bit RGB deletes the alpha channel and with
  it all of the gloss.
- It only packs. It does not bake, does not touch UVs and does not touch albedo — albedo stays a separate
  `TEXTURE`.
- A wrong G-flip is only visible in the simulator, never in an image viewer.

## Migrating from MakePBR

MakePBR's output is the same format and can be used as-is. If you already have packed maps and only want
to keep them, do not re-pack them — their blue channel already carries the material. If you do run such a
map through this tool, set the F0 floor to `0` to reproduce the original blue channel byte for byte.

## Source

- <https://x-plane.vip/quickmade/xppbr/>
