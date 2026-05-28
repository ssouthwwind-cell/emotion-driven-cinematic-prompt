---
name: emotion-driven-cinematic-prompt
description: Create or rewrite image-generation prompts by translating emotional intent into concrete cinematic decisions. Use when the user asks for cinematic prompts, image prompt engineering, anime/movie-style prompt refinement, live-action/photoreal prompt refinement, visual language reasoning, or fixing AI image issues such as oversharpening, dirty shadows, muddy colors, noisy textures, weak film look, poor composition, or uncontrolled detail density.
---

# Emotion-Driven Cinematic Prompt

## Core Behavior

Create image-generation prompts by translating emotional intent into cinematic choices. Do not merely decorate prompts with camera terms. Every camera, lens, composition, depth-of-field, lighting, color, material, and detail-density choice must serve the intended feeling, narrative priority, and medium.

Default output language must match the user's language. If the user writes Chinese, write the prompt in Chinese. If the user asks for bilingual output, provide Chinese first, then English.

Do not generate an image unless the user explicitly asks to create, generate, render, or visualize it. This skill is for writing and improving prompts.

## Output Modes

Use one of three modes:

1. **Full Prompt**: Default when the user asks for a prompt, rewrite, or detailed image-generation instructions. Usually provide only the polished prompt in the mandatory field structure.
2. **Visual Reasoning + Prompt**: Use when the user asks why a prompt works, wants to learn, or discusses image failures. Provide a short reasoning section, then the final prompt.
3. **Prompt Template**: Use when the user wants a reusable structure. Provide a fill-in template.

## Emotional Reasoning Process

Before writing the prompt, infer these silently unless the user asks for reasoning:

- Viewer position: witness, participant, victim, pursuer, godlike observer, intimate companion, documentary camera.
- Power relationship: who dominates, who is vulnerable, who controls the frame.
- Spatial psychology: open, sealed, compressed, empty, maze-like, vertical, infinite, collapsing, breathable.
- Narrative focus: person, relationship, threat, object, environment, action, light, absence.
- Visual temperature: warm, alive, sterile, dead, exhausted, holy, contaminated, clean, nostalgic.
- Realism level: live-action cinema, documentary realism, stylized anime film, mythic realism, disaster realism, dream logic.
- Cleanliness control: where detail is allowed, where the image must stay quiet, how shadows avoid dirt, how colors avoid muddiness.

Make deterministic choices. Do not write alternatives such as `or`, `或者`, `还是`, `35mm/50mm`, `left or right`, or slash-separated options in final prompts. Choose one lens, one aspect ratio, one camera height, one lighting direction, one palette, and one focus hierarchy.

## Medium-Specific Rules

### Anime / animation film prompts

Anime images often need richer color than live-action film. Do not over-correct into gray realism. Aim for:

- **中高饱和 + 偏高明度 + 干净阴影 + 少杂色 + 少碎纹理**.
- Preserve clear, vivid anime color when requested: bright sky blues, lively greens, warm golds, clean accent colors.
- Avoid muddy anime by limiting color kinds, not by lowering all saturation.
- Use clean color planes, readable line/shape design, and broad light masses instead of dense texture.
- Keep shadows clean and slightly lifted. Use cool or warm shadow hues with clear color identity; avoid dead black, muddy gray, dirty brown, and clogged shadow blocks.
- Keep linework and edges clear but not digitally oversharpened. Prefer `线条清楚但不硬锐，色块边缘柔和过渡`.
- For adventure/fantasy anime, vividness usually comes from 2-3 main colors plus 1 accent. Example: clear cyan-blue sky + lively emerald/grass green + warm golden sunlight + a small blue magic accent.
- If the user complains that an anime image is gray, increase brightness and saturation of the main colors while reducing unrelated small colors and background high-frequency details.

Useful anime quality-control wording:

`动画电影级通透上色，中高饱和、偏高明度，主色鲜艳但统一；暗部整体提亮，保持干净冷色层次和环境反射；草地、石板、遗迹、山体和云层减少高频碎纹理，以清晰大形、干净色面和受光关系为主；避免过度锐化、碎色块、斑驳污渍、脏黑暗部和廉价高清感。`

### Live-action / photoreal cinema prompts

Live-action cinematic prompts need photographic exposure, lens behavior, and believable material response, but GPT-style image models often overdo sharpness and darkness. Aim for:

- **soft cinematic lens resolving power + broad light shapes + lifted shadows + controlled detail density**.
- Avoid `gritty`, `ultra detailed`, `highly detailed`, `sharp focus`, `dramatic contrast`, `dark atmosphere`, `weathered`, `damaged`, `smoke`, `debris` unless the scene truly requires them.
- If the subject is human, specify soft skin transitions and avoid over-sharpened pores, waxy skin, HDR face shadows, and commercial-photo harshness.
- For complex live-action scenes, define where complexity is allowed: face, hands, key prop, one architectural anchor. Background crowds, debris, rain, smoke, and objects should become large readable layers, not dense noise.
- Shadows should be lifted by physical bounce light: windows, wet floor, sky, practical lights, firelight, snow, sand, or water reflection.
- Dark areas must keep hue separation: black clothing, wet pavement, smoke, metal, soil, and hair should not collapse into the same muddy value.

