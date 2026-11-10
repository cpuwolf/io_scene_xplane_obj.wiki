# X-Plane PBR Texture Pipeline

**Tested toolchain:**

```
Blender 5.2.2 LTS  ->  The Better Baker 5.1.1  ->  MakePBR 0.92  ->  X-Plane OBJ8
(modelling/materials)  (bake channel maps)        (pack into PBR)   (TEXTURE_NORMAL)
```

Each stage does one thing, and the hand-off between them is ordinary image files — any stage can be
replaced with another tool.

| Stage | Tool | Input | Output |
|---|---|---|---|
| Bake | [The Better Baker](The-Better-Baker) | Mesh with materials | One PNG each for base color, normal, metallic, roughness |
| Pack | [MakePBR](MakePBR) | Normal + metallic + roughness | One X-Plane PBR map (normal/material) |
| Deliver | XPlane2Blender or hand-written OBJ8 | Albedo + PBR | `TEXTURE` + `TEXTURE_NORMAL` + `NORMAL_METALNESS` |

The premise of the whole chain: **X-Plane has no separate roughness map and no separate metalness map.**
It stores the material inside the four channels of the normal map. So something has to do the
channel packing — that is the only reason MakePBR exists.

## Why packing is required: the channel contract

X-Plane's "normal map" is really a **normal + material map** (introduced in X-Plane 11, unchanged in 12;
see [The X-Plane 12 Material Model](https://developer.x-plane.com/article/the-x-plane-12-material-model/)):

| Channel | Content | Notes |
|---|---|---|
| R / G | Tangent-space normal XY | Z is reconstructed by the engine at render time, hence two channels |
| B | Base reflectance (F0) | In metalness mode this **is** metalness: 0 = no specular/non-metal, 0.04 = typical dielectric, 1.0 = pure metal |
| A | **Glossiness** | Gloss, not roughness: 1.0 = smoothest, 0.0 = roughest |

Therefore **the roughness map must be inverted** before it can go into the alpha channel. [MakePBR](MakePBR) does
this automatically; hand-rolled scripts and Photoshop actions most often get the direction wrong.

X-Plane does not expose separate metalness and F0 channels (performance): F0 in the 0.00-0.08 range is used
as both metalness and F0, and above 0.08 it is used as metalness while F0 is clamped to 0.08 — so the blue
channel is metalness *and* reflectance and the two cannot be tuned independently.

## Step 1 — Bake in Blender

1. Install [The Better Baker](The-Better-Baker) (Blender -> Preferences -> Get Extensions -> "The Better Baker").
   It requires Blender >= 5.1; 5.2 LTS is what this chain was tested on.
2. Keep **multiple materials per object** — merging is not required. This is its main advantage over the
   built-in baker.
3. Bake the channels X-Plane needs: base color, normal, metallic, roughness (others as required).
4. Set the resolution — texture edge lengths must be powers of two; this is mandatory for normal maps.
   Leave Bake Margins at its default; 0 produces seams.
5. Bake into a fixed folder. The [MakePBR](MakePBR) project will point at those file names indefinitely.

Build materials with **Principled BSDF**. The add-on traces the node graph backwards and can extract
isolated channels even through Mix Shader chains, but metallic/roughness buried inside custom node groups
is hit-or-miss.

## Step 2 — Pack with MakePBR

1. Create one project per PBR map, pointing at the three maps from step 1.
2. Set the output resolution and output path.
3. Press **GO**. Roughness is inverted automatically and the three maps are merged into one PNG with alpha.
4. The loop from then on: change the material in Blender -> re-bake -> open the project in MakePBR -> GO.

> **Warning** — the three resize buttons in the UI rewrite the *source* image files rather than copying
> them. Back the sources up before touching them; better, fix resolution at bake time and leave them alone.

Platform: Windows 64-bit natively; Linux and macOS run it under WINE (multiple public reports).
Some antivirus engines occasionally flag the executable; the author states a fresh download triggers no
alert on a clean machine. Judge that for yourself before the first run.

## Step 3 — Hand off to X-Plane

Three things are needed in the OBJ8 globals section, with `NORMAL_METALNESS` after `TEXTURE`:

```
A
800
OBJ

TEXTURE         fuselage_ALB.png
TEXTURE_NORMAL  1 fuselage_NRM.png
GLOBAL_specular 1.0
NORMAL_METALNESS
```

| Requirement | Why |
|---|---|
| `NORMAL_METALNESS` | Without it X-Plane does not read the blue channel as F0/metalness, and metal never lights up |
| `GLOBAL_specular 1.0` | Required whenever metalness is in use; per-material `ATTR_shiny_rat` must no longer be written |
| Order: `TEXTURE` then `NORMAL_METALNESS` | Needed after each `TEXTURE` line for draped and non-draped material groups alike |
| PNG (not DDS), power-of-two, 24-bit RGB + 8-bit alpha | Mandatory for normal maps; drop the alpha channel and gloss is gone |

With XPlane2Blender, tick **Normal Metalness** — since v4.1 it lives in **OBJ Settings -> Textures**
(the Material tab in older versions) — and the exporter writes both lines. All materials in one OBJ must
share that value.

X-Plane 12's OBJ8 also has a `TEXTURE_MAP` form, which cannot be combined with `TEXTURE_NORMAL`. Which one
applies depends on the exporter version; the `TEXTURE` + `TEXTURE_NORMAL` + `NORMAL_METALNESS` combination
above is the one this chain was tested with.

## Troubleshooting checklist

Check in this order — highest hit rate first:

| Symptom | Cause |
|---|---|
| Metal never lights up, looks like plastic | Blue channel all black; `NORMAL_METALNESS` missing; `GLOBAL_specular` not 1.0 |
| Everything too bright and washed out | Alpha holds roughness that was never inverted |
| Always rough, gloss has no effect | Alpha channel lost entirely (exported as 24-bit RGB) |
| Ripple artefacts in the sim | Normal map green channel flipped (OpenGL vs DirectX convention) |
| Hairline seams along UV borders | Bake margins too small, or UDIM borders not covered |
| Textures scrambled after switching aircraft | One OBJ carries exactly one texture set; split files per texture |

## Notes

- OBJ8 record structure, winding order and texture path rules are out of scope here; see the
  [X-Plane developer documentation](https://developer.x-plane.com/docs/specs/).
- Judge the result in the sim, not the Blender viewport. Cycles/Eevee metal response and X-Plane's F0
  clamping differ, most visibly for intermediate metals.

## Sources

- [The X-Plane 12 Material Model](https://developer.x-plane.com/article/the-x-plane-12-material-model/) — channel layout, F0 / metalness rules
- [Make PBR](https://forums.x-plane.org/files/file/87169-make-pbr/) — author description and public reports
- [The Better Baker - PBR Baker](https://extensions.blender.org/add-ons/thebetterbaker/) — capabilities and release notes
- [XPlane2Blender documentation · Normal Metalness](https://xp2b-docs.gitbook.io/xplane2blender-docs/index-4/35_material_settings) — exporter setting and OBJ directive behaviour
