---
name: image-prompt-director
description: >-
  Interactive image prompt engineering and generation workflow. ALWAYS asks structured
  multiple-choice questions (composition, camera angle, camera and lens, lighting,
  weather/time, color grading, pose, expression, style, environment, and aspect ratio)
  before assembling an optimized image prompt or generating an image (for Nano Banana /
  image-generator, Google Flow, Midjourney, ChatGPT Image, Flux, or 4K restoration JSON).
  Use whenever the user wants to generate images or build detailed visual prompts.
---

# Image Prompt Director

Guide the user through an **interactive, question-driven workflow** to craft studio-grade image prompts—and optionally generate the image directly—with precise control over framing, camera angles, cameras/lenses, composition, lighting, color grading, poses, expressions, costumes, environments, materials, and styles.

## Mandatory Interactive Rule

**ALWAYS use `ask_question` to interview the user before writing the final prompt or generating the image**, unless the user explicitly says to skip questions and generate immediately.

- Keep each `ask_question` call concise (3–4 focused questions per round, max 2 rounds so it stays fast and effortless).
- Put the best-fitting `(Recommended)` option first based on the user's subject.
- Let the user pick freely (they can always type a custom answer via "Other").

## Workflow

### Step 1: Understand the Core Subject & Load Relevant References
Read what the user wants to create (character, portrait, product, logo effect, mockup, architecture, food, editorial cover, animation, etc.) and load only the matching reference file(s) from `references/` to pull authentic technical terms:
- **Camera, Lenses, Angles, Movements, Composition, Lighting, Weather & Color Grading:**
  [camera-lighting-framing.md](./references/camera-lighting-framing.md)
- **Poses, Actions, Emotions, Costumes, Environments, Culture, Animation & Photography Types:**
  [subjects-scenes-styles.md](./references/subjects-scenes-styles.md)
- **Products, Materials/Textures, Mockups, Architecture, Food & 4K Upscale/Restoration JSON:**
  [products-mockups-arch-food.md](./references/products-mockups-arch-food.md)
- **45 Ready-to-Use Visual Prompt Templates (Editorial, Logos, 3D Icons, Campaigns, Photography):**
  [prompt-templates.md](./references/prompt-templates.md)

### Step 2: Interview the User with `ask_question`

#### Round 1 — Core Visual Direction (always ask, tailored to the user's subject)
Ask 4 multiple-choice questions via `ask_question`:
1. **Enquadramento & Ângulo de Câmera** (e.g., `Close-up + Eye Level`, `Medium Shot + Low Angle`, `Full Body + Wide Angle`, `Top Down Shot / Aerial`).
2. **Composição & Câmera/Lente** (e.g., `Rule of Thirds · Hasselblad X1D · 85mm lens`, `Symmetry · Arri Alexa · 35mm lens`, `Negative Space · Editorial Studio · 100mm lens`, `Fill the Frame · Macro Lens`).
3. **Iluminação, Clima/Tempo & Color Grading** (e.g., `Golden Hour + Warm Tone`, `Rembrandt Light + Low Key + Muted`, `Neon Light + Blue Hour + Vibrant`, `Diffused Studio + High Key + Clean`).
4. **Proporção & Destino / Modo de Personagem** (e.g., `16:9 (Horizontal) — Google Flow (personagem da caixa de anexos, sem descrição física fixa)`, `9:16 (Vertical) — Google Flow (personagem da caixa de anexos, sem descrição física fixa)`, `16:9 (Horizontal) — Gerar imagem agora (Nano Banana)`, `1:1 (Quadrado) — Só entregar o prompt completo`).

