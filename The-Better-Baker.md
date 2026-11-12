# The Better Baker (PBR Baker)

A PBR baking extension for Blender by **Chaim Mendes**, GPL-3.0-or-later, distributed through
extensions.blender.org. It is the first stage of [X-Plane PBR Texture Pipeline](X-Plane-PBR-Texture-Pipeline).

## Facts

| Item | Value |
|---|---|
| Author | Chaim Mendes |
| Version | 5.1.1 (2026-10-04) |
| Source | extensions.blender.org/add-ons/thebetterbaker |
| License | GPL-3.0-or-later |
| Blender | `blender_version_min = 5.1.0`; manifest states 5.2 LTS tested |

## Capabilities

- Bakes **all materials in an object at once** into one PBR set — no need to merge objects. This is the main
  advantage over the built-in baker.
- Can bake a single material into a tileable PBR set without UV mapping.
- Traces the node graph backwards, including through Mix Shader chains, to extract isolated channel data.
- UDIM support, auto-save; 5.1.1 adds bake margins and enables persistent data by default.
- Bakeable channels: base color, roughness, metallic, normal, clearcoat weight/roughness,
  emission color/strength, transmission weight, subsurface weight, specular IOR level, alpha.

## Use in an X-Plane workflow

Bake only what X-Plane needs: base color (-> `TEXTURE`), normal, metallic and roughness
(the last three go to [X-Plane PBR Texture Generator](X-Plane-PBR-Texture-Generator)). Use powers of two for resolution and do not set bake margins to 0.

## Pitfalls

- Build materials with Principled BSDF. Metallic/roughness inside custom node groups may not be recognised
  by the backwards node trace.
- Extension installs are per Blender major version: upgrading Blender means reinstalling or updating the
  add-on.

## Source

- [The Better Baker - PBR Baker — extensions.blender.org](https://extensions.blender.org/add-ons/thebetterbaker/)