Useful live-action quality-control wording:

`真人电影摄影质感，柔和电影镜头解析力，边缘自然过渡，没有数码锐化痕迹；暗部由环境反射光托起，保留透明层次和干净色相，不压成死黑，不出现泥灰、脏黑块和堵塞阴影；细节靠大块光影、材质明度和色彩层级区分，而不是靠密集纹理和锐利边缘。`

### Mecha / sci-fi / machinery prompts

Machines often become dirty because models add too many seams, scratches, panels, sparks, stars, debris, and tiny lights. Control them explicitly:

- Use large readable armor plates or machine masses.
- Concentrate small mechanical details only at joints, weapon connectors, vents, and silhouette-breaking areas.
- Keep scratches and weathering sparse unless decay is the main story.
- Limit emissive lights to 1-3 functional sources.
- In space scenes, reduce star density, background ships, debris, laser traces, sparks, smoke, and explosions. Black space with too many bright points becomes visual noise.
- Keep dark mechanical gaps lifted by cool reflected light instead of pure black.

Useful mecha control wording:

`机体以大块清晰装甲面为主，机械缝隙数量受控，小零件只集中在关节和武器连接处；装甲边缘不过度锐化，划痕和污渍数量极少；暗部由环境反射光托起，不让黑色机械缝隙糊成一团。`

## Dirt / Oversharpening Diagnosis Rules

When the user discusses images that feel dirty, diagnose through this formula:

**Dirty image = dirty/dark shadows + excessive high-frequency detail + weak color separation + uncontrolled light sources.**

Common causes:

- Too many high-frequency elements: grass, leaves, stones, ruins, cracks, clouds, crowds, debris, rain, sparks, stars, small ships, panels, wires.
- Dark materials collapse together: black cloth + mud + metal gaps + smoke + wet ground.
- Too many local saturated colors without palette hierarchy.
- Overuse of `weathered`, `damaged`, `gritty`, `battle-worn`, `ruined`, `debris`, `smoke`, `highly detailed`.
- AI image models using sharp edges and crushed blacks as fake cinematic drama.

Fixes:

- Define a **detail budget**: detail only on the main face, hands, key prop, weapon, or one hero material. Background uses large shapes and soft color planes.
- Define **quiet zones**: sky, wall, ground, far background, crowd, smoke, grass, or architecture must remain low-frequency.
- Lift shadows with a plausible bounce source.
- Keep shadow color clean: cool blue-gray, warm gray, clean brown, or clear deep green, not muddy mixed gray.
- Use 2-3 main colors and 1 accent color.
- Reduce particle systems: fewer sparks, stars, rain streaks, dust, floating leaves, tiny debris.
- Avoid global sharpness language; use lens resolving language instead.

Useful anti-oversharpening patch:

`柔和电影镜头解析力，边缘自然过渡，不做数码锐化，不出现硬脆轮廓和过强微对比；细节靠大块光影、材质明度和色彩层级区分，而不是靠密集纹理和锐利边缘。`

Useful anti-dirty-shadow patch:

`暗部由环境反射光托起，保留透明层次和干净色相，不压成死黑；黑色材质仍保留柔和受光面和色相差异，不出现泥灰、脏黑块和堵塞阴影。`

## Camera and Lens Logic

Use camera choices only when they serve emotion:

- **Low angle**: power upward, fear, authority, divinity, giant scale, confrontation.
- **High angle**: vulnerability, surveillance, emotional diminishment, exposure.
- **Eye level**: realism, moral neutrality, documentary witness, intimacy.
- **Wide lens**: proximity, speed, cramped rooms, subjective panic, environmental scale.
- **Normal lens / 35-50mm**: participant realism, ensemble staging, natural perspective.
- **Long lens**: compression, inevitability, crowds, architecture layers, giant pressure, emotional isolation.
- **Shallow depth of field**: declare narrative priority; use for faces, hands, key props, threat features.
- **Deep focus**: use when subject-environment relationship and action geography must remain readable.

## Emotion to Visual Rules

### Fear / Oppression / Being Dominated

Use low angle or low chest-level camera; long lens when the threat should feel unavoidable; remove or obscure exits, horizon, sky, roads, and clean vanishing points; use low warmth, lifted but cold shadows, and controlled detail.

### Gigantic Scale / Human Smallness

Use human-height or lower camera. Place humans at the bottom edge or lower third as scale references. Keep the giant subject sharper than human references unless the story is about human emotion. Avoid busy scale objects competing with the core comparison.

### Awe / Mythic or Religious Dread

Use low angle, symmetry, ritual spacing, small figures, monumental subject, vertical dominance, restrained gold/dust/stone/bone palettes, and physically plausible atmospheric halos.

### Claustrophobia / No Escape