#### Round 2 — Scene & Subject Refinements (ask when relevant, e.g., characters, products, architecture, animation)
If the subject benefits from finer direction (and the user didn't already specify it), ask 2–3 quick questions via `ask_question`:
- **For Characters / Portraits:** Pose & Orientação (`Side Profile`, `Three Quarter Shot`, `Front`, `Over Shoulder`), Emoção/Expressão (`Confident / Strong`, `Happy`, `Suspenseful`, `Hopeful`), Figurino/Estilo (`Quiet Luxury`, `Streetwear`, `Minimalist`, `Cyberpunk`, `Editorial`) e Ambiente/Cenário.
- **For Products / Mockups:** Cenário/Decoração (`Neutral Background`, `Stones Decoration`, `Flowers/Leaves Decoration`, `Marble Table`), Material/Textura (`Glossy`, `Matte`, `Brushed`, `Frosted`, `Velvet`, `Metallic`), ou Tipo de Mockup (`Smartphone`, `Billboard`, `Tote Bag`, `Poster`).
- **For Animation / Stylized Art:** Estilo exato (`3D Cinematic Stylized Animation`, `3D Pixar-like`, `2D Hand-Drawn Manga Style`, `Stop-Motion Animation`, `3D Isometric Diorama`, `Editorial Illustration`).
- **For Architecture / Food:** Estilo arquitetônico / arquiteto de referência, ou enquadramento/textura gastronômica.

### Step 3: Assemble the Prompt (12-Slot Formula & Syntax Rules)

Combine the user's chosen parameters in English (best fidelity across Nano Banana, Google Flow, Midjourney, and Flux), using this order:

```text
[SHOT TYPE] + [CAMERA ANGLE] + [SUBJECT & DETAILS] + [ACTION & MOVEMENT] +
[EMOTION & EXPRESSION] + [POSE & ORIENTATION] + [COSTUME & STYLE] + [ENVIRONMENT & SCENERY] +
[WEATHER & TIME] + [LIGHTING] + [COMPOSITION] + [COLOR GRADING] + [CAMERA & LENS] +
[TEXTURE FIDELITY & ASPECT RATIO]
```

#### Exact Syntax Patterns ("Escreva no Prompt")
| Parameter | Syntax Pattern | Example |
| :--- | :--- | :--- |
| Weather | `TERMO + WEATHER` | `sunny weather`, `rainy weather` |
| Time of day | `IN A + TERMO` | `in a golden hour`, `in a blue hour` |
| Lighting | `TERMO + LIGHT` | `top light`, `rembrandt light`, `neon light` |
| Camera | `CAMERA + TERMO` | `camera Hasselblad X1D`, `camera Arri Alexa` |
| Lens | `TERMO + LENS` | `35mm lens`, `85mm lens`, `100mm lens` |
| Composition | `TERMO + COMPOSITION` | `rule of thirds composition`, `symmetry composition` |
| Color Grading | `TERMO + COLOR GRADING` / `TONES` | `neon color grading`, `warm tones`, `muted tones` |
| Costume / Style | `TERMO + STYLE` / `OUTFIT` | `quiet luxury outfit`, `cyberpunk style` |
| Photo Type | `TERMO + PHOTOGRAPHY` | `product photography`, `editorial photography` |
| Background | `TERMO + LANDSCAPE` / `BACKGROUND` | `vast desert landscape`, `neutral background` |
| Mockup | `MOCKUP EMPTY BLANK + TERMO` | `mockup empty, blank poster in a classroom` |

#### Practical Quality Rules
- **Skin & surface realism:** For photorealistic portraits/products, include explicit texture cues (`natural skin texture, pores, subtle frizz, raw photo aesthetic`).
- **Anti-AI Perfection & True Observer Spontaneity (CRITICAL):** Avoid both the "stock-photo AI look" and the "fake candid editorial" look (where the subject looks like a model pretending to be spontaneous for a photographer standing right in front of them):
  - **No default AI smiles & no commercial staging:** Avoid buzzwords like `editorial lifestyle photography` when aiming for real candids. Use unposed, genuinely unaware expressions (absorbed, distracted, mid-blink, resting face, squinting, looking off-camera).
  - **Observer distance & physically matched telephoto lenses:** For true spontaneity, always match the focal length to a **humanly real physical distance** between photographer and subject:
    - *Another building far away (300–400m):* `400mm–600mm super-telephoto lens` with heavy optical compression, subtle atmospheric distance haze between buildings, and slight handheld telephoto softness.
    - *Subject indoors / photographer outdoors across the sidewalk or street (15–30m):* `135mm–200mm telephoto lens` shooting through street window glass with natural exterior reflections and subtle glass smudges.
    - *Inside a café, bistro, or hall from a distant or elevated table:* `100mm–135mm telephoto lens` with subtle foreground framing and a passerby brushing past the corner/edge of the frame in natural motion blur (fleeting reflex of real movement, never staged).
  - **Real-world micro-imperfections:** Always weave subtle, authentic human and environmental messiness into the scene so nothing looks 100% aligned or staged (e.g., an off-kilter cup near the table edge with a coffee ring stain, a crumpled napkin, a tangled laptop charger cable, a slightly crooked chair, wrinkled fabric or uneven shirt collar, smudges on glass, stray hairs/flyaways, or a background server with a few strands of hair escaping a loose cap/bun).
- **Break rigid symmetry:** Suggest `off-center shot`, `pan`, or `Rule of Thirds` when the user wants more organic framing.
- **Google Flow Attachment-Driven Mode (Zero Hardcoded Character Traits):** When the user is ambientating a character attached in Google Flow's attachment box (or wants reusable prompts for any attached character):
  - **Strip ALL hardcoded physical traits** (never write gender, age, beard, glasses, hair color/style, skin tone, or gendered pronouns like he/she unless explicitly requested).
  - Open the prompt directly referencing the attachment box: `Use the exact person from the attached reference image in the attachment box as the main subject, preserving 100% of their exact facial features, hair, and physical appearance unchanged.`
  - Refer to them neutrally as `the subject` or `the person` throughout the prompt, focusing 100% of the text on **unposed spontaneity, realistic observer distance & telephoto lens physics, rich environment, micro-imperfections, lighting, and color grading** so any attached character drops into the scene seamlessly without trait conflicts.
- **Natural background people (scene realism):** Whenever the setting is a public or social environment (café, street, office/studio, gallery, lobby, rooftop, restaurant), explicitly describe subtle, candid background people softly out of focus (`softly blurred background patrons/pedestrians/colleagues in natural unposed motion, never competing with the main subject`) so the scene feels alive and authentic rather than artificially empty. Keep private settings (home balcony, solo kitchen, home studio) free of unnecessary extras unless requested.
- **Close-up to wide workflow:** Start with a tight `Close-up` to lock facial/material details, then expand with `zoom out` or `pan` for wider scenes.

### Step 4: Deliver Prompt & Generate Image (If Requested)
1. Show a compact summary table of the selected visual parameters (Angle, Composition, Camera/Lens, Lighting, Color Grading, Aspect Ratio) followed by the **final prompt** in a clean code block ready to copy.
2. If the user chose to **generate the image now**, invoke the `image-generator` subagent (Nano Banana) with the crafted prompt and any reference image path, then present the generated image path.
3. Offer quick next variations via short options (e.g., change angle, switch lighting, ambientate the same character in a new scene, or apply 4K restoration JSON).
