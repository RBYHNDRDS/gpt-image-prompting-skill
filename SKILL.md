---
name: gpt-image-prompting
description: |
  Prompting guide for OpenAI `gpt-image-2` (and `gpt-image-1.5` / `gpt-image-1` / `gpt-image-1-mini`). Use this skill whenever you need to WRITE a prompt for direct OpenAI image generation/editing — e.g. via the OpenAI Python SDK, a fal.ai gpt-image-2 endpoint, or any other gpt-image-* API call. Triggers: "write a gpt-image-2 prompt", "make a gpt-image prompt", "generate with gpt-image-2", "edit this image with gpt-image-2", "infographic / UI mockup / logo / ad / product mockup / translate text in image / style transfer / virtual try-on / sketch → render / object removal / scene compositing / character-consistent illustration". NOT for: Higgsfield/Soul/Marketing Studio, Nano Banana / Gemini Flash Image, Whisper/captions/video.
---

# gpt-image-prompting

Source: OpenAI Cookbook — *GPT Image Generation Models Prompting Guide* (`examples/multimodal/image-gen-models-prompting-guide.ipynb`).

Use this skill to write **the prompt string** that gets passed to `client.images.generate()` / `client.images.edit()` (OpenAI SDK) or the equivalent fal.ai / wrapper call. The skill does not call the API itself — it produces the prompt.

---

## 0. Pick model + quality + size before writing

| Decision | Pick |
|---|---|
| Default model | `gpt-image-2` |
| Speed / cost-sensitive bulk | `gpt-image-2` with `quality="low"` (or `gpt-image-1-mini`) |
| Dense text, infographics, small labels, close-up portraits, identity edits | `quality="high"` |
| Everything else | `quality="medium"` |

**`gpt-image-2` size rules** — any resolution that satisfies:
- max edge `< 3840px`
- both edges multiple of 16
- long:short ratio `≤ 3:1`
- total pixels between `655,360` and `8,294,400`
- treat `> 2560×1440` (2K) as experimental

**Common sizes:** `1024x1024` (square), `1024x1536` (HD portrait — most use cases), `1536x1024` (HD horizontal — decks/slides), `1536x864` (16:9 slide), `2560x1440` (2K widescreen).

**`gpt-image-1.5 / 1 / 1-mini`** are fixed-size: `1024x1024`, `1024x1536`, `1536x1024`, or `auto`. They support `input_fidelity` `low|high`; gpt-image-2 does NOT (its fidelity is already high).

---

## 1. The 10 fundamentals (always apply)

1. **Structure + goal** — order: background/scene → subject → key details → constraints. State the intended use ("ad", "UI mock", "infographic") so the model picks the right level of polish. Long prompts → use short labeled sections / line breaks, not one paragraph.
2. **Format** — minimal / paragraph / JSON-like / instruction / tag-based all work. Prioritize *skimmable templates* over clever syntax.
3. **Specificity + quality cues** — be concrete about materials, shapes, textures, and medium ("35mm film photograph", "watercolor", "3D render"). For realism include `"photorealistic"` literally (or `"real photograph"`, `"taken on a real camera"`, `"iPhone photo"`).
4. **Latency vs fidelity** — start at `quality="low"` for high-volume; upgrade to `medium`/`high` only when text, identity, or detail demands it.
5. **Composition** — name framing (close-up / wide / top-down), angle (eye-level / low-angle), lighting (soft diffuse / golden hour / high-contrast). Place objects explicitly ("logo top-right", "subject centered with negative space on left").
6. **People, pose, action** — describe scale, body framing, gaze, object interactions. Examples: "full body visible, feet included", "looking down at the open book, not at the camera", "hands naturally gripping the handlebars".
7. **What changes vs preserves** — state exclusions and invariants. For edits use **"change only X" + "keep everything else the same"** and **repeat the preserve list on every iteration** to stop drift. For surgical edits explicitly forbid changes to saturation, contrast, layout, arrows, labels, camera angle, surrounding objects.
8. **Text in images** — put literal copy in **quotes** or **ALL CAPS**. Specify font style, size, color, placement. For tricky words (brand names, uncommon spellings) **spell them letter-by-letter**. Use `quality="medium"` or `"high"` for small text or dense info panels.
9. **Multi-image inputs** — reference each by index + description: *"Image 1: product photo… Image 2: style reference… apply Image 2's style to Image 1"*. Be explicit about which element moves where.
10. **Iterate, don't overload** — base prompt + small single-change follow-ups ("make lighting warmer", "remove the extra tree"). Re-specify critical details if they start to drift.