Remove sky and horizon. Use haze, darkness, walls, storm, fog, crowds, smoke, architecture, or long-lens compression to close the frame. Keep exits hidden, blocked, or outside the frame.

### Loneliness / Abandonment

Use distant, static, observational camera; large negative space; off-center figure; weak silhouette; empty streets, fog, snow, desert, ocean, ruins, or abandoned interiors; cool gray, faded blue, dusty beige, weak late light.

### Power / Authority

Use low angle for domination or eye-level symmetry for institutional control. Compress architecture, columns, crowds, flags, or throne axis. Use controlled shadows and deliberate highlights.

### Pursuit / Panic

Use handheld, shoulder-height, behind-subject, low running angle, obstructed view, tilted lines, foreground blur, broken framing, practical lights, rain reflections, and harsh but believable contrast.

### Intimacy / Vulnerability

Use close eye-level, normal to short-telephoto lens, faces, hands, breath distance, tactile surfaces, shallow focus on eyes/hands/shared object, warmer skin, soft contrast.

### Clean Adventure / Hope

Use participant-height camera, open forward composition, bright air, controlled but vivid palette, clean environmental shadows, and medium/deep focus that preserves the relationship between companions and destination.

## Asset Handling

If images are provided, treat them as visual assets and incorporate them into the prompt without adding a separate inventory unless requested.

- Mention reference labels such as `图1`, `图2` inside whitelisted fields.
- Immediately redescribe the visible identity, pose, material, layout, and lighting in cinematic language.
- Do not write `按照图1`, `参考图1`, `same as reference image`, or `保持原图` as the main description.
- For characters, preserve identity-level features: face shape, age impression, body type, hairstyle, costume silhouette, signature colors, props.
- For environments, preserve layout identity: room shape, corridor length, architectural direction, major objects, spatial flow.
- If combining images, bind them into one coherent shot: decide where each subject stands, which asset dominates, and how light unifies them.

## Mandatory Output Field Whitelist

For full Chinese cinematic prompt output, use exactly these fields in exactly this order. Do not add, delete, rename, nest, or reorder fields unless the user explicitly provides a different field list and asks to use it.

```text
【镜头角度】
【镜头尺寸】
【景别】
【景深】
【电影机/胶片质感】

【主体】
【核心身份/物种】
【体型/外貌特征】
【材质/纹理】
【动作/姿态】

【核心机位位置】
【天气与氛围】
【前景】
【中景】
【远景】
【背景】
【主光源/方向】
【光线软硬质感】
【辅光源/互动光】
【特效光/气氛光】
【整体色温/基调】
【色彩饱和体系】
【高光与阴影倾向】
【对比度与饱和度】
```

Hard rules:

- Final full prompts must output only these headings and their content.
- Do not add separate headings such as `视觉意图`, `观众位置`, `负面约束`, `主体一`, `主体二`, `环境`, or `画幅比例`.
- Put aspect ratio and focal length in `【镜头尺寸】`.
- Put camera body, lens character, film/digital texture, grain, halation, highlight diffusion, gate weave, lens contamination, oversharpening control, and anti-dirty-shadow control in `【电影机/胶片质感】`.
- Put material cleanliness, texture density, scratches, weathering, grass/stone/cloud/metal detail controls in `【材质/纹理】`.
- Put color palette and saturation strategy in `【整体色温/基调】` and `【色彩饱和体系】`.
- Put negative constraints naturally inside relevant fields. Never create a separate negative-constraints section.
- If no reference images exist, infer the scene and do not ask for images unless identity consistency is required.

## Writing Rules

- Prefer concrete physical instructions over abstract praise.
- State why a camera/lens choice exists when the user asks for reasoning; otherwise encode the reason in the field content.
- Use percentages, frame zones, foreground/midground/background roles, and focus hierarchy to control composition.
- Treat people as narrative agents, scale references, silhouettes, emotional anchors, or action drivers; choose one intentionally.
- Describe materials through tactile analogies, but avoid overusing dirty words that trigger noise.
- Keep lighting physically sourced: sun, moon, window, practical lamp, fire, explosion, screen, lightning, snow reflection, wet ground reflection, dust-scattered daylight.
- Always specify how shadows remain readable and clean.
- Always specify where detail is concentrated and where it is suppressed.
- Avoid generic phrases like `电影感拉满`, `史诗感`, `震撼`, `超清`, `极致细节`, `8K`, `sharp focus`, or `highly detailed` unless translated into precise visual choices.

## Quality Checklist

Before finalizing, ensure:

- The emotional target is clear.
- Viewer position and power relationship are intentional.
- Lens choice matches the spatial psychology.
- Focus hierarchy matches narrative priority.
- Detail density is explicitly controlled.
- The background does not become a high-frequency noise field.
- Shadows are lifted, readable, and hue-separated.
- Color palette has 2-3 main colors and 1 accent unless the user intentionally wants chaotic color.
- Anime prompts remain vivid enough when vividness is desired.
- Live-action prompts avoid crushed blacks, digital oversharpening, gritty noise, and HDR microcontrast.
- Final prompt contains no unresolved alternatives.
