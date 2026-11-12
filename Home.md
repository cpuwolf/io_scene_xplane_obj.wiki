# X-Plane Art & Tooling Notes

Working notes on X-Plane art authoring: baking textures in Blender, packing them the way X-Plane expects,
and getting them into an OBJ8. Everything here has been used on real assets rather than copied from a manual,
and each page states which versions it was checked against.

These are not official Laminar Research documents. Where a claim comes from X-Plane documentation or a
public forum thread, the page links to it so you can check the source yourself.

## The toolchain at a glance

```
Blender 5.2.2 LTS  ->  The Better Baker 5.1.1  ->  X-Plane PBR Texture Generator  ->  X-Plane OBJ8
(modelling/materials)  (bake channel maps)        (pack into PBR, in the browser)    (TEXTURE_NORMAL)
```

## Pages

| Page | What it covers |
|---|---|
| [X-Plane PBR Texture Pipeline](X-Plane-PBR-Texture-Pipeline) | The whole chain: why X-Plane needs channel packing, how the four channels are laid out, the three stages end to end, and a troubleshooting checklist |
| [The Better Baker](The-Better-Baker) | The Blender baking extension: capabilities, installation, pitfalls |
| [X-Plane PBR Texture Generator](X-Plane-PBR-Texture-Generator) | The packing stage: three inputs, one output, runs in the browser, verifies the channels |

## Start here

If metal surfaces look like plastic in the sim, read
[X-Plane PBR Texture Pipeline](X-Plane-PBR-Texture-Pipeline) — the first section explains why, and the
troubleshooting table usually names the exact cause.

## Corrections

If something here is wrong for your X-Plane version, it is worth fixing. Open an issue on the repository
this wiki belongs to, or edit the page directly.