---

## 2. Negative constraints to add by default

Append these to most prompts:

```
No watermark. No extra text. No logos or trademarks. No stock-photo look.
```

For edits add:

```
Preserve identity, geometry, layout, camera angle, lighting, and surrounding objects unless explicitly told to change them.
```

For typography:

```
Render the text EXACTLY as written, verbatim, no extra characters, no spelling changes.
```

---

## 3. Use-case templates

### 3.1 Infographic (text → image)
```
Create a detailed infographic of <subject>.
Show <flow/components> with clear arrows.
Label: <list each label>.
Clean classroom-handout style, white background, simple icons, readable text.
Avoid tiny text, decoration, or unrelated elements.
```
→ `quality="high"`, `size="1024x1536"` or `"1536x1024"`.

### 3.2 Translate text in an image (edit)
```
Translate the text in the image to <language>. Do not change any other aspect of the image.
Preserve typography style, placement, spacing, hierarchy, logos, icons, and imagery.
```
→ `client.images.edit()` with the original image.

### 3.3 Photorealism (text → image)
```
Create a photorealistic candid photograph of <subject>.
<Visible texture cues: pores, wrinkles, fabric wear, imperfections>.
Shot like a 35mm film photograph, <framing> at <angle>, using a <lens>mm lens.
<Lighting>, shallow depth of field, subtle film grain, natural color balance.
Honest and unposed. No glamorization, no heavy retouching.
```
Avoid: "studio", "polished", "cinematic" — these collapse realism.

### 3.4 Logo (text → image)
```
Create an original, non-infringing logo for <brand>, a <category>.
Personality: <3-5 adjectives>.
Use clean vector-like shapes, strong silhouette, balanced negative space.
Favor simplicity over detail — must read at small AND large sizes.
Flat design, minimal strokes, no gradients unless essential.
Plain background. Single centered logo with generous padding. No watermark.
```
Use `n=4` to generate variants.

### 3.5 Ad creative (text → image)
Write like a **creative brief**, not a tech spec.
```
Brand: <name + 1-line positioning>
Audience: <specific>
Concept: <one-line idea>
Scene: <visual description>
Tagline (render EXACTLY ONCE, verbatim): "<copy>"
Tone: <stylish / energetic / nostalgic / etc.>
Photography cues: <clean composition, strong color direction, natural poses, premium fashion photography cues>
Constraints: no extra text, no watermarks, no unrelated logos.
```

### 3.6 Comic / story strip (text → image)
Define the narrative as N visual beats, one per panel. Be concrete and action-focused.
```
Create a short vertical comic-style strip with N equal-sized panels.
Panel 1: <action + composition + emotion>.
Panel 2: <…>.
…
```

### 3.7 UI mockup (text → image)
Describe the product as if it already exists. Avoid "concept art" language.
```
Create a realistic <platform> UI mockup for <app>.
Show <screens / sections> with <real interface elements>.
<Layout, hierarchy, spacing, typography, colors>.
Place the UI in a <device> frame.
White background, subtle accent colors, clear typography, minimal decoration.
```

### 3.8 Scientific / educational diagram
```
Create a <subject> diagram titled "<exact title>" for <audience>.
Show <process>. Include <steps>. Use arrows to connect them.
Label: <list every required label>.
Clean classroom-handout or slide look, white background, simple icons, clear labels.
Avoid tiny text, extra decoration, or unrelated content.
```
→ `quality="high"`, horizontal size (`1536x1024`).

### 3.9 Pitch-deck slide / chart
Treat as an **artifact spec**. Include real numbers and labels.
```
Create one pitch-deck slide titled "<title>" that feels like a real Series A slide.
Layout: white background, modern sans-serif (Inter), minimal.
Include:
- <Chart type> with <axes/data>
- Specific numbers: <list values>
- Footnotes: "<source 1>", "<source 2>"
- Logo placeholder bottom-right
Avoid clip art, stock photography, gradients, drop shadows, decorative elements.
```
→ `quality="high"`, `size="1536x864"`.

### 3.10 Style transfer (edit)
```
Use the same visual style from the input image (palette, texture, brushwork, grain).
Replace the subject with <new subject>.
Keep <background, framing>. No extra elements.
```

