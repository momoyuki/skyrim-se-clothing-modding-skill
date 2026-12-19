---
name: skyrim-se-clothing-modding
description: Guide for converting Blender meshes or VRChat/VRM assets into Skyrim SE clothing and armor mods. Use when the user wants to create or convert outfits, armor pieces, underwear, shoes, stockings, headgear for Skyrim Special Edition, support body types 3BA CBBE 3BBB, BHUNP, UBE, split into armor slots, add FSMP or HDT-SMP physics, or set up BodySlide projects and partitions.
---

# Skyrim SE Clothing & Armor Modding

Help the user convert meshes from Blender or VRChat into properly fitted, multi-piece, physics-enabled clothing/armor for Skyrim Special Edition. Focus on practical step-by-step guidance, common pitfalls, and body-specific references (3BA, BHUNP, UBE).

This skill does **not** run Blender, Outfit Studio, or NifSkope. Guide the user to perform the steps on their own machine and analyze screenshots, error messages, or descriptions they provide.

## Required Tools (tell the user these first)

- Blender 3.6+ or 4.x
- PyNifly or blender_niftools_addon (for NIF import/export)
- BodySlide and Outfit Studio (latest)
- NifSkope
- Faster HDT-SMP (FSMP) + XPMSSE skeleton
- Target body mod with BodySlide references:
  - CBBE 3BA (3BBB)
  - BHUNP
  - UBE 2.0
- Creation Kit or xEdit (for final ESP)
- Optional: Schaken HDT Tool, Outfit Converter tools

## High-Level Workflow

1. Prepare / clean source mesh in Blender (or extract from VRC/VRM)
2. Fit and weight to target Skyrim body reference
3. Export suitable format (OBJ preferred for Outfit Studio, or NIF via PyNifly)
4. Create BodySlide project in Outfit Studio using correct reference body
5. Copy bone weights, conform, set partitions (armor slots), split pieces if needed
6. Add FSMP / HDT-SMP physics bones and weights
7. Save project, build in BodySlide (with morphs)
8. Create Armor Addon + Armor records in Creation Kit / xEdit
9. Test in-game and iterate

## Body Reference Selection

Recommend the correct reference based on user preference:

- **3BA (CBBE 3BBB)**: Most popular. Use "CBBE 3BA Uniboob" for majority of outfits. Use non-Uniboob only when precise individual breast control is required.
- **BHUNP**: Use BHUNP 3BBB Advanced or matching version. Conversion references exist (CBBE SE to BHUNP).
- **UBE**: Use UBE SE Uni_All or specific tight-fit references for bras/lingerie. There are dedicated converters (outfit2ube).

Always load the matching body reference first in Outfit Studio before importing the clothing mesh.

## Splitting into Pieces (Armor Slots)

Guide the user to assign correct partitions / biped slots:

- Body / Torso (32)
- Underwear / Panties (often 49 or custom)
- Bra / Chest piece (46 or similar)
- Outer top / Jacket
- Skirt / Pants
- Stockings / Socks
- Shoes / Boots (37)
- Gloves (33)
- Headgear / Circlet / Hair (30/31/42 etc.)

In Outfit Studio use the Partition tab. Multiple shapes can share a project but should be assigned different slots so they can be equipped independently or as a set.

Recommend keeping related pieces in one BodySlide project for easier management.

## FSMP / HDT-SMP Physics

Core method (Outfit Studio):

1. Load an existing good SMP-enabled mesh that is similar in style (skirt, cape, dress, loose cloth) as reference.
2. Set that shape as Reference.
3. Select the custom physics bones.
4. On the target clothing shape → Copy Selected Weights (or Copy Bone Weights).
5. Adjust weights if needed (especially transition areas).
6. Export / save. XML physics config is usually handled by the body mod or separate SMP XML files.

For clothing that needs custom physics bones (long skirts, capes, loose sleeves):

- Create or copy bones in the skeleton hierarchy.
- Weight paint carefully so fixed parts stay on body bones and free parts use physics bones.
- Provide collision with body, thighs, ground as appropriate.

Warn about performance: too many physics bones or high iteration counts hurt FPS. Recommend testing with FSMP Performance preset.

## From VRChat / VRM Sources

1. Extract mesh + armature from Unity / VRM (use VRM tools or Blender VRM importer).
2. Clean up: remove VRC-specific components, fix scale (Skyrim is cm-based, check 0.01 or 1.0 scale carefully), apply transforms.
3. Rename bones to match Skyrim / XPMSSE naming where possible, or prepare for weight transfer.
4. Fit to a Skyrim body reference mesh in Blender (import 3BA/BHUNP/UBE body as guide).
5. Export clean mesh (OBJ or NIF) then continue in Outfit Studio.

Note: Full automatic VRM → Skyrim follower tools exist (e.g. VRM2Skyrim) but for pure clothing pieces the manual path above is more controllable.

## Blender Preparation Checklist

- Apply all transforms (Ctrl+A)
- Correct scale and orientation (Y-forward or match NIF exporter settings)
- Origin at proper place
- Remove unnecessary vertex groups / shape keys before final export if not needed
- Ensure normals are correct (recalculate outside)
- For tight clothing: slightly shrink or use shrinkwrap carefully against body reference
- Export as OBJ (most reliable for Outfit Studio) or use PyNifly for direct NIF

## Common Problems & Fixes

- **Clipping**: Re-conform in Outfit Studio, adjust weights, or use zap sliders / mask in BodySlide. For dynamic clipping consider extra tools.
- **Invisible mesh**: Check partitions, shader flags, texture paths, and that the Armor Addon points to the correct mesh path.
- **Physics exploding / flying**: Bad weights on physics bones, missing collision, or XML stiffness too low. Copy from a working similar mesh.
- **Wrong body shape**: Used incorrect reference or forgot to Set Base Shape after conversion slider.
- **Seams / gaps between pieces**: Ensure consistent weight painting across shared edges and matching body morphs.

## When Helping the User

- Ask which body type they target (3BA / BHUNP / UBE) and whether they need physics.
- Ask if the source is pure Blender mesh, existing Skyrim outfit, or VRChat/VRM.
- Request screenshots of Outfit Studio (Meshes tab, Bones, Partitions) when diagnosing.
- Provide exact menu paths and button names.
- Suggest incremental testing (build one piece, test in-game, then add physics).
- For complex multi-piece sets, recommend naming convention and folder structure under ShapeData and Meshes.

## Output Expectations

When the user finishes a piece, help them verify:

- BodySlide project saves correctly
- Built NIF appears in the right mesh path
- Armor records use correct slots and models
- Physics works without major clipping or performance hit

Keep instructions concrete and sequential. Prefer checklists over long paragraphs.
