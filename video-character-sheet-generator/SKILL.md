---
name: video-character-sheet-generator
description: "Create one eight-angle full-body character reference sheet for AI video generation from a supplied image or character description."
---

# Video Character Sheet Generator

Create a single visual reference image that helps AI video models preserve one character's identity and design across shots. Apply this skill when the user requests a video character sheet, turnaround sheet, or multi-view character reference.

## Inputs and visual authority

Use the character reference image or written description supplied by the user. Follow any explicit corrections and the requested rendering style.

- If the user supplies an image and no style change, preserve the image's visual style.
- If the user supplies only a description, follow style preferences in the current context. If none are given, choose one restrained, consistent concept-art style and use it across all eight views.
- Treat visible character details and explicit user instructions as fixed. Infer unseen surfaces only as needed to make a coherent full-body design; keep those inferences conservative.
- Preserve left-right asymmetry from the character's own perspective. Do not mirror the design to create alternate views.
- Do not add or redesign clothing, accessories, weapons, markings, or body features without a basis in the reference or description. Omit unspecified props.

If a requested detail is missing but does not prevent a coherent sheet, make a conservative inference and proceed. Ask a concise question only when an unresolved ambiguity would materially change the character identity.

## Required composition

Generate exactly one image with eight full-body views of the same character in a 4-column by 2-row grid:

| Cell order | View |
| --- | --- |
| Row 1, column 1 | Front, 0° |
| Row 1, column 2 | Left-front three-quarter, 45° |
| Row 1, column 3 | Left profile, 90° |
| Row 1, column 4 | Left-rear three-quarter, 135° |
| Row 2, column 1 | Back, 180° |
| Row 2, column 2 | Right-rear three-quarter, 225° |
| Row 2, column 3 | Right profile, 270° |
| Row 2, column 4 | Right-front three-quarter, 315° |

Angles describe the character's rotation around a vertical axis. Left and right are from the character's own perspective. Keep the order exact and do not duplicate or omit a view.

## Character and camera consistency

- Show the complete character from head to footwear in every cell.
- Keep facial identity, age, skin tone, anatomy, proportions, body shape, hairstyle, clothing, footwear, accessories, and any weapons identical across views.
- Maintain exact placement and handedness of asymmetric features, including scars, patches, jewelry, straps, pockets, and weapon carry.
- Use the same natural, neutral standing pose in every cell. Keep the arms slightly away from the torso so they do not hide the silhouette.
- Rotate around the character's vertical axis; do not change the pose between views.
- Use an orthographic or near-orthographic camera. Keep camera height, distance, framing, and scale consistent across all cells.
- Align each row to the same character height and foot baseline. Use equally sized cells and even spacing; prevent overlap and minimize unused space.

## Background and lighting

Use a uniform neutral-gray background and soft, even diffuse lighting. Keep light direction and color temperature consistent in every cell. Avoid hard shadows, rim light, reflections, atmospheric effects, and environmental props.

## Exclusions

Do not add face close-ups, expression sheets, body-part close-ups, color palettes, costume or prop breakdowns, action poses, measurement marks, labels, angle numbers, borders, dividers, titles, captions, logos, watermarks, decorative backgrounds, or alternate character designs.

## Generation and delivery

Use the available image-generation tool to produce the sheet as one image. Include the supplied reference image when one is provided, following the image tool's instructions for local files or conversation images.

Use a 16:9 canvas and the largest supported resolution, aiming for at least 3840 × 2160 when available. The intended deliverable is the image itself, not a written design document. Return the generated image and keep any accompanying note brief.

For requests covering multiple characters, create one separate eight-view sheet per character so identities remain unambiguous.

## Final visual check

Before delivering, inspect the generated image and check:

- There are exactly eight views in the specified order.
- Every view shows the same character from head to toe.
- Character size, proportions, pose, camera, and foot alignment are consistent.
- Clothing and accessories retain their correct shape, color, and left-right placement.
- No view is cropped, overlapped, duplicated, or replaced by a close-up.
- No excluded text, borders, props, or effects have appeared.

If a generation limitation prevents an exact requirement, deliver the closest coherent sheet and state the specific limitation briefly.