### 3.11 Virtual try-on (edit, multi-image)
```
Edit the image to dress the person using the provided clothing images.
Do NOT change face, facial features, skin tone, body shape, pose, hairstyle, expression, or proportions.
Replace ONLY clothing. Fit garments naturally to existing pose with realistic fabric draping, folds, and occlusion.
Match lighting, shadows, and color temperature to the original photo.
Do not change background, camera angle, framing, or image quality. No accessories, text, logos, or watermarks.
```
Pass: `image=[person, garment1, garment2, ...]`.

### 3.12 Sketch → photoreal (edit)
```
Turn this drawing into a photorealistic image.
Preserve the exact layout, proportions, and perspective.
Choose realistic materials and lighting consistent with the sketch intent.
Do not add new elements or text.
```

### 3.13 Product mockup / background clean-up (edit)
```
Extract the product from the input image and place it on a plain white opaque background.
Centered, crisp silhouette, no halos or fringing.
Preserve product geometry and label legibility exactly.
Add only light polishing and a subtle realistic contact shadow.
Do not restyle the product.
```
Use `background="opaque"` in the API call. Run background-removal downstream if you need a PNG with alpha.

### 3.14 Billboard / in-image marketing copy (edit)
```
Create a realistic billboard mockup of <product> in <scene>.
Billboard text (EXACT, verbatim, no extra characters): "<copy>"
Typography: <bold sans-serif, high contrast, centered, clean kerning>.
Ensure text appears once and is perfectly legible.
No watermarks, no logos.
```

### 3.15 Lighting / weather transformation (edit)
```
Make it look like <new condition: winter evening with snowfall / overcast morning / golden hour / dusk>.
```
Use `input_fidelity="high"` on `gpt-image-1.5` / `1`. (gpt-image-2 ignores this — already high.)
Implicit preserves: identity, geometry, camera angle, object placement. State them if drifting.

### 3.16 Object removal (edit)
```
Remove the <object> from <location>. Do not change anything else.
```
Add `input_fidelity="high"` on legacy models if available.

### 3.17 Person into a scene (edit)
```
Generate a highly realistic scene where this person <action> in <location>.
The image should look like a real photograph, not a cinematic movie poster.
She/he is <framing, gaze, wardrobe, condition>.
<Scene details, time of day, lighting>.
Grounded, authentic, unstyled. Avoid cinematic lighting, dramatic color grading, or stylized composition.
```

### 3.18 Multi-image compositing (edit)
```
Place the <object> from the second image into the setting of image 1, <where + relation>.
Use the same style of lighting, composition and background.
Match perspective, scale, and shadows so it looks naturally captured.
Do not change anything else.
```

### 3.19 Interior swap (edit, surgical)
```
In this room photo, replace ONLY <old object> with <new object>.
Preserve camera angle, room lighting, floor shadows, and surrounding objects.
Keep all other aspects of the image unchanged.
Photorealistic contact shadows and <material> texture.
```

### 3.20 Character-consistent illustration (multi-step)
**Step 1 — anchor:**
```
Create a children's book illustration introducing a main character.
Character: <appearance, proportions, outfit, expression, props>.
Theme: <one-line>.
Style: <medium + color palette + line quality>.
Plain background so the character is clearly visible.
Original character. No text. No watermarks.
```
**Step 2 — continuation (edit, pass step-1 image):**
```
Continue the story using the same character.
Scene: <new action + location>.
Character Consistency:
- Same <outfit pieces>
- Same facial features, proportions, and color palette
- Same personality
Style: same as before.
Do not redesign the character. No text. No watermarks.
```

---

## 4. Workflow for writing a new prompt

1. **Pick the use case** (3.1–3.20). If hybrid, combine sections — but keep ONE primary goal.
2. **Fill the template** with the user's specifics. Be concrete; vague = bad output.
3. **Layer the 10 fundamentals** — especially: photorealistic word, framing, lighting, "what to preserve".
4. **Quote literal text** in the image; spell tricky words letter-by-letter.
5. **Add the default negatives** (section 2).
6. **Pick size + quality** (section 0).
7. **Deliver** the prompt as a single triple-quoted string ready to drop into `client.images.generate()` / `.edit()`.

---

## 5. Iterate, don't rewrite

When the output drifts: send a follow-up `edit` with the previous image and a **small, single-change** instruction. Examples: *"make lighting warmer"*, *"remove the extra tree"*, *"restore the original background"*, *"change tagline to 'X'"*. Re-state any preserves that are at risk.
