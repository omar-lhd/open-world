# Visual Direction

**Status:** Provisional direction pending an approved art target and vertical-slice review.

## North star: balanced stylized realism

The desired result is not a blocky or toy-like game, and not a blind attempt to reproduce the rendering cost of GTA V. Aim for a cohesive, believable, polished world whose detail is selected intentionally.

The visual quality should come from the combination of:
- Strong composition and silhouettes.
- Well-authored materials and consistent lighting.
- Believable proportions and environmental storytelling.
- High-quality hero assets where the player can inspect them.
- Detail density focused around the player and mission locations.
- Atmospheric depth and good color direction.
- Consistent character style and animation quality.

## Quality tiers

The eventual settings menu may expose Low / Medium / High / Custom presets, but each control must map to tested settings. Presets should reduce expensive effects or distance first, while retaining important character silhouettes, readable materials, and mission-critical visual information.

Candidate scalable settings:
- Resolution and render scale.
- Texture resolution / filtering.
- Shadow map quality and distance.
- View distance and object density.
- Foliage density.
- Reflection and ambient effects.
- Anti-aliasing.
- Post-processing.
- Level of detail and impostors where appropriate.

## Asset guidelines

- Use modular environment kits and reusable props.
- Keep high-detail hero assets for close inspection.
- Use LODs and sensible collision meshes.
- Avoid unique high-resolution textures for every small object.
- Use trim sheets, atlases, material reuse, and texture compression when they preserve the intended look.
- Avoid unnecessarily dense geometry on distant or hidden objects.
- Keep PC and Android variants visually consistent, even when quality settings differ.

## Review requirement

Visual direction is not approved by a technology demo alone. The owner must review screenshots/video from the vertical slice on representative PC hardware and Android hardware before art production scales up.
