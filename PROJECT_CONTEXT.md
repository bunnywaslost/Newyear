# Kasturi New Year Website — Project Context

Last updated: 2026-12-30
Repository: https://github.com/bunnywaslost/Newyear
Live preview: https://bunnywaslost.github.io/Newyear/
Main file: `index.html`
Branch: `main`

## Purpose
A personal, interactive New Year universe made for Kasturi. It should feel like a small, dreamlike but recognisable solar system: cinematic, spacious, emotionally meaningful, and much more polished than a generic landing page. Kasturi likes sunflowers.

## Working arrangement
- The user works mainly on an Android phone.
- The user wants ChatGPT to edit the connected GitHub repository directly, not send code for manual copy/paste.
- Make changes directly in `bunnywaslost/Newyear`, branch `main`.
- After every future conversation about this project, update this file with new decisions, completed work, current state, and next steps. Do not update it for unrelated conversations.
- Before updating an existing file, fetch its latest contents and current blob SHA. Then update sequentially; do not overwrite unseen changes.
- GitHub Pages may take around 1–3 minutes to deploy a commit. Ask the user to refresh after deployment; do not claim an update is live before confirming.
- Keep instructions mobile-first, concise, and one step/question at a time.

## Agreed creative direction
- Open with a loading screen: “A little universe is waking up” and “Made for Kasturi”.
- Reveal a vast, dark open-space scene with subtle blue/violet/pink atmosphere, stars, and soft lighting.
- The universe should be explorable rather than a static page.
- Celestial bodies should be recognisable, with individual messages, distinct personalities, voice narration, captions, and a gift.
- Keep the experience responsive on Android/mobile and desktop, and mindful of mobile performance.
- User wants planets spread far apart, revolving/rotating, and slow enough that deliberate travel takes several swipes (rough target: 6–7 swipes between neighbouring planets; tune based on actual testing).
- The user wants left/right navigation plus zoom in/out.

## Celestial bodies and intended sequence
The agreed discovery sequence is:
1. Mars
2. Mercury
3. Venus
4. Jupiter
5. Neptune
6. Saturn
7. Pluto
8. Earth
9. Moon
10. Sun
11. Uranus

Astronomy note: Pluto is a dwarf planet, Moon is a natural satellite, and Sun is a star; they are included as requested.

## Personalities and gifts
- Mars — courageous warrior; gift: Courage Star / little red star.
- Mercury — playful, quick, cheerful; gift: Sunflower. Closing line: “Here's a sunflower for the brightest star in the universe. Keep blooming, Kasturi. See you!”
- Venus — graceful, gentle, affectionate; gift: Rose.
- Jupiter — deep, wise, reassuring/protective; gift: Starlight Shield.
- Neptune — dreamy, mysterious, poetic; gift: Dream Pearl.
- Saturn — mature, calm, thoughtful; gift: Ring of Time.
- Pluto — quiet, mysterious, emotional underdog; gift: Little Star.
- Moon — warm, comforting, caring; gift: Moonstone.
- Sun — confident, warm, powerful/uplifting; gift: Golden Sunbeam.
- Uranus — quirky, unexpected, cheerful; gift: Shooting Star.
- Earth — emotional personal finale; intended narration in the user's own voice.

Suggested Gemini TTS voice mapping (not yet wired into the site):
- Mars: Fenrir
- Mercury: Puck
- Venus: Aoede
- Jupiter: Gacrux
- Neptune: Enceladus
- Saturn: Sadaltager
- Pluto: Achernar
- Moon: Sulafat
- Sun: Algieba
- Uranus: Zephyr

## Earth finale — intended future experience
Earth should remain locked until the other ten bodies have been visited. When unlocked, the finale should become cinematic: a falling/approach sequence toward Earth, a first-person landing/sitting moment on a mountain, a clear starry sky, and the user's own voice delivering a personal gratitude message. Captions should appear line by line in sync with the audio. This finale is a planned feature, not yet implemented.

## 3D Kasturi character — new planned feature (2026-12-30)
- User plans to provide Kasturi's photos in the repository's character asset folder as visual references.
- Goal: create a miniature 3D character inspired by her appearance and let her explore the miniature solar system.
- Camera/view modes requested, toggled by keyboard `V`:
  1. Third-person: follow behind the character.
  2. First-person: explore through the character's eyes; hide the character mesh.
  3. Second-person: camera faces the character while showing her in the scene.
- On mobile, provide an on-screen view-mode toggle because there is no physical V key.
- Feasibility: yes, Three.js can support the character and camera modes. A likeness based on photos will require a suitable 3D model workflow and likely manual refinement; photos alone do not guarantee a photorealistic 3D likeness.
- Created folder: `assets/character/` (contains `.gitkeep` placeholder). Add the reference photos there when ready.
- Not implemented yet: character model, locomotion/animation, camera mode switching, mobile view toggle. Do not imply these features already work.

## Audio and asset conventions
Create/use these paths:
- Narration: `assets/audio/mars.mp3`, `mercury.mp3`, `venus.mp3`, `jupiter.mp3`, `neptune.mp3`, `saturn.mp3`, `pluto.mp3`, `moon.mp3`, `sun.mp3`, `uranus.mp3`, `earth-voice.mp3`
- Captions: `assets/captions/planet-messages.json`
- Ambient music: `assets/music/` (keep music separate from narration)
- Images: `assets/images/`
- Models: `assets/models/`
- Textures: `assets/textures/`

These folders already exist in the repository with `.gitkeep` placeholders. Audio is not yet integrated; the site is being built before adding audio.

## Current repository implementation (verified from index.html on 2026-12-30)
- Single-page Three.js app in `index.html`, using Three.js r160 from jsDelivr.
- Dark space scene, star particles, subtle nebula sphere, ambient and point lighting.
- Coloured sphere bodies; Saturn has a ring, Sun has a light/halo, Earth has a wireframe cloud shell.
- Celestial bodies have orbit paths and orbit/spin animation. Current orbit radii are spread from Mercury (10) to Pluto (115), with different speeds.
- Moon has a visible small orbit path.
- Tap/click a planet to show a panel with its type, gift, and message.
- Discovery count is stored in localStorage under `kasturi-discovered`.
- Earth displays a locked message until all ten other bodies have been discovered. The full cinematic finale is not implemented.
- Current camera travel is horizontal/vertical drag-based, with target bounds. Current travel sensitivity is `0.012`.
- Current mobile input: pointer/touch drag for left/right travel; two-pointer pinch adjusts camera field of view; tap selects a body.
- Current desktop input: click-and-drag travel; mouse wheel zoom; click selects a body; keyboard arrows or A/D move, +/= zoom in, -/_ zoom out.
- The hint text switches based on coarse pointer detection.
- Responsive canvas sizing and pixel ratio capped at 1.7.

## Known issues / items to verify
1. **Moon positioning bug:** in the animation loop, Moon is processed before Earth in the `bodies` array. Its position uses `earthPos` before the current frame's Earth position has been calculated, so the Moon may orbit around stale/incorrect coordinates. Fix by calculating Earth's position before positioning Moon.
2. **Camera/orbit alignment:** bodies orbit in the X-Z plane, while camera travel changes mainly X. Some bodies may drift in depth and be difficult to find. Test on actual phone and desktop; improve camera framing/tracking as needed.
3. **Navigation feel:** the 6–7 swipe spacing goal has not been confirmed by user testing. Tune after feedback.
4. **Zoom feel:** pinch and wheel zoom are present in current source, but verify on a real phone and desktop browser.
5. **No narration playback/caption sync yet.**
6. **No cinematic Earth finale yet.**
7. Intro overlay remains visible during exploration; consider a tasteful fade/dismissal if it obstructs viewing.
8. Visual quality is still an evolving prototype; do not describe it as finished or flawless.

## Current control map
### Mobile
- One finger drag: travel left/right (and slight vertical adjustment).
- Two-finger pinch: zoom in/out.
- Tap a planet: open its message/gift panel.
### Desktop
- Click and drag: travel.
- Mouse wheel: zoom.
- Click a planet: open its message/gift panel.
- Left/right arrows or A/D: travel.
- + or =: zoom in; - or _: zoom out.

## Immediate next development priorities
1. Test the current controls on mobile and desktop; fix any gesture/zoom issues reported.
2. Fix Moon orbit positioning.
3. Improve navigation so all planets are easy to find and the wide orbital layout remains usable.
4. Improve visual realism, atmosphere, planet materials, lighting, and motion without harming mobile performance.
5. Add distinct voice playback and captions for each planet, using the agreed filenames.
6. Build the locked Earth cinematic finale and synced captions.
7. Add ambient music separately from voice narration.

## Visual realism direction — new priority (2026-12-30)
- User clarified that planet interactions should feel real, and the first priority is making the planets themselves look real.
- Pause adding navigation features until planetary visuals are improved.
- Visual target: recognisable planetary appearance with surface detail, correct broad colour identity, lighting, atmosphere, rings, shadows, and rotation; retain a navigable miniature solar system rather than true astronomical scale.
- First implementation pass committed to `index.html` on 2026-12-30 (commit `1d1094b931e0e580dfe3ae1dc589220988be883e`):
  - Replaced plain coloured sphere materials with procedurally generated CanvasTexture maps.
  - Added rocky/crater detail for Mercury, Mars, Moon, and Pluto.
  - Added ocean/land-like surface shapes and cloud detail for Earth.
  - Added atmospheric/cloud streaks for Venus.
  - Added banding and a storm feature for Jupiter; banded textures for Saturn, Uranus, and Neptune.
  - Added mottled emissive surface texture for the Sun.
  - Increased sphere geometry resolution from 48x48 to 96x64.
- This is an initial procedural visual pass, not yet scientifically accurate or photo-realistic. The next step is to inspect the result on mobile and desktop, then improve materials/lighting/planet-specific details. Do not claim it is finished.
- After the planets look convincing, make interactions feel physical: smooth camera approach/retreat, subtle hover/selection response, planet-specific close-up framing, and satisfying return-to-orbit behaviour. Keep tap/click discovery clear and avoid breaking swipe/pinch controls.

## Recent decisions / conversation log
- 2026-12-30: User proposed a miniature 3D Kasturi character based on photos, with first-, second-, and third-person camera views toggled by V. Agreed as feasible; mobile needs an on-screen toggle. Created `assets/character/` for reference photos. Character and controls are not yet implemented.
- 2026-12-30: User set a new priority: make planets look realistic first, then make interactions feel physical and immersive. A first procedural texture pass was committed; visual verification and refinement remain pending.\n- 2026-12-30: User asked for left/right navigation plus zoom in/out. Current source now includes mobile pinch zoom and desktop wheel zoom, along with drag/click controls and keyboard movement/zoom.
- 2026-12-30: User clarified the experience must be adapted for both desktop and mobile. Current source has pointer-based controls, responsive resize, mobile/desktop hint text, and desktop keyboard controls.
- 2026-12-30: User requested that all project context and decisions be maintained in a separate file and updated after every project conversation. This file is that source of truth.
- 2026-12-30: User reported that the Kasturi reference-photo upload was completed. Checked `assets/character/` on GitHub; the folder still contains only `.gitkeep`, so no photo files are visible in the repository yet. Character modelling remains blocked until the image files appear in this folder. Verify the upload destination/commit before proceeding.
- 2026-12-30: Rechecked `assets/character/` after the user said the upload was complete. Confirmed 16 JPG reference photos are now present (plus `.gitkeep`), with filenames dated 2026-10-17, 2026-11-10, and 2026-12-03. The photos are now available in the repository; next step is to inspect them and choose suitable face/full-body/profile references before deciding the character-model workflow.
## Voxel Kasturi character — first implementation (2026-12-30)
- User chose a Minecraft/voxel-inspired style with richer 3D detailing rather than a realistic human model.
- Inspected two uploaded reference photos: visual cues used are long dark wavy hair, a small bindi, red-and-white earrings, and a white outfit with red floral motifs. Avoid treating this first pass as an exact likeness.
- Added a hand-built voxel character directly to `index.html` (commit `fe0b2269b8df420fe6133962f7ddc6eda23bbd63`). It is assembled from Three.js box meshes, with layered hair, face details, earrings, floral outfit motifs, limbs, shoes, subtle idle/breathing motion, and a small ground shadow. No external model download is required.
- Added a mobile/desktop `Kasturi · Hide/Show` button to toggle character visibility.
- This is the first visual prototype only. It has not yet been tested on the live mobile/desktop site. Walking locomotion, world exploration, first-/second-/third-person camera modes, and the V-key/mobile view switch are still pending.
- Next: user should inspect the live preview and report whether the character's size, position, and appearance are right; then refine proportions/details and add movement/camera modes.

## Kasturi character likeness refinement (2026-12-30)
- User rejected the first voxel character as not resembling Kasturi and asked for a more beautiful, recognisable likeness.
- Re-inspected the two reference photos in the repository. Visible design cues: softly rounded face, expressive dark eyes, side-swept long wavy black hair, small bindi, red-and-white earrings, gentle smile, and white outfit with bold red floral motifs and green leaves.
- Replaced the hard square block-face with a softer stylised 3D design while retaining a voxel-inspired/game-character feel: oval face/jaw, shaped eyes and brows, subtle nose and smile, layered swept hair and flowing locks, signature earrings, necklace, and more prominent floral embroidery.
- Updated `index.html` in commit `05c4ff340dd843380d5df5a412f2a92a7ecf6d9c`.
- This is still a manually modelled stylised approximation, not a precise scan or guaranteed likeness. User must inspect the live preview and give feedback; don't claim resemblance is solved until confirmed.
- Next: allow GitHub Pages 1–3 minutes to deploy, then ask user to refresh https://bunnywaslost.github.io/Newyear/ and assess the face/hair/outfit. Refine based on their feedback before implementing walking or camera modes.

## Character production pipeline and new animation direction (2026-12-30)
- User will upload Kasturi's photos to Gemini for character generation, request a consistent four-view turnaround (front, left side, right side, back), then use Claude to prepare a comprehensive character reference/texture palette package and ZIP it.
- User will upload that ZIP to `assets/character/`. Once uploaded, inspect its contents before using it. Do not delete the original reference photos until the ZIP has been inspected, extracted/processed successfully, and confirmed to contain the required replacement assets. Keep a backup until then.
- Important technical distinction: a four-view turnaround and texture/palette sheets are reference assets, not a rigged 3D model. For real-time 3D animation, request a rigged, textured `.glb`/GLB model with a skeleton and separate/bone-weighted hair if the generation workflow can provide it. If only image sheets are available, a 3D modelling/retopology/rigging step will still be needed (e.g. Blender or a suitable image-to-3D workflow).
- The character is now intended to be the main focal character and should be composed near the centre of the experience, not left in a distant corner. Rework camera framing/scene composition around her scale and position when integrating the final model.
- Desired idle/floating animation: a gentle magical hover, with the right knee raised and left leg extended/down, rather than standing upright. Add natural secondary motion to long hair (separate hair bones/strands or lightweight procedural spring motion), subtle clothing movement, and a soft shadow/glow.
- Desired motion blur: tasteful and restrained during active play/movement, ideally velocity-based and reduced/disabled while idle or on lower-powered mobile devices. Avoid heavy full-screen blur that makes the character or planets hard to see or harms Android performance. Consider subtle hair/limb trails as a fallback if real-time post-processing is too expensive.
- Do not implement the final character integration until the user uploads the package and it has been inspected. First verify whether it contains a real model (GLB/GLTF/FBX) or only reference images, texture maps, and turnarounds.

## Kasturi character reference angles completed (2026-12-30)
- User generated and approved four Gemini reference views of the same voxel-inspired Kasturi character: front, left profile, right profile, and back.
- Next planned step: provide all four approved views to Claude to prepare a character asset package/ZIP for `assets/character/`.
- Important technical distinction: four 2D reference views and a colour/texture palette do not constitute a rigged 3D model. The desired package should ideally include a usable rigged `.glb`/ `.gltf` model, texture maps/materials, skeleton/armature, and any source files. If Claude cannot generate a true 3D model, it should clearly state that and provide an honest reference/texture package rather than pretending it is rigged.
- Desired in-game character direction: Kasturi is the main protagonist and should be centred in the composition; continuous floating idle pose with right knee raised and left leg lowered; subtle independent hair movement and clothing secondary motion; restrained motion blur during movement. Must remain performant on mobile and desktop.
- Do not delete original uploaded reference photos until the new package is inspected and confirmed usable. Do not replace the current character implementation until the model/package has been validated.

## Claude character package uploaded and ZIP inventory checked (2026-12-30)
- User uploaded `assets/character/character_package.zip` to the GitHub repository.
- Confirmed repository file exists; ZIP size 5,309,627 bytes (about 5.06 MiB).
- Inspected ZIP central directory: 17 entries including:
  - `character_package/model/character.glb` (110,272 bytes uncompressed)
  - `character_package/model/character_source_generator.py` (16,651 bytes)
  - `character_package/model/skeleton.json` (2,982 bytes)
  - `character_package/model/animations.json` (910 bytes)
  - `character_package/palette/palette.json` (1,501 bytes)
  - `character_package/palette/PALETTE.md` (1,258 bytes)
  - Four reference images: front, left_profile, right_profile, back (about 1.4–1.5 MB each)
  - `character_package/viewer/index.html` and `README.md`.
- This is a promising package structure: it includes a GLB candidate, source generator, skeleton/animation metadata, palette, four reference views and a viewer.
- Important limitation: current inspection confirmed the ZIP directory and entry sizes only. The archive's internal files have not yet been extracted or fully validated; do not claim the GLB is valid, rigged, or animated until it is actually opened/parsed and tested in Three.js.
- Do not delete original reference photos or replace the current character implementation until GLB validation and in-browser testing are complete.


## Urgent verification handoff to Claude (2026-12-30)
- User cannot wait for the ChatGPT upload limit to reset tomorrow at 3 pm and asked to use Claude for the character ZIP verification instead.
- Next step is to give the user a ready-to-send Claude instruction to inspect the already-uploaded `assets/character/character_package.zip` in the GitHub repository, validate the actual GLB/model contents, and report a truthful pass/fail with evidence. Do not claim Claude has been contacted or has completed work; the user must send the prompt in Claude.
- Ask Claude to avoid modifying the live website or deleting original reference photos during verification. Once Claude reports results, use those results to decide whether the model is safe to integrate.

## Claude verification of character GLB (2026-12-30, user-reported)
- User asked Claude to inspect `assets/character/character_package.zip`.
- Claude's reported answers, relayed by user:
  - `character.glb` valid 3D model: Yes.
  - Working skeleton and skin weights: Yes.
  - Usable animations: Yes.
  - Loads in Three.js: Yes.
  - Ready to integrate into website: No.
- The reason integration is not ready has not yet been provided. These checks are user-relayed Claude results, not independently verified by ChatGPT.
- Do not modify `index.html`, replace the existing character, or delete original photos until Claude identifies the integration blockers and the model is independently checked or the blockers are addressed.
- Next step: ask Claude for exact reasons the model is not ready, including missing dependencies/assets, model scale/orientation/origin, animation names and rig compatibility, Three.js loader/import requirements, file paths, and any required conversion or setup. Request a minimal integration checklist and exact errors if any.

## GLB integration decisions after Claude read-only audit (2026-12-30)
- Claude reports current `index.html` uses a hand-built Three.js Kasturi character and does not load the GLB.
- Reported integration blockers: no GLTFLoader/import-map addon mapping; existing procedural character and animation would conflict; existing group bob plus GLB Idle_Float would double-bob; no in-scene browser render test yet.
- Claude reports GLB dimensions about 1.68 m tall, 0.54 m wide (arms out), 0.29 m deep; floor-centred origin, facing +Z. Reported clips: `Idle_Float` (4s loop) and `KneeRaise_Right` (4s loop). No external textures; flat PBR materials.
- User's established direction is to make the GLB the main Kasturi character, replacing the hand-built prototype rather than displaying two characters.
- Outfit direction should follow the approved user reference photos and prior brief: white outfit with red floral motifs (and green leaf details), dark wavy hair, red-and-white earrings and small bindi. Do not switch to teal/cream without user approval.
- Integration is not yet authorized as completed. Before editing, inspect latest `index.html` and the actual extracted GLB package contents. Then integrate GLB with GLTFLoader, AnimationMixer, remove conflicting hand-coded character animation/bob, and test in scene/browser. Preserve rollback safety and original photos until successful verification.

## Outfit correction from user (2026-12-30)
- User explicitly corrected the outfit decision: keep the outfit exactly as Gemini provided in the approved character design. Do NOT impose the earlier white outfit with red floral motifs, and do NOT recolour or redesign the outfit.
- The Gemini-approved four-view character package is the visual source of truth for outfit colours and details.
- GLB should replace the hand-built prototype once integration is verified; outfit must remain unchanged from Gemini's approved design.

## Claude integration ZIP uploaded to GitHub (2026-12-30)
- Located the new archive in the repository: `assets/character/integration_package.zip`.
- GitHub directory listing confirms it exists on `main`, size 20,404 bytes; blob SHA `ead29305cc178f93c4f7d89158c286ada111704f`.
- Original model archive remains at `assets/character/character_package.zip` (5,309,627 bytes).
- The integration ZIP has been located but its contents have not yet been extracted or reviewed. Do not assume it is safe or ready to apply.
- Next step: inspect the integration ZIP contents (especially file paths, JS modules, viewer/test page, README and any instructions), compare with current `index.html`, then integrate only the necessary pieces while preserving Gemini-approved character appearance and keeping a rollback.

## First website integration commit for Gemini-approved Kasturi GLB (2026-12-30)
- Updated `index.html` on `main` in commit `375a91fc3656ce5023d6df5b744b0cd343bbf06f`.
- Removed the hand-built procedural Kasturi character block and its hand-coded arm/body bob animation.
- Added Three.js r160 `GLTFLoader` import-map support and JSZip CDN module mapping.
- Website now fetches `assets/character/integration_package.zip`, extracts `site_integration/character.glb` in-browser, parses it with GLTFLoader, adds it to the existing Kasturi group, and creates an AnimationMixer.
- Starts `KneeRaise_Right` when present, otherwise `Idle_Float`; updates mixer with a Three.js clock delta.
- Retains the character visibility toggle and contact shadow. Gemini-approved outfit is not recoloured or modified.
- Important limitation: commit is made, but browser rendering/runtime success has NOT yet been confirmed. This approach depends on GitHub Pages serving the ZIP and the JSZip/Three.js CDNs. Must test live site on mobile and desktop, inspect console/network errors, and tune model scale/placement/lighting if needed. Do not claim integration fully verified until user confirms or browser test evidence is available.



## Character framing correction (2026-12-30)
- User confirmed the integrated GLB appears on the live site, but reported that Kasturi is off-centre, facing the wrong way, and visually poor.
- Updated `index.html` in commit ee81b257de9bb3cc1fdb6e473eb09eb6c3e1490c: moved the character group to the centre line at (0, -1.8, 15), rotated it by π around Y so the model's back faces the viewer (the model's reported forward direction is +Z), increased model scale from 1.05 to 3.0, and enlarged the contact shadow to match.
- This is a framing/orientation correction only; it does not alter the Gemini-approved outfit or model geometry.
- Await user verification on mobile. If she is centred and back-facing but still looks poor, inspect the model quality/pose/lighting separately rather than masking a bad model with more scale changes.


## Kasturi proximity and keyboard movement (2026-12-30)
- User requested that Kasturi be brought closer to the screen and moved with WASD.
- Updated `index.html` in commit 1da7819f23c3023646d2685564969fd05e417252: moved the character group forward from z=15 to z=39 (camera remains at z=68), keeping her centred and back-facing.
- Added desktop W/A/S/D movement for Kasturi in the scene, with bounded movement (x -18..18, z 20..52) and 1.15 world-unit movement per key press/repeat. Arrow keys remain for camera travel; +/- remain zoom controls. Desktop hint now explains WASD movement.
- This is a first-pass keyboard implementation; it has not yet been tested by the user on the live site. Physical keyboard is required; mobile touch movement controls are not added in this change.


## GTA-style free-roam character controls (2026-12-30)
- User requested Kasturi behave like a freely movable GTA-style game character, while remaining in a magical floating pose with a floating animation.
- Updated `index.html` on `main`:
  - Uses the GLB `Idle_Float` clip as the preferred animation (falls back to `KneeRaise_Right` only if the idle clip is unavailable), so the hover animation remains active during movement.
  - Replaced one-step WASD movement with frame-rate-aware, smoothed movement and acceleration/deceleration; Kasturi turns toward her movement direction.
  - Added a third-person follow camera that smoothly follows behind her and can orbit with mouse/touch drag.
  - Desktop: WASD movement, drag to orbit camera, mouse wheel to zoom, +/- zoom.
  - Mobile: on-screen virtual joystick, drag to orbit camera, pinch to zoom.
  - Added subtle model lean while moving; no new bobbing was added so it does not fight the GLB floating animation.
  - Free-roam movement is bounded within a large area (x/z approximately -145 to +145).
- Commits: initial controls `e1767b7783082e2d1b3e7fec762c2c68e2be3937`; third-person camera orbit correction `1b7a600341c13f82a73752a1a0c45d5c92f94f3e`.
- This is a first playable control pass, not a verified finished GTA-quality controller. The live GitHub Pages build still needs testing on Android and desktop. Check joystick, character facing, camera follow/orbit, floating idle, and planet selection. Do not claim tested until the user confirms.

- Follow-up polish commit `7054f3cf99592a6975c088427d96204b85e1af7a`: moved the mobile character visibility button above the joystick to avoid overlap, and made pinch zoom calculate from the gesture's starting distance (preventing compounded zoom on every touchmove).


## Loading screen fix (2026-12-30)
- User reported the live site was stuck on the loading screen.
- Inspection of the current `index.html` found a fatal JavaScript module parse error: `downX` and `downY` were declared twice with `let` in the same module scope. This prevents the entire module from executing, so the scene setup and loading-screen dismissal never run.
- Removed the redundant first declaration; the later pointer-control declaration remains the single source of these variables.
- Fix committed to `main`: `347fa9725e9a9753b64ba2ee51224f602199643a`.
- Next: wait for GitHub Pages deployment, then reload the live site. If it still hangs, inspect browser console/network failures (especially the character ZIP and CDN imports); the syntax fix is committed but live runtime is not yet verified.


## Dual mobile joystick controls (2026-12-30)
- User requested a second joystick so Kasturi can look/drag and ascend/descend.
- Added a right-side virtual joystick to `index.html` in commit `f408da8b6a3cbb46c0f2e1eb93098c561c5e3c04`.
- Left joystick continues to move Kasturi horizontally through the world. Right joystick horizontal movement rotates the follow-camera; vertical movement moves Kasturi up/down, clamped from the original hover height (-1.8) to +28 world units.
- Retained canvas drag-to-look and pinch zoom. Mobile hint now describes left stick movement and right stick look/fly.
- This is committed but not yet tested on the user's phone. Verify both joysticks respond independently and that simultaneous two-thumb input works; adjust joystick placement/size if either overlaps other UI.

## Planet scale and realism upgrade (2026-12-30)
- User chose gameplay-friendly planetary sizes with realistic-looking surfaces, and explicitly required Kasturi to appear smaller than every planet.
- Updated `index.html` in commit `0371a3f21cd219383aad08460b2bbfc5b20b9c30`:
  - Increased planet radii so even the smallest body (Pluto) is visibly larger than Kasturi; reduced the GLB character scale from 3.0 to 0.9 while preserving the approved model and outfit.
  - Enlarged and spaced the orbital layout (Mercury 25, Venus 40, Earth 57, Mars 74, Jupiter 100, Saturn 128, Uranus 158, Neptune 188, Pluto 220 world units) and expanded free-roam bounds to ±250 so the player can reach the wider system.
  - Added view-dependent atmospheric rim shaders for Earth, Venus, Mars and the gas/ice giants; added a rotating Earth cloud layer; improved Saturn's ring with layered translucent bands; strengthened rocky-surface bump detail and Sun glow.
  - Increased planet sphere geometry and expanded the starfield/background for the larger playable area. Increased camera zoom range for close-up and wider views.
  - Increased Moon's orbit radius around Earth to match the new scale.
- This is a procedural visual upgrade, not photorealistic NASA texture mapping. It has not been visually or performance-tested on the user's Android phone or desktop yet. Ask the user to inspect the live build after GitHub Pages deploys; tune based on what actually renders. Do not claim real-world exact scale: sizes are deliberately exaggerated for gameplay while preserving a recognisable size hierarchy.
- Follow-up fix in `index.html`, commit `520b2f361327f782b070b636522a241f2132f5d4`: corrected update order so the Moon follows Earth's current orbital position instead of using a stale position, and moved the Moon's orbit guide with Earth.

## Procedural and volumetric lighting pass (2026-12-30)
- User requested procedural light and volumetric lights for the solar-system scene.
- Added a lightweight procedural lighting pass to `index.html`, commit `ca9f984907a852e05b85fd10e9c6a0b731dfa20e`:
  - Added a stronger warm point light at the Sun with subtle animated intensity variation.
  - Added nine translucent shader-driven light shafts extending from the Sun, with animated pulsing/wisp modulation.
  - Added layered additive corona shells around the Sun and a field of drifting warm light motes.
  - Animated shafts, corona and motes in the main render loop.
- This uses lightweight shader-based fake volumetric shafts rather than expensive full-scene volumetric raymarching/post-processing, to reduce mobile GPU cost. It is committed but not yet visually or performance-tested on the user's Android device. Check that the beams are visible and not overpowering; tune opacity, reach, and mobile particle count based on the user's preview.


## Global lighting and visibility correction (2026-12-30)
- User reported the entire space scene and planets still looked dark after the procedural Sun-light pass.
- Root causes found in `index.html`: exponential fog density `.009` was far too high for orbital distances reaching 220 world units, causing distant planets to fade almost completely into the dark fog; the original ambient fill was only `.48`, and the Sun point lights had limited effective reach.
- Updated `index.html` in commit 8f24909dfc7cc895776dd563c49977fd40b94e7a: reduced fog density to `.0011`; increased ambient fill to `.72`; added a cool/neutral HemisphereLight at `1.15` and a broad warm DirectionalLight at `1.35` so planets remain readable across the whole system; extended the original warm point light range from 180 to 360 and slightly increased intensity.
- This is a lighting/visibility correction, not a change to planet textures or their sizes. The live rendering and Android performance still need user verification after GitHub Pages deploys. If the planets become washed out or the Sun no longer feels like the brightest source, tune the fill/directional balance based on the preview.


## Intro heading removed (2026-12-30)
- User asked to remove the large “Somewhere among the stars is a story.” text above the start of the experience.
- Removed only that oversized H1 from the intro section in `index.html`, commit cd561808fe29274466da567ea41d2441f96d334a. The smaller kicker and explanatory subtitle remain.


## Stronger global lighting pass (2026-12-30)
- User reported that the scene lighting still looked too low after the previous visibility correction.
- Updated `index.html` in commit 5a8c2ee59290ae6ab9a3da8fc01d841e390cde64:
  - Reduced exponential fog density from .0011 to .00055 so distant planets retain more contrast.
  - Increased ambient illumination from .72 to 1.35 and hemisphere fill from 1.15 to 1.85.
  - Increased broad directional fill from 1.35 to 2.35.
  - Increased the original warm point light from intensity 5.5/range 360 to 8.5/range 520.
  - Increased the Sun's animated point light from 8/range 360 to 12/range 520, with a higher animated baseline.
  - Increased volumetric-style shaft opacity from .22 to .34 and made drifting motes more visible.
- This is intentionally a substantial brightness increase. It may flatten some surface contrast or over-brighten nearby planets; the user must inspect the deployed site and report whether the scene is now bright enough or looks washed out. No actual browser/device visual test is available here.


## Planetary atmospheric glow pass (2026-12-30)
- User requested that planets should glow through their atmospheres, not only receive stronger global scene lighting.
- Updated `index.html` in commit a50ccdacc726bcf25288b3b5746eaae1837f6663:
  - Strengthened the subtle outer aura shell around each body and switched it to additive blending.
  - Expanded the atmospheric rim shader to Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune, Pluto and Moon, with per-body glow colours and individually tuned strengths.
  - Increased the atmospheric shell radius and softened the rim falloff to create a brighter, more visible coloured halo around the planetary edge.
  - Mercury, Pluto and Moon receive a restrained stylised edge aura; this is an artistic effect, not a claim that they have Earth-like thick atmospheres.
- This has been committed but not visually tested in a browser or on the user's Android device. Ask the user to inspect the deployed page; if halos look like solid outlines or wash out surface detail, tune the shader strength and falloff.


## Golden cinematic space visual upgrade (2026-12-30)
- User supplied a detailed visual-upgrade brief and asked to preserve the existing UI text (including “A UNIVERSE FOR KASTURI” and discovery counter) and mobile dual-stick controls.
- Updated `index.html` in two commits:
  - `9d42e265879b475755461d0da11c90e863cab5a9`: added a procedural amber/golden nebula shader backdrop; three parallax star layers; a warm right-side golden directional key with cooler soft fill; 210 instanced asteroids in two distant belts; improved Saturn's ring treatment with three translucent radial-gradient bands; more visible text contrast/shadows for the brand, counter, kicker, subtitle and control hint; procedural bump mapping on all planets; DPR cap raised to max 2 (initial render and resize).
  - `5470e8faf982183d08bd4877806ae033df37888b`: fixed a texture-generation bug. The previous code created a blank ImageData buffer and wrote it over the already-painted planet canvas, effectively replacing surface artwork with near-black noise. It now reads the existing canvas pixels before applying subtle grain, so continents, bands and crater detail can actually remain visible.
- Existing UI markup, discovery counter logic, planet-selection panel, and left/right mobile joysticks were not intentionally removed or redesigned.
- The nebula, star parallax, asteroids and atmospheric effects are procedural lightweight approximations; no full post-processing bloom pipeline or true ray-marched volumetrics were added. Three.js has no bloom pass currently, so bright stars/atmospheres use material glow and additive blending only where needed.
- User's referenced image was not attached in the message visible to ChatGPT, so this pass follows the written brief rather than claiming a pixel-accurate match.
- Not yet verified in a live browser or on the user's Android device. After GitHub Pages deploys, inspect planet surface visibility first (the canvas texture bug fix is important), then check golden nebula intensity, text legibility, mobile FPS, and both joysticks. Tune based on the actual preview; do not claim runtime/performance verification.


## Planet texture, rim-light, rays and control-label polish (2026-12-30)
- User said the golden lighting and nebula were improved and requested a further polish pass: multi-octave planetary texture detail, sharper lit-edge Fresnel rims, faint upper-right volumetric beams, clearer mobile control text, and a subtle character silhouette.
- Updated `index.html` in commit `397077a59ebdeb18b058258419f6d6ab5da0c02c`:
  - Gas/ice giant bands now use curved, warped paths rather than flat rectangular stripes; added deterministic multi-octave canvas noise and soft turbulent streak detail to planet textures. Jupiter's storm is now a soft radial-gradient feature.
  - Adjusted the planetary atmospheric shader toward a tighter Fresnel edge with a directional-lit contribution, so the rim is more concentrated on the lit side rather than a uniform bright outline.
  - Added five low-opacity, angled amber shader beams from an upper-right distant source, animated subtly.
  - Added a dark translucent character backing shell with a warm Fresnel edge to help Kasturi separate from the nebula. This is a silhouette aid, not a change to the GLB/outfit.
  - Fixed duplicated `#controlHint` markup (including a literal newline escape) and moved mobile hint into a full-width, low-profile strip below the two joystick zones; improved contrast/centering of the Move and Look · Fly labels.
- Existing mobile dual-stick input handlers, discovery panel/counter, and planet interaction logic remain in place.
- Not yet visually tested in the live browser or on Android. The added beams and character shell may need opacity/position tuning from the user's preview; verify the bottom hint no longer overlaps either joystick or labels.


## Character camera and steering corrections (2026-12-30)
- User requested four focused fixes while preserving all space visuals, planet textures, and the clean bottom UI bar.
- Updated `index.html` in commit 6c207dac7e15948e78764f3cdcc2d5e835608be8:
  - Removed both the flattened contact-shadow oval and the dark translucent character backing/rim shell; only the loaded character model remains visible in third-person.
  - Replaced the old character hide/show control with a compact top-HUD `3rd Person` / `1st Person` pill. Third-person keeps the character visible and follows from slightly behind/above; first-person hides the character and smoothly moves the camera to eye level looking forward.
  - Locked the character group's yaw to `Math.PI - cameraYaw` every frame so the character's back stays toward the trailing camera, regardless of movement direction or right-stick turns.
  - Kept right-stick horizontal yaw as `cameraYaw -= lookX * 2.2 * dt`, so right/left stick input uses the requested inverted sign; vertical stick movement still controls flight height.
- Existing planet/space visual code and bottom control bar were left unchanged. Changes are committed but not browser/device-tested; verify the toggle transition, back-facing orientation, and right-stick direction on the live GitHub Pages build.

- Follow-up in `index.html`, commit 1d6207834ee92defa7efbd340cc6bc4d5e8ad96a: camera orientation now also interpolates with quaternion slerp, so the first/third-person transition eases in both position and viewing direction rather than snapping its rotation.


## Character visibility and joystick direction bug fixes (2026-12-30)
- User requested three code-only corrections without changing visuals, UI, or planets.
- Updated `index.html` in commit c1f67daf3f336676d510189a1a2eddbcdc9053d0:
  - Camera mode now explicitly keeps the character parent group visible and toggles the loaded `characterModel.visible`: visible in third-person, hidden in first-person.
  - Third-person camera trailing offset now derives from `kasturi.rotation.y`, keeping the camera behind the character's locked yaw and slightly above it. Character yaw remains locked to `Math.PI - cameraYaw` in every mode, with no movement-based face-turning.
  - Inverted only the left joystick's vertical input (`moveY=-y`) so the requested forward/back direction is reversed without changing keyboard WASD controls.
  - Reversed right-stick horizontal yaw to `cameraYaw += lookX * 2.2 * dt` so right input turns right and left input turns left.
- No planet, texture, space-lighting, or UI styling changes were made. Source edits are committed but still require live browser/mobile verification.


## Third-person character visibility and camera-side correction (2026-12-30)
- User reported that Kasturi was still invisible in third-person after the previous visibility toggle fix.
- Inspected the latest index.html source. Found a camera-side sign error: with the character yaw at π (back facing the viewer), the follow-camera Z offset placed the camera on the character's front side rather than behind her. This could make the model appear absent/occluded or show the wrong side.
- Updated index.html in commit 3be3eeb8664cb2b3c90d2dd3b4b85a51eaa02bba:
  - Reversed the Z component of the third-person trailing-camera offset so the camera sits behind the character's current yaw.
  - Applied the current first/third-person visibility state immediately when the GLB finishes loading, preventing a late load from leaving the model visible in first-person.
  - In the view toggle, explicitly applies visibility to the loaded model and its mesh nodes and disables frustum culling on those meshes to avoid an incorrect culling result.
- No planet, lighting, texture, movement, or bottom-UI styling was changed.
- This is a source-level fix only; it has not been visually verified in a live browser or on Android. After GitHub Pages deploys, test the 3rd Person button. If still invisible, inspect the browser console and model bounds/position rather than making further blind camera changes.

## Stronger third-person model framing and visibility pass (2026-12-30)
- User reported that the prior third-person visibility/camera correction did not make Kasturi visible.
- Re-inspected the latest index.html. The previous code assumed the imported GLB's root origin and model bounds were perfectly aligned, and used a 22-unit default follow distance. That could leave a small or offset model hard to see even when its visible flag was true.
- Updated index.html in commit 943cfab2864e54ee1d3afc1e2d39c00a18c5e743:
  - Computes the loaded GLB's bounding box and dimensions, rejects an empty/invalid model, recentres it horizontally, and places its lowest point at the local floor.
  - Normalizes the character to 3.2 world units tall, still smaller than the smallest planet diameter in the gameplay scale.
  - Explicitly sets visibility on every imported node and mesh, disables mesh frustum culling, and uses double-sided materials to avoid disappearing due to incorrect face winding.
  - Moves the default third-person follow distance from 22 to 9 world units and raises the camera target to the character's approximate mid-body height.
- No planet textures, lighting, planetary positions, or UI styling were changed.
- This is a more robust source-level framing pass, but it still has not been visually tested in a live browser/device. If the character remains absent after deployment, the next step is to expose an on-screen model-load/error and measured-bounds diagnostic, because the remaining likely issue would be archive/model loading rather than camera framing.

## Persistent character loading diagnostics (2026-12-30)
- User reported the Gemini-approved Kasturi model was still invisible after the previous camera and bounds adjustments. Stopped making further blind camera changes.
- Updated `index.html` in commit `2cbc9ada03b4a6c91a1347fecfbf460e8e41d283` with a temporary persistent diagnostics panel at the upper-left of the live page.
- The panel reports the character loading pipeline:
  1. scene module startup and archive request;
  2. ZIP HTTP response and downloaded byte count;
  3. ZIP contents and expected GLB path validation;
  4. extracted GLB byte count and parse stage;
  5. mesh count, animation clip names, raw bounding dimensions, normalized height, and scene position on success.
- On failure it keeps the exact stage and error message visible instead of hiding it after the loading screen disappears. It also reports unhandled JavaScript errors/promises.
- No camera, character scale, planet, texture, lighting, or controller behavior was intentionally changed in this diagnostic pass.
- This is diagnostic instrumentation only; it does not establish that the model loads or renders. After GitHub Pages deploys, open the site and read the upper-left diagnostic panel. The exact message will distinguish an archive path/download failure from ZIP-entry mismatch, GLB parsing failure, or a successfully loaded model that is not appearing in the rendered scene.


## Explicit first-/third-person view indicator (2026-12-30)
- User asked for a clear indicator showing whether the camera is currently in first-person or third-person view.
- Updated `index.html` in commit `c89977655a70b0447290ecb525e13eb4e4dbc861`:
  - Added a persistent status label reading `Current view: Third Person` by default.
  - The label updates immediately to `Current view: First Person` or `Current view: Third Person` whenever the camera toggle is pressed.
  - Renamed the toggle control to `Switch View` so it is distinct from the current-view status, and retained accessible action labels.
  - Positioned the status and switch control together at the upper-right, with mobile-specific spacing.
- No camera movement, character visibility logic, planet visuals, diagnostics, or bottom controls were changed.
- Source commit is complete; GitHub Pages deployment and actual mobile/desktop appearance still need user verification.


## Third-person movement direction correction (2026-12-30)
- User reported that keyboard movement was reversed in third-person: W moved backward and the other movement keys were also inverted.
- Updated `index.html` in commit `5ff8ef4eff8e262da76bd589ffe573d14b3c866c`.
- The movement input axes are now reversed only while third-person mode is active, aligning W/A/S/D (and the shared movement input used by the left joystick) with the character's visible facing direction. First-person movement logic is unchanged.
- This is a source-level correction; the deployed result has not been tested on the user's device. Verify W forward, S backward, A left and D right in third-person, then switch to first-person and confirm its controls remain unchanged.


## Camera-relative movement correction (2026-12-30)
- User reported that the movement direction problem also occurs in first-person, so the previous third-person-only input inversion was not a valid general fix.
- Updated `index.html` in commit `1025f37985ed7d5c80382679f2e818dbb88665ae`: removed the conditional inversion of both movement axes. W/A/S/D and the left joystick now use the same camera-relative movement basis in first- and third-person modes.
- This is a source-level correction only; no live browser or device test has been performed. User should test W forward, S backward, A left, D right in both views. If still reversed, obtain the exact observed direction for each key and inspect the camera yaw/facing relationship before changing signs again.


## Global movement direction correction (2026-12-30)
- User reported that after removing the third-person-only inversion, movement was still reversed in both first- and third-person.
- Updated `index.html` in commit `92e9d590f2c15b04a96375da0b54beeca6006bf3`: negated the camera-relative world movement vector so all movement inputs travel in the opposite world direction in both camera modes. This applies to keyboard WASD and the shared left joystick input.
- Source-level change only; not live-browser/device tested. Verify W forward, S backward, A left, D right in both views. If the result remains wrong, stop sign-flipping and inspect actual camera orientation and input values with a runtime diagnostic.


## Character visibility and required third-person orientation (2026-12-30)
- User reports that Kasturi is still not visible in the deployed website after the latest movement-vector change.
- User explicitly instructed: do not alter or experiment with the movement direction mapping now. Preserve the current WASD/joystick direction mapping exactly until the user asks to revisit it.
- Third-person orientation requirement is explicit: Kasturi's BACK must face the screen/viewer; her front must face away from the screen. First-person should continue to hide the character model.
- Current source already attempts this with `kasturi.rotation.y=Math.PI-cameraYaw` and a trailing third-person camera offset. Do not assume this is working just because the code comment says so; verify actual model loading and rendered orientation.
- The on-page Character diagnostics panel is still present. Before changing model/camera visibility code, ask the user for the exact diagnostic text shown in the upper-left (especially whether it reports a failed stage or “MODEL LOADED”). This distinguishes an archive/GLB loading failure from a loaded-but-not-visible rendering/framing issue.
- No code changes were made in response to this report. Latest `index.html` blob SHA at inspection: `9ebbef34c25f39956309dc11dd57b3d96cbc8656`. Latest context blob SHA before this note: `285fbec102dfc78a50a24da923a66f2af70b3a4b`.


## Copyable character diagnostics (2026-12-30)
- User asked to make the on-page character diagnostic text copyable before proceeding with the visibility investigation.
- Updated `index.html` in commit `f80a2cf335426d3103a5f8aed1915bb251c4b67a`: added a small “Copy diagnostics” button beneath the diagnostic output. It copies the heading and full current diagnostic text to the clipboard, with a legacy textarea-copy fallback, and briefly changes its label to “Copied ✓” when successful.
- This is a diagnostics usability change only. No character visibility, camera orientation, planet visuals, or movement direction mapping was changed.
- User should wait for GitHub Pages deployment, tap “Copy diagnostics”, then paste the copied text into chat.


## Character rendering diagnostics expanded (2026-12-30)
- User confirmed the view indicator says Third Person, while the loaded character is still not visible.
- Updated `index.html` in commit `2535eb4a2d2e434c6d64f939b3c2ee3b9032f067` to report visible mesh count, material count, world-space bounds, model visibility, and parent-group visibility in the copyable diagnostics panel.
- This is diagnostic-only. No movement mapping, camera controls, character orientation, planet visuals, or model positioning was changed.
- Next: user should refresh after GitHub Pages deploys, tap Copy diagnostics, and paste the expanded report. Use those runtime values to choose the smallest targeted visibility/framing fix.


## Camera vertical orbit expanded (2026-12-30)
- User requested unrestricted-looking 360° camera view because vertical up/down movement was limited.
- Updated `index.html` in commit `608eb6e4cb62516636549e0aef3387c3b0066659` to use a spherical third-person orbit and widen pitch range to approximately -85° through +85°. Horizontal yaw remains continuous; camera can look nearly straight up and down without flipping through the poles.
- First-person look direction now uses the same pitch angle, so looking up/down works there too.
- No WASD/joystick movement mapping or character facing logic was changed. Not runtime-tested.


## Loading screen syntax fix (2026-12-30)
- User reported the site stuck at loading immediately after the expanded camera-orbit update.
- Inspection found the three camera-orbit statements had been inserted as one line containing literal `\\n` sequences, causing a JavaScript syntax error and preventing the scene module from running.
- Fixed by replacing those literal sequences with real line breaks in `index.html`, commit `db874a425834766ae4bb1864a6a22c8c7cb9a4a6`.
- Camera orbit behavior remains as intended; no movement mapping changes. Needs refresh/runtime verification after Pages deploys.


## Second loading failure diagnosis and repair (2026-12-30)
- User reported the website was still stuck at loading after the first syntax repair.
- Re-inspection found another malformed literal newline sequence in the expanded character-diagnostics code at line 215, outside a JavaScript string. The previous repair had fixed the camera-orbit block but missed this second syntax error.
- Replaced the literal sequences with actual line breaks in `index.html`, commit `e6c337451e3bc8f52a4b3d1653b50e91684107b1`.
- No movement mapping or camera behavior changed in this repair. User must hard-refresh after Pages deploys. Do not claim runtime success until user confirms.


## Kasturi model visibility follow-up (2026-12-30)
- User supplied runtime diagnostics confirming the GLB loads: 35 meshes (all reported visible), 35 materials, both expected animation clips, raw bounds 0.54 × 1.68 × 0.29, and world bounds 1.03 × 3.20 × 0.55. This rules out archive download and GLB parsing as the immediate failure.
- Updated `index.html` in commit 227267274f75a2981d1f2774e7fdd90f17c6de4d:
  - Corrected model normalization order by applying scale before the centering/floor offset, and scaling those offsets into the parent coordinate system.
  - Added a soft local hemisphere fill light to the character group so imported PBR materials receive light even against the dark space background.
  - Tightened default third-person camera distance from 9 to 7.5 units and adjusted the zoom minimum accordingly to give the 3.2-unit character more screen space.
- Did not change WASD/joystick movement mapping, character yaw/back-facing logic, 360-degree camera pitch/yaw controls, planet visuals, or UI layout.
- Source changes are committed but not browser-tested. Ask the user to refresh after GitHub Pages deployment and confirm whether the model is now visible in third-person. If still absent, add a temporary camera-space bounding-box/visibility probe rather than guessing further.


## Character work paused by user (2026-12-30)
- User decided to defer further character visibility work because Kasturi is still not visible despite the latest normalization, local fill-light, and camera-framing changes.
- Do not make further character-related code changes unless the user explicitly resumes this work.
- Preserve the current GLB integration, approved outfit/assets, WASD and joystick movement mapping, 360-degree camera controls, and third-person back-facing requirement. Do not make further blind visibility/camera/light changes.
- Continue with other website priorities if the user requests them. Character visibility remains unresolved and must not be described as fixed.


## Procedural sun and planet shader overhaul (2026-12-30)
- User requested removal of the introductory overlay and replacement of stamped/flat celestial textures and ring-like halos with procedural GLSL shading.
- Updated `index.html` in commit f1cd232df59018f74a87a3054cc0408b4a041dad:
  - Removed the “A small universe, just for you / Explore the universe…” intro overlay and its unused CSS, so it can no longer cover the Sun or planets.
  - Replaced the old canvas-stamped surface texture generator with animated 3D simplex-noise ShaderMaterials for the Sun and planets.
  - Sun shader now has animated granular convection, mottled flow, dark spot regions, and view-angle limb darkening. Replaced its layered spherical halo shells with one soft radial-falloff sprite glow.
  - Planet shader now uses procedural 3D noise for rocky relief, Earth land/ocean regions, gas-giant swirling/banded structure, Venus cloud texture, directional light/shadow, and a subtle lit-edge Fresnel rim.
  - Removed the generic solid-colour glow shell and separate broad atmosphere shells around planets. Saturn's physical ring system remains; Earth's thin cloud layer remains as a separate detail.
  - Animation loop updates the shader time uniforms. No movement mapping, camera controls, character integration, planet order/orbits, or discovery UI was intentionally changed.
- Source changes are committed but have not been verified in a live browser or on the user's device. Inspect shader compilation, lighting orientation, planet colour variation, and mobile GPU performance after GitHub Pages deploys; tune only based on observed results.

- Follow-up source review caught and corrected the radial sprite's reversed `smoothstep` edges (which are undefined in GLSL); fixed in commit ffe476ced6a580fc63c071f496dde2c8dd19da47. The final radial glow now uses a valid outward fade. This remains source-reviewed only, not browser/GPU tested.


## Celestial name tags (2026-12-30)
- User requested a name tag above every planet.
- Updated `index.html` in commit 6969214f25cf6cdfcc2e2f3ef1741e365e28b9a4: each celestial body (including Sun and Moon) receives a small floating billboard label above it, using a translucent dark pill and warm readable text. Saturn's tag is raised above its ring plane. Tags are children of each body's group, so they travel with the body and inherit its orbit/position. The change does not alter character controls, movement mapping, planet visuals/shaders, or discovery logic.
- Source change committed; visual placement, overlap in the live scene, and mobile legibility have not been browser-tested yet. Check the deployed page and adjust tag height/scale if any names overlap nearby objects.


## Audio production started (2026-12-30)
- User confirmed the solar-system space is ready and wants to move on to creating the narration audio.
- Retrieved prior decisions: ten celestial bodies use distinct Gemini TTS voices; Earth is reserved for the user's own recorded voice. Narration should be simple English, about 8–10 short lines per body, with a distinct personality and a spoken gift reveal/farewell. Each line is intended to be a separate caption beat.
- Added `AUDIO_SCRIPTS.md` with first-draft scripts for Mars, Mercury, Venus, Jupiter, Neptune, Saturn, Pluto, Moon, Sun, and Uranus. Earth remains intentionally unwritten until the user supplies their personal message.
- Suggested voices retained: Mars Fenrir, Mercury Puck, Venus Aoede, Jupiter Gacrux, Neptune Enceladus, Saturn Sadaltager, Pluto Achernar, Moon Sulafat, Sun Algieba, Uranus Zephyr. These are Gemini TTS voice names; availability may differ in Google Cloud Text-to-Speech.
- Audio file paths remain `assets/audio/<body>.mp3`, with `assets/audio/earth-voice.mp3` for the user's recording; caption data planned for `assets/captions/planet-messages.json`. Ambient music remains separate.
- No MP3s have been generated or integrated. The scripts are drafts and must be approved before final voice generation.
- Commits: scripts `6c2c52ccb09eab233b9ca1c84a4bba23956db611`; this context update follows.


## Character removal and third-person-only exploration (2026-12-30)
- User decided to remove the 3D character from the project and accept this compromise for now.
- Removed the GLTFLoader/JSZip imports, character ZIP fetch/extraction, model parsing, animation mixer, character diagnostics and first-person/third-person toggle.
- Removed all 17 files from `assets/character/` (reference JPGs and both character ZIP packages). The folder retains only `.gitkeep`.
- Preserved a lightweight invisible exploration target and the third-person follow camera. WASD, mobile movement joystick, right-stick camera yaw/vertical movement, drag-to-look, pinch/wheel zoom and planet selection remain in source.
- The view is now fixed to third-person; there is no visible avatar. Camera follows the invisible movement target.
- Updated `index.html` in commits `b3da7e65f898ce6e90b12c03db417aa2ac6b4be8` and `c0177a02e0c95b915e80d1feb056ea5658efa889`; character asset deletion finished in commit `8d755dcec38a7211901a20ce6d667ced7a2a42db`.
- Verified from the latest repository source that character loader/model/first-person identifiers are absent and `assets/character/` contains only `.gitkeep`. This is source verification only; live browser behaviour has not been tested.
- Next: user should refresh the GitHub Pages site after deployment and check that third-person exploration controls still work without an avatar.


## Enlarged solar system and celestial collision boundaries (2026-12-30)
- User requested larger planets, greater distances between them, and collision protection so the third-person camera cannot pass through planets or the Sun.
- Updated `index.html` in commit `03e5e8f80968004f083eed841f2298ec14b24505`:
  - Increased all celestial body radii (including Sun and Moon) by 1.45x while preserving their procedural materials and relative size hierarchy.
  - Increased planet orbital distances and orbit guides by 1.42x.
  - Increased Moon's orbit around Earth from 6.8 to 9.9 units.
  - Moved the invisible exploration spawn farther from the central area and expanded free-roam horizontal bounds to ±350.
  - Increased the default third-person camera distance and zoom range (18–100) to suit the enlarged bodies.
  - Added dynamic spherical collision boundaries for the invisible exploration target and camera around every body; Saturn's collision boundary includes its ring system. Boundaries follow each orbiting body's current group position.
  - Expanded the asteroid belt radii and Sun corona to stay proportionate to the enlarged system.
- Preserved the existing WASD/joystick direction mapping, third-person-only view, planet order, procedural planet shaders, discovery panel and celestial name tags.
- Source checks confirm the scale constants, Moon orbit, zoom limits, movement-target collision and camera collision code are present. This is source verification only; no live browser/device test has been performed.
- Next: user should refresh the GitHub Pages site after deployment and check scale, spacing, camera clearance and whether collision boundaries feel too restrictive or allow any clipping.


## Loading-screen startup fix (2026-12-30)
- User reported the site was stuck on the loading screen.
- Root cause found in `index.html`: the asteroid belt and Sun corona referenced `ORBIT_SCALE` / `BODY_SCALE` before their `const` declarations. JavaScript's temporal dead zone threw a `ReferenceError` during module startup, preventing the animation loop and loading-screen dismissal from running.
- Moved both scale constant declarations above the first use (before the celestial-body and asteroid-belt setup) and removed the later duplicate declaration. No visual values or scene behaviour were changed.
- Source change committed to `main`; live browser execution has not been independently verified. Refresh the GitHub Pages site after deployment.


## Follow-up loading-screen fix (2026-12-30)
- User reported the first loading fix did not resolve the issue. Reinspection showed the prior move was still too late: `BODY_SCALE` is referenced by the Sun corona setup before the `bodies` array, and `ORBIT_SCALE` by the asteroid belt. Both references remained before the declaration.
- Moved `ORBIT_SCALE` and `BODY_SCALE` immediately after the Three.js module import, before any scene, corona, asteroid-belt, or planet setup. Removed the later declaration. Visual values remain unchanged.
- The previous diagnosis was incomplete; this corrects the earliest references. Source commit made; browser runtime still not independently tested.


## Planet orbit speed reduction (2026-12-30)
- User said the planets were moving too quickly and were difficult to catch/approach.
- Reduced every planetary revolution speed to 10% of its previous value while keeping orbit radii, planet sizes, directions, and spin speeds unchanged.
- Reduced Moon's orbit speed around Earth to 10% as well.
- This is a source change only; no live browser/runtime test has been performed. User feedback is needed to judge whether the new pace feels right.
- `index.html` commit: `d30e740e11e388a6b1cda3d860e6e80bec715165`.


## Planet narration uploads (2026-12-30)
- User uploaded ten narration audio files to `assets/audio/`: `Mars.wav`, `Mercury.wav`, `Venus.wav`, `Jupiter.wav`, `Neptune.wav`, `Saturn.wav`, `Pluto.wav`, `Moon.wav`, `Sun.wav`, and `Uranus.wav`.
- Repository listing confirms all ten files are present. No `Earth` voice recording is present yet; Earth remains planned as the user's own voice.
- `assets/captions/` currently contains only `.gitkeep`; no caption data has been uploaded.
- Audio playback and caption synchronization are not yet implemented in `index.html`. Next implementation decision: whether narration should start automatically when a planet's discovery panel opens, and whether captions should appear in sync.

## Final Marathi-English planet dialogue captions (2026-12-30)
- User supplied and explicitly approved the exact spoken dialogues for Mars, Mercury, Venus, Jupiter, Neptune, Saturn, Pluto, Moon, Sun, and Uranus. This is now the authoritative caption source; do not use the older English drafts in `AUDIO_SCRIPTS.md` as caption text.
- Only dialogue sentences are included. Planet headings, voice names, style descriptions, and other metadata are excluded.
- Created `assets/captions/planet-messages.json` in commit `31bffda7f5127641512d24fad4ae5c2a74526887`. Each dialogue is split into ordered caption beats, preserving the user's wording and sequence.
- The JSON currently contains dialogue text only. Per-line start/end timestamps have deliberately not been guessed; accurate synchronization still requires timing each beat against its corresponding WAV recording.
- The ten existing narration files remain `Mars.wav`, `Mercury.wav`, `Venus.wav`, `Jupiter.wav`, `Neptune.wav`, `Saturn.wav`, `Pluto.wav`, `Moon.wav`, `Sun.wav`, and `Uranus.wav`. Audio playback and caption display are not yet wired into `index.html`.
- Next: inspect the current `index.html`, then implement narration playback and caption progression using the saved dialogue data. For precise line timing, inspect/listen to the WAV files and assign actual beat timings rather than treating character-count estimates as exact.

## Planet narration playback and first-pass captions wired in (2026-12-30)
- Updated `index.html` in commit `01f10eb7e23bc957e5fa7dbf579d6a9621f02e12`.
- When one of the ten recorded planets is selected, the matching capitalized WAV file is loaded from `assets/audio/<Planet>.wav`, playback starts, and the matching dialogue line is displayed in the existing discovery panel.
- Selecting another body or closing the panel stops the previous narration. The locked Earth panel does not start narration. Earth still has no personal voice recording.
- Caption progression currently uses an estimated allocation based on each line's word count across the full audio duration. This is an initial approximation, not word-level or manually verified synchronization; pauses and speaking-rate variations can cause drift. Exact sync needs per-line timestamps checked against each recording.
- The captions are sourced from `assets/captions/planet-messages.json`, containing only the exact user-provided dialogue lines.
- Source commits are complete, but no live browser/audio playback test has been performed. After GitHub Pages deploys, test one short and one long narration on mobile and desktop; report missing audio, captions, or timing drift. Do not describe timing as exact until reviewed.

## Earth finale concept discussion (2026-12-31; proposed, not yet implemented)
- User clarified the intended Earth finale: after visiting all other planets, selecting/reaching Earth triggers a cinematic crash/descent towards Earth with sound effects; after landing, the camera settles into a first-person view of sitting on a mountain and gazing at a sky full of stars; then the user's personal voice message plays while captions appear two lines at a time.
- Proposed sequence for discussion: Earth unlock → fast atmospheric descent with growing wind/re-entry audio and camera vibration → controlled landing impact with brief camera shake/dust/debris → settle into a seated eye-level mountain view → short quiet pause → personal voice narration with two-line caption pairs changing in sync.
- Design guidance discussed: make it a dramatic controlled landing rather than destructive explosion; fade/duck music under the personal voice; use subtle star movement and gentle caption fades; do not reintroduce a visible character.
- This is a design proposal only. No finale code, terrain, landing animation, sound effects, first-person camera transition, personal voice audio, or two-line caption timing has been implemented. The user is still discussing the animation before implementation.
- Existing exploration remains third-person-only. The finale may temporarily switch to a first-person seated camera without restoring the character model.


## Earth finale environment choice (2026-12-31)
- User selected option B for the post-landing mountain scene: a high rocky mountain above the clouds, with a night sky.
- Preserve the agreed first-person seated eye-level viewpoint; do not show a character body. The sky should clearly read as nighttime and be filled with stars. This is a design decision only; no code or assets have been implemented.

## Earth finale animation production approach (2026-12-31)
- User asked whether they need to supply the animated scene or whether it will be created. Decision: build the finale directly in the existing Three.js website using procedural scene elements and animation; no user-supplied pre-rendered animation is required.
- Planned procedural sequence remains: cinematic descent toward Earth with atmospheric/cloud pass and sound design; controlled landing with camera shake and dust; first-person seated viewpoint on a rocky mountain above clouds beneath a clearly nighttime, star-filled sky; then the user's personal voice with two caption lines at a time.
- No implementation has started. Sound assets and the user's Earth voice recording may still need to be supplied or selected later; the visual animation itself can be authored in the site.

## Standalone Earth cinematic preview added (2026-12-31)
- User requested an independently testable second space containing only Earth; clicking Earth should start the cinematic descent/landing animation. The preview must explore PBR materials, soft shadows, HDRI lighting, planar reflection, volumetric-style cloud/fog effects, particles, and color grading.
- Created `earth-preview.html` on `main` in commit `2e9e9fa7ecc05450039dd4dcc86a4a9d3cb4739b`.
- Preview opens with a single clickable Earth in dark space. Clicking Earth triggers an animated approach/descent, atmospheric/cloud pass, fade transition, and reveal of a first-person mountain-above-clouds scene beneath a star-filled night sky. It has no character model and does not modify the main `index.html` experience.
- Rendering features authored: MeshStandardMaterial PBR-style Earth/rock surfaces, soft shadow mapping, Poly Haven HDRI environment load with procedural environment fallback, Three.js Reflector planar mirror, layered animated procedural cloud shader and fog, star/dust/firefly particles, ACES tone mapping, bloom and custom color-grading pass.
- Important limitations: cloud layers are procedural volumetric-style approximations rather than a full ray-marched volumetric renderer; Earth map is a procedural stylised texture, not a satellite-derived high-resolution map; external HDRI loading depends on network/CORS availability. This is a first visual prototype, not yet browser-tested. Do not claim the animation or effects are verified until the user opens it on their device.
- Preview URL after GitHub Pages deploys: `https://bunnywaslost.github.io/Newyear/earth-preview.html`.
- Next: user should open the standalone preview, tap Earth, and report visual/animation issues. Refine this separate page before integrating any agreed finale elements into the main site.

- Preview refinement: fixed reversed GLSL vignette smoothstep edges and added a brief controlled camera-impact vibration near the end of the descent. Commit: `4e2b498be5f7d9acf7a802e2bc9d266b4e73daa9`.


## Standalone preview link troubleshooting (2026-12-31)
- User reported a 404 when opening the standalone Earth preview URL. Verified that `earth-preview.html` exists at the repository root on `main` and is readable through the GitHub connector (current blob SHA at verification: `3d7ae9eb16f58475f202bace667653dfbcbf4ecc`).
- The expected GitHub Pages URL remains `https://bunnywaslost.github.io/Newyear/earth-preview.html`. The 404 is therefore not caused by a missing source file; likely causes include Pages deployment not yet publishing the latest commit or a Pages publishing-source/configuration issue. Live deployment could not be independently verified from this environment.
- Next: user should retry the exact URL after a hard refresh / a short wait. If it still returns 404, inspect GitHub repository Settings → Pages and the latest Pages deployment status before changing the site code. Do not recreate or rename the preview file without evidence that the Pages configuration requires it.


## Earth preview animation runtime bug fixed (2026-12-31)
- User reported that the standalone preview displayed no animation. Inspection of `earth-preview.html` found that the render loop referenced three undefined identifiers (`starLayers`, `shaftUniforms`, and `distantBeamMaterial`) left over from an earlier effect experiment. This caused a JavaScript `ReferenceError` on the first animation frame and stopped all rendering/interaction.
- Removed those stale references from the animation loop while retaining the active cloud shader time and color-grading updates. Commit: `30a41c44980fc7d4b681c94fa54eb6640bb23150`.
- This is a source-level fix only; browser execution and the full click-to-descent sequence have not yet been independently verified. User should hard-refresh the standalone preview and test tapping directly on the Earth.


## Above the Clouds: Night environment upgrade (2026-12-31)
- User requested a deeper, more atmospheric procedural mountain-night scene in the standalone `earth-preview.html`, while preserving the existing camera framing, HUD text, and the “TAP EARTH TO BEGIN THE DESCENT” click interaction.
- Replaced the flat ridge shapes with four dense procedural terrain layers (foreground, near ridge, mid-range and distant peaks), using deterministic seeded fBm/noise, computed vertex normals, vertex-colour rock/snow variation, moonlit directional lighting and exponential distance fog.
- Rebuilt the bottom-left boulder as a displaced faceted icosphere with procedural rock texture/bump detail and a dark contact-shadow disc.
- Added a small ridge village of low-poly cabins with warm emissive windows, point lights and gentle breathing flicker; added thin animated procedural valley-mist sheets.
- Added a vertical indigo-to-near-black sky dome with faint procedural nebula/Milky-Way banding, three star-depth layers with varied colour/size and subtle twinkle, a multi-stop moon halo and faint horizon haze.
- Added tweakable controls in the `ENV` object inside `earth-preview.html`: `terrainSeed`, `fogDensity`, `villageCount`, `warmGlowIntensity`, and `starCount`.
- Preserved the existing camera positions/look targets, HUD elements, Earth raycast click-to-start interaction, and descent/reveal phase timings. The changes are isolated to the environment revealed after descent.
- Commits: environment upgrade `95704feaa8c6a61b475b7d63563ba12e6c7c99af`; follow-up ensuring village-light and star animation continues after reveal `3a8d5589e43122ccaa538a05413d304c0e218f01`.
- Source-level changes only. No live browser or GPU test has been performed; check the preview after GitHub Pages deploys, especially mobile performance, terrain silhouette, cabin visibility and shader compilation.


## Earth preview transition and performance follow-up (2026-12-31)
- User reported the standalone preview froze after the descent/crash and asked to remove the bright light around Earth to reduce lag.
- Root cause found in the reveal/finale animation: it referenced `nightStars`, but that variable no longer existed after the starfield was rebuilt as `starLayers`. The resulting ReferenceError stopped the render loop at the transition. Replaced the stale reference with `starLayers[0]`.
- Removed the blue additive atmospheric shell around Earth (the visible glow layer) entirely.
- Reduced renderer pixel-ratio cap from 1.7 to 1.25 and shadow-map resolution from 2048 to 1024 to reduce preview GPU load.
- Updated `earth-preview.html` in commit `0201116c93cf46b0dd50161cf6d32e3053121c9a`.
- Source inspection confirms no remaining `nightStars` references and no Earth atmosphere-shell mesh. This is not a live browser test; confirm the transition and performance after deployment.


## Earth preview mountain, rock and parallax refinement (2026-12-31)
- User requested visual fixes to the standalone Earth preview while preserving the night sky, stars, moon and warm village lights.
- Updated `earth-preview.html`:
  - Reworked the four terrain depth layers (far range, mid range, near ridge and foreground ledge) with higher, more separated silhouettes, stronger cool value contrast and wider coverage to keep peaks readable through reduced distance fog.
  - Repositioned the village cabins to sit at varied depths and terrain-derived elevations on the near/mid ridge shelf instead of a straight floating row. Kept the warm emissive windows and point-light flicker.
  - Replaced the valley mist's hard-edged rectangular appearance with a procedural radial/vertical alpha falloff and softer, smaller mist sheets.
  - Darkened the foreground boulder, reduced its metal/emissive response, increased procedural bump detail, moved it inward/up, and adjusted its contact shadow. Reduced broad blue fill/rim lighting and moonlight intensity to avoid cyan/white washout.
  - Added clamped, smoothed pointer and device-orientation parallax with increasing movement by depth: sky/moon slowest, then far terrain, mid terrain/village, near ridge and foreground rock strongest. Movement is deliberately bounded to protect scene edges.
- Source commits: visual refinement `c88a199db1f4b94f1e7c6283fd043e3d06980203`; follow-up parallax time-scope fix `00c77e511c9ca6aa65bdf881635f941517672b08`.
- Source checks confirm the radial mist shader and parallax function are present and the parallax time variable is passed explicitly. No live browser/GPU test has been performed; verify the deployed preview on desktop and mobile after GitHub Pages updates.


## Earth preview post-crash landscape visibility fix (2026-12-31)
- User reported that after the crash/descent, the reveal was only black sky and stars, with the mountain landscape not visible.
- Updated `earth-preview.html` to make the mountain layers occupy a more visible vertical range and extend across the camera view: raised the far and mid ranges, lifted the near ridge and foreground ledge, and widened/deepened the terrain layers.
- Reduced reveal-stage exponential fog from 0.0055 to 0.0019 so distant silhouettes are not swallowed by haze, and lowered the camera look target to frame the ridgelines rather than mostly sky.
- Increased cool moonlight slightly to give terrain readable edge/value separation while retaining the existing night sky, stars, moon and warm village lights.
- Corrected the finale parallax call to pass its elapsed time argument explicitly (avoids undefined-time values during the finale).
- Source commit: `694456ac4aea00f7459509a96635f0192de61f2c`. Source-level checks only; no live browser/GPU test performed.


## Earth preview sky framing and caption placement (2026-12-31)
- User requested that the post-descent night sky occupy roughly the upper half of the screen, leaving a clear area for the personal message text.
- Updated `earth-preview.html`: moved the finale caption overlay from the bottom to the upper sky (28vh desktop, 25vh mobile), widened it slightly and improved text shadow for readability. Raised the reveal/finale camera look target from y=0.35 to y=4.5 so the framing favours open sky while retaining the mountain landscape in the lower portion. The transition, reveal and finale camera look targets were all updated consistently.
- Source commit: `57e7bdc76eb4d15aa3bd7b8c450ad540d9b4cb9a`. Source-level edit only; visual framing still needs confirmation in the deployed browser preview.


## Assets fonts directory (2026-12-31)
- Created the `assets/fonts/` directory in the GitHub repository using an empty `.gitkeep` placeholder so Git tracks the otherwise-empty folder. Commit: `9b8357ee25f4e980f5ca084b4d43f9b039415eca`.


## Caption presentation and proximity interaction update (2026-12-31)
- User requested the uploaded font archive be used for all planet captions and the Earth personal message, captions to reveal in animated 2–3-word groups rather than a whole line at once, and planet selection to require getting close to the planet. Desktop hover should give a white glow only when the planet is within interaction range.
- Located the uploaded archive in the repository at `assets/fonts/pixel-game.zip` (7,859,409 bytes). Browsers cannot use a ZIP as a font directly. Added `.github/workflows/extract-caption-fonts.yml` to extract supported font files into `assets/fonts/extracted/` and commit them. The workflow was triggered by the workflow-file commit and was still running at the time of this note; extracted font filenames/family have not yet been confirmed, so the actual font-face URL still needs to be wired after extraction.
- Updated `index.html`:
  - Caption presentation now creates animated word spans in groups of up to three words, with a short staggered pop/fade-in per word. The existing audio-time progress is used to advance through the groups; exact phoneme/word timing is not claimed.
  - Added a custom font-family placeholder (`KasturiCaptions`) to the planet caption CSS so the extracted font can be connected once its actual file is known.
  - Added a white additive outer glow for each planet, hidden by default.
  - Added a proximity gate based on distance from the invisible explorer target to each planet. Click/tap raycasts now consider only planets inside their access range; Saturn gets a wider allowance for its rings.
  - Desktop pointer hover checks the same proximity gate and shows the white glow/cursor only for an accessible planet. Mobile interaction remains tap-based, without a hover-only affordance.
  - Updated control hints to tell the user to move close to a planet before interacting.
- Updated `earth-preview.html` so the existing post-descent caption also appears in animated 2–3-word groups and uses the same `KasturiCaptions` font-family placeholder.
- Commits: main interaction/caption update `d95fa7d3fa0bd2c9d1ef0d56c092208d9c646ba0`; Earth caption animation `408d8534bd8af39bb8686390c5ffd82538c980cb`; font extraction workflow `7a84d22cc28fa190267faaf74a9e80f865448e68`; caption word-splitting regex correction `6d9d820856c05ce770470635320a672f6b9c0f53`.
- Source changes have not been browser-tested. Next: confirm the extraction workflow completes, wire the actual font file(s) to `@font-face` for both pages, then test proximity thresholds and word-group pacing on mobile and desktop.


## Pixel Game caption font embedded and interaction hover follow-up (2026-12-31)
- The font extraction workflow completed successfully. The archive contains `Pixel Game.otf` and `Pixel Game Extrude.otf`; the regular face was selected for captions. The font's 1001Fonts licence permits embedding in a personal-use web/mobile application, but does not permit commercial use or distributing the font as a downloadable file.
- Font metadata inspection showed the Pixel Game face supports Latin/basic extended glyphs (roughly U+0020–U+00FF plus selected symbols) and does **not** include Devanagari glyphs. The CSS uses `KasturiCaptions`; English/Latin words render in Pixel Game, while Marathi Devanagari characters automatically fall back to the next font in the stack. If the user wants Marathi characters in the same pixel style, a separate Devanagari-capable font is required.
- Embedded the regular OTF as an inline data URL in the styles of both `index.html` and `earth-preview.html`, rather than publishing a separate extracted OTF file. The extracted OTF files are removed from the committed assets; the EULA text remains in `assets/fonts/extracted/`. The original uploaded ZIP remains at `assets/fonts/pixel-game.zip`.
- Font embed/normalization workflow commit: `a4273c0`; follow-up hover tracking commit: `0b92234b4e5e25ea8f96382d6179a654a6338731`.
- Follow-up hover fix: desktop hover is now re-evaluated during animation frames while the explorer moves, so the white availability glow can appear when the user approaches a planet even if the mouse pointer stays still. Leaving the canvas clears the glow and cursor state.
- Current source state: planet captions and Earth preview captions use the Pixel Game font where glyphs exist, and 3-word animated groups; planet click/tap and hover are proximity-gated. The actual Earth personal voice/message is still not integrated into the main experience; the standalone Earth preview currently demonstrates only its placeholder caption.
- No live browser interaction test has been performed. Next: user should test movement toward/away from planets and the caption appearance on mobile/desktop. Confirm whether the Pixel Game style remains readable at the caption size; if not, reduce its size or switch to a legible Devanagari-capable display font for Marathi text.

- Follow-up correction: fixed the Earth preview caption tokenizer to split on whitespace correctly (rather than a literal backslash-s sequence). Commit: `c431a6cb67d8a049a8a832e838b7ce9fd7231ec0`.

- Caption grouping refinement: planet dialogue chunks are now kept to two or three words (when a sentence has a four-word remainder, it is split into 2+2 rather than 3+1). The standalone Earth preview now cycles through all words in its placeholder caption as sequential animated 2–3-word groups rather than showing only the first three. Commits: `4e1cee5e522970b8e8fe132c09c6e1a43b4832ea` and `99d95a416893d64da8df9b3acab3cd0fed5126d9`.


## Planet accessibility regression fix (2026-12-31)
- User reported that no planet was accessible after the proximity gate was introduced.
- Diagnosis from source: the interaction threshold was only `max(18, bodyRadius + 12)` while the invisible explorer target starts at (0, -1.8, 55), and the visible camera starts at (0, 18, 68). At the initial scene position, even the nearby Venus was outside the original 18-unit threshold. The gate also measured only the invisible explorer target, which can differ substantially from the visible camera position.
- Fixed `index.html`:
  - Interaction now uses the nearer of the visible camera and invisible explorer target to calculate distance to each planet.
  - Base interaction radius increased to 34 world units, with larger bodies receiving additional range (`bodyRadius + 26`; Saturn gets `bodyRadius + 30`).
  - Click/tap and white hover glow still share the same proximity gate, so distant planets remain inaccessible.
- Commit: `fe05266f1771884c23c99780b9a92c48f2b83c0c`.
- Not yet live-browser tested. The initial camera position should now place Venus within interaction range; further planets become available as the user approaches them.


## Desktop centre-dot mouse controls (2026-12-31)
- User requested removing the desktop cursor and replacing it with a fixed white dot at screen centre. They want to aim by moving the mouse freely, without holding the left mouse button and dragging; interaction should happen by placing the centre dot over a nearby/accessibly glowing planet and clicking.
- Updated `index.html`:
  - Added a small fixed white centre dot with a subtle glow.
  - Desktop click on the canvas enters Pointer Lock; while locked, the cursor is hidden and mouse movement freely rotates the camera without holding a button.
  - Clicking again while pointer-locked raycasts from the screen centre and opens the planet only if it passes the existing proximity gate.
  - The white planet availability glow now follows the centre aim ray rather than the physical cursor position.
  - Preserved the existing touch drag/tap and pinch controls on coarse-pointer devices.
- Commit: `384648706b30f90175610c89148b5b31fbb75e8d`.
- Source-level edit only; browser testing and live deployment have not been verified. Desktop users may need to click once to enter pointer-lock mode; Escape releases it.


## Centre reticle and FPS-style mouse control follow-up (2026-12-31)
- User reported the centre reticle was not visible and the normal cursor remained visible. They want game-like controls: WASD movement, mouse movement rotates the view without holding a button, and a centre white dot is the aiming point for selecting accessible planets.
- Follow-up source fix in `index.html`:
  - Made the reticle styling explicit both in CSS and inline styles, with high z-index and forced visibility.
  - Hide the desktop cursor globally over the page/canvas, not only after pointer lock.
  - Increased mouse-look sensitivity slightly; mouse movement continues to rotate only while pointer lock is active.
  - Kept the first click as the browser-required gesture to enter pointer lock; once locked, mouse moves freely and clicks select the object under the centre dot. Browser security does not permit a website to force pointer lock on initial load without a user gesture.
  - Touch controls remain unchanged.
- Commit: `fc4c3fe96c9b3e280643d19ae45f9704e564cb6f`.
- Not browser-tested; live Pages deployment not verified.


## Desktop mouse-look direction correction (2026-12-31)
- User reported that moving the mouse left made the view/aim response feel reversed, with the same issue on the other directions.
- Reversed both desktop mouse-look axes in `index.html`: horizontal mouse movement now adds to camera yaw, and vertical mouse movement subtracts from camera pitch. WASD movement, centre reticle, pointer-lock selection, proximity gating and mobile touch controls were left unchanged.
- Source commit: `03d44d744b467350cc629e8cb0ed960acea87c2a`.
- Source-level change only; no live browser test or Pages deployment confirmation. Verify after GitHub Pages deploys.


## Separate photorealistic planet preview — 2026-12-31
- User approved making every celestial body look realistic and requested a separate preview space. Do not replace or modify the main index.html experience during this visual review.
- Created standalone planet-preview.html, served at https://bunnywaslost.github.io/Newyear/planet-preview.html. It is an independent Three.js scene with a starfield, lit textured spheres, subtle atmospheric rims, Saturn rings, orbit paths, slow orbital/spin motion, mouse/touch orbit controls, click-to-focus, and a bottom selector for all 11 bodies.
- Preview uses NASA 3D Resources image textures where available: Venus, Earth, Moon, Mars, Jupiter, Saturn, Neptune, Pluto. NASA source paths are from nasa/NASA-3D-Resources.
- Mercury, Uranus and Sun use Solar System Scope maps (CC BY 4.0) because the checked NASA texture repository did not expose matching global maps for those bodies. The preview shows per-body source attribution when a body is selected.
- If a remote texture fails, that preview body uses a procedural colour fallback and the map status reports the fallback. This fallback is only for preview resilience, not the intended final realism.
- Important quality caveat: these are mapped spheres with lighting and atmospheric treatment, not downloadable NASA GLB planet meshes. Several gas-giant maps are representative/composite atmospheric maps; do not describe every map as a literal current photograph or scientific-grade global survey. JPL notes some global maps are stitched, enhanced, or representative of changing atmospheres.
- Main site remains unchanged. Next: user reviews the separate preview; then tune texture quality/lighting/planet details based on feedback before porting selected renderer changes into the main experience.


## Realistic surface maps integrated into the main solar-system scene (2026-12-31)
- User approved transferring the realistic mapped surfaces from the separate preview into the main experience for all eight planets, the Sun, Moon and Pluto.
- Updated `index.html` to load the corresponding NASA 3D Resources surface maps where available and Solar System Scope maps for the Sun, Mercury and Uranus. Maps are applied as equirectangular textures inside the existing custom planet shaders; the current procedural shading/detail remains blended in and remains the fallback if a remote map fails.
- Preserved the existing scene-light objects and intensities, Sun corona/glow/shafts, nebula and starfield, Saturn ring treatment, planet scale/orbits, camera and movement, proximity-gated click/hover interaction, HUD, captions and narration. The separate `planet-preview.html` remains unchanged.
- Main-site source commit: ca56d63d70c66dfbb157e9ae6823278c56eba30e. Texture loading and shader wiring were checked in source; no live browser/WebGL test or deployed Pages verification has been performed. Verify map loading/CORS and visual brightness after GitHub Pages publishes.


## Moon brightness and keyboard sprint (2026-12-31)
- Adjusted only the Moon's material response: its mapped surface is gently lifted with a Moon-only gamma/brightness correction and a slightly higher material ambient floor. No scene light objects or light intensities were changed; other bodies keep their previous material response.
- Added keyboard sprint: holding Shift while pressing W/A/S/D raises movement speed from 8.5 to 13.5 units/second (about 1.6×). Releasing Shift returns to normal speed. Existing movement smoothing, direction, collision handling and mobile controls are unchanged.
- Source commit: d9dc7f549ae10ba744c4b8df815a721567a864d7. Changes checked in source; live browser/WebGL behaviour not independently tested.


## Camera sensitivity controls and sprint speed update (2026-12-31)
- Added a compact Camera settings control to the main `index.html` HUD. Its sensitivity slider ranges from 0.5× to 2.5× (default 1.0×) and updates live.
- The setting applies to desktop pointer-lock mouse look, mobile touch-drag look, and the mobile look-stick yaw. The selected value is saved in local storage on the current device and restored on the next visit.
- Increased Shift + W/A/S/D sprint speed from 13.5 to 20 world units/second. Normal movement remains 8.5 units/second; releasing Shift returns to normal.
- Main source commit: 7a686be0321cfd90b71aa56f977c4b9e639008d4. Source checks confirm the setting is wired to all three camera-look paths, persistence is present, and sprint is set to 20. No live browser or mobile-device test has been performed.


## Loading screen startup fix (2026-12-31)
- User reported the main site was stuck on the loading screen after the camera-sensitivity/sprint update.
- Root cause found in the latest `index.html`: the sensitivity initialization had been inserted with the two literal characters `\\n` between JavaScript statements instead of an actual line break. This is an invalid JavaScript token and prevents the entire module from parsing, so scene initialization and the loading-screen dismissal never run.
- Replaced that literal sequence with a real line break. No UI, visuals, sensitivity behaviour, movement speed, or controls were otherwise changed.
- Remaining literal backslash-n sequences in the HTML source after this correction: 1 (checked; inspect separately if any are intentional string escapes).
- Fix commit: 1e302a903e275eca0cd4c314e575c3132628f8b9. Source-level correction only; live browser rendering has not been independently tested.

- Follow-up verification found a second literal `\\n` separator in the same inserted initialization block; corrected it as well in the subsequent commit. The entire camera-sensitivity setup is now separated by real JavaScript line breaks.
- Final source commit: a050c7cb26e6be00cb53c79f1371e97e9c455ded.


## Uploaded night scene integrated after Earth crash in preview (2026-12-31)
- Found the user's uploaded file at `assets/images/above_the_clouds_night.html` (40,006 bytes). It is a standalone 2D canvas animation showing an above-the-clouds night landscape, with subtle mouse/touch parallax, optional snowfall, and pause/play controls.
- Updated only `earth-preview.html`: the existing Earth approach/descent and impact sequence remains first. After the landing fade and 2.2-second reveal hold, the preview loads the uploaded HTML in a full-screen iframe and fades it in. The previous Three.js mountain scene/HUD is hidden once the iframe finishes loading.
- The uploaded HTML asset itself is not modified. Main `index.html` is untouched. The iframe uses the relative GitHub Pages path `./assets/images/above_the_clouds_night.html`.
- Preview source commit: bbc06fa403e454be4a001ac546f19ce7f384a44b. Source wiring checked; actual visual transition and GitHub Pages deployment not independently browser-tested.


## Updated above-the-clouds scene asset selected for Earth preview (2026-12-31)
- User asked to use the second file in `assets/images`, `above_the_clouds_night (1).html`, instead of the earlier `above_the_clouds_night.html` asset.
- Updated only `earth-preview.html` so the post-crash full-screen iframe loads `./assets/images/above_the_clouds_night%20(1).html`. The Earth approach/descent/impact sequence and the rest of the preview remain unchanged. Neither image-folder asset was edited; the main `index.html` remains untouched.
- Preview source commit: 7afb63282aa6ae1a0b3f3978dcb0aa0c7cf46b58. Source path replacement checked; no live browser visual test or GitHub Pages deployment confirmation has been performed.


## After-crash scene visibility fix (2026-12-31)
- User reported that the post-crash night scene disappeared. Inspection found literal backslash-n characters in the CSS immediately before the `#afterCrashScene` rules, preventing the iframe's full-screen and visible-state styling from being parsed as intended.
- Replaced those malformed separators with real CSS line breaks. Hardened the iframe load transition to explicitly reveal the full-screen iframe and hide the Three.js renderer after the selected `above_the_clouds_night (1).html` asset loads. The scene remains the final phase; no automatic return to the previous preview scene is added.
- Only `earth-preview.html` changed; the image asset and main `index.html` remain untouched.
- Preview source commit: a6cfaf156d3f40566d662c646c6aa176324961d2. CSS and transition source checks passed. Live browser rendering and GitHub Pages deployment are not independently verified.


## Remove the intermediate Earth-preview scene after crash (2026-12-31)
- User reported that the old Three.js mountain scene appeared briefly after the crash before the uploaded night-scene HTML replaced it.
- Root cause: the iframe was assigned its source only after a 2.2-second intermediate reveal phase, so the old Three.js finale rendered while the new HTML document loaded.
- Changed only `earth-preview.html`: preload `assets/images/above_the_clouds_night (1).html` in the hidden iframe from page startup; at the end of the crash/descent sequence, immediately show that iframe, hide the Three.js canvas and preview UI, and stop the Three.js render loop. Removed the intermediate reveal phase and delayed iframe load. The selected asset and main `index.html` remain unchanged.
- Preview source commit: 956a6b3ece3c850ceff9a1bd29e14cedcf8a2253. Source checks confirm preloading, direct scene switch, removal of delayed reveal, and stopped Three.js rendering. Live browser transition and GitHub Pages deployment have not been independently tested.


## Roman Marathi captions and experimental preview animation (2026-12-31)
- User requested Romanized Marathi (Latin script only; no Devanagari) captions across the main site and the Earth preview, retaining the existing Pixel Game / `KasturiCaptions` font.
- Converted all 10 planet caption dialogue arrays in `assets/captions/planet-messages.json` to Roman/Latin script. Main `index.html` already loads this shared JSON and renders its animated 2–3-word caption chunks using `KasturiCaptions`; no main-site layout or font changes were needed.
- Updated only the caption test area in `earth-preview.html`: added an automatically looping experimental Roman-Marathi sample caption before the crash, retained the same `KasturiCaptions` font, increased preview text size to 27–40px on desktop and 25–31px on mobile, and added a small experimental label. The sample is hidden when the final uploaded night-scene iframe takes over.
- Caption JSON commit: b21c393b89d3bd951c02278629af33ae7488aaeb. Preview commit: 20e98402668d0e69adac96ee5d0e941dfd5ca076. Source changes checked; visual rendering and live deployment not independently tested.


## Personal message caption in Earth preview (2026-12-31)
- Replaced the experimental placeholder caption in `earth-preview.html` with the user's exact message, displayed in the existing animated 2–3-word caption style and Pixel Game font: “Hey Kastu, kay kartes, kashi ahes? Jevlis ka?”
- The change is limited to the standalone Earth preview; the main `index.html`, planet dialogue captions, font styling, and post-crash scene are unchanged.
- Preview source commit: 4776560b4fab45d416e323f3d698c951f9aad6c7. Source replacement checked; live visual rendering and GitHub Pages deployment have not been independently verified.


## Show personal message during post-crash night scene (2026-12-31)
- Moved the animated Roman-Marathi message out of the pre-crash preview. It now starts only when the crash/descent sequence completes and the uploaded above-the-clouds night scene takes over.
- The caption is rendered as a parent-page overlay above the full-screen scene iframe (z-index 31 above iframe z-index 30), using the existing Pixel Game font and animated 2–3-word chunks. The experimental label stays hidden; the message remains visible over the night scene.
- Only `earth-preview.html` changed; the night-scene asset and main site remain untouched.
- Preview source commit: 3abc63b21820c87b90dc46cbc738b7cffce14275. Source wiring checked; live browser timing/overlay rendering and GitHub Pages deployment have not been independently verified.


## Main-site cinematic planet visits and gift collection (2026-12-31)
- Reframed the initial explorer spawn far outside the solar-system centre (z=520) with a wide opening camera view intended to show the planetary family at first glance. WASD forward movement now advances toward the system; sprint remains Shift + WASD at 20 units/second, normal speed 8.5.
- Selecting an accessible planet exits pointer lock, reveals the cursor and runs a 1.15-second camera-focus transition to centre the planet. The narration card appears after the transition; movement is paused while the planet speaks.
- Simplified the card to the centred planet name, prominent animated caption area, Play Again, Volume On/Off and “Explore the Rest Universe”. The return control stays hidden until the narration completes once (except the locked-Earth guidance message).
- Captions follow audio progress using weighted 2–3-word chunks and frequent playback-time updates. On audio completion the caption becomes “HAPPY NEW YEAR” and remains until replay. Timing is duration-proportional; no word-level timestamp data exists yet.
- Added a light Web Audio echo path (85 ms delay, low feedback and quiet wet mix), with a volume mute toggle and dry-audio fallback.
- Added a persistent 5×2 colour-coded inventory for the ten non-Earth gifts. Each gift animates from the bottom of the screen into its matching slot when the final dialogue line begins; collection is stored locally and replay does not duplicate gifts.
- Existing planet models, mapped textures, scene lights/intensities, orbit animation, proximity-gated interaction, caption source, camera sensitivity and separate preview pages are retained. Main source commit: da45489f5ec380a608640d19009edb0adf546319. Source wiring and replacement anchors checked; live browser/WebGL/audio testing and GitHub Pages deployment have not been independently verified.

- Follow-up source fix: gift-flight timing now keys off the relevant spoken gift phrase where that phrase appears in the dialogue. For Earth, which has no current WAV or caption-array entry, the fallback message exposes replay/return controls instead of leaving the card stuck. Follow-up source commit: b33405ec87677bbbcdac0d63ef066435d5f71b65.

- Gift cue fallback hardening: if a caption array does not contain the expected gift name, the animation now uses the start of the final dialogue line rather than triggering at the beginning. Source commit: 0fd869269612c5d179846c5aae0fc8f197fd7cba.


## Adjust starting distance between Neptune and Pluto (2026-12-31)
- User said the previous opening position at z=520 was too far away. Moved the invisible explorer spawn to z=290, between Neptune's 267-unit and Pluto's 312-unit scaled orbital radii, and moved the initial camera from z=572 to z=342 to preserve its 52-unit follow offset.
- No planet positions, orbit paths, lighting, movement speeds, camera controls, proximity rules, narration, inventory or card behaviour changed.
- Main source commit: f1c846db28ec79f3290bfc7b5ed3f8874e910322. Source coordinate replacement verified; no live browser framing test or GitHub Pages deployment confirmation.


## Increase sprint travel speed (2026-12-31)
- Increased Shift + WASD sprint speed from 20 to 35 world units/second (+75%) to make interplanet travel faster. Normal movement remains 8.5 units/second; camera sensitivity and other movement behaviour are unchanged.
- Main source commit: 1f0fdad5f50d2fd85c724fe341c3a5fc219b88ed. Source speed value verified; actual planet-to-planet travel duration varies with planetary orbital positions and has not been measured in a live browser.


## Saturn-orbit opening position and Sun-facing camera (2026-12-31)
- Replaced the previous fixed opening spawn with a position on Saturn's orbital radius, calculated on the side opposite Saturn's current orbital phase so Saturn begins far from the explorer.
- Set the initial camera yaw toward the Sun and positioned/oriented the camera immediately at the intended third-person follow offset, avoiding an initial frame pointed in the old direction.
- Planetary orbits, Saturn's orbit, scene lighting, movement/sprint, sensitivity, collision, proximity gating, planet interactions, narration, inventory and separate preview pages are unchanged.
- Main source commit: dd2a30cab95dbca588138603a9a622b63275058e. Source coordinates and camera initialization were checked; no live browser framing test or GitHub Pages deployment confirmation has been performed.


## Camera-relative movement direction fix (2026-12-31)
- Replaced yaw-derived WASD movement vectors with horizontal forward/right vectors derived from the camera's actual world orientation each frame. W follows the visible camera-forward direction, S moves backward, D moves screen-right, and A moves screen-left.
- The same basis applies to the existing mobile movement pad. Sprint (35 units/sec), normal speed (8.5 units/sec), camera look, spawn position, orbits, lighting, proximity gating, and planet interactions are unchanged.
- Main source commit: b4a898b0f20674036af02d947149f63da1320a0a. Source change verified; no live browser input test or GitHub Pages deployment confirmation has been performed.


## Opening camera direction correction (2026-12-31)
- User reported the opening camera still faced exactly away from the Sun. Reworked only the initial camera setup in `index.html`: place the camera radially outside the explorer on Saturn's orbit, aim it at the explorer/Sun line, then derive the follow rig's yaw and pitch from the camera's actual world-forward vector. This avoids relying on a separately guessed yaw sign and keeps the first follow-camera update consistent with the visible opening orientation.
- Saturn-orbit spawn, planetary positions/orbits, scene lighting, movement, sensitivity, proximity gating, planet interactions, narration, inventory, and preview pages are unchanged.
- Main source commit: c0e1a2c5e7b826c96f212cd5e4b486b9f89dc5ae. Source-level replacement checked; no live browser framing test or GitHub Pages deployment confirmation has been performed.


## Flip opening camera to opposite side (2026-12-31)
- User reported the opening still looked opposite and suggested the camera was behind the explorer rather than at the intended viewing side. Flipped the initial follow-camera yaw by 180 degrees and recalculated its initial position on the opposite side of the explorer, while keeping the camera aimed at the explorer. This is a deliberate opposite-side camera test; it changes the opening viewpoint, not the Saturn-orbit spawn or Sun position.
- Movement, camera sensitivity, scene lighting, planet positions/orbits, proximity gating, planet interactions, narration, inventory and preview pages are unchanged.
- Main source commit: a64f89f12e99d637bb97d2f390434578621ec9f6. Source-level change verified; live browser camera framing and GitHub Pages deployment have not been tested.

## Planet card positioning, planet tracking and revisit controls (2026-12-31)
- Lowered the narration card from the exact vertical centre to a lower-centre position (42% bottom anchor), retaining responsive sizing and existing caption layout.
- Fixed the conversation camera framing: at selection, store a stable viewing direction relative to the planet and keep the camera at a safe distance while continuously tracking the planet's current orbital position. This prevents the planet drifting behind/out of the camera during narration; no character model was added.
- Added a visible, clickable Reset progress control in the header. It asks for confirmation, then clears discovered-planet progress and collected gifts, resets the discovery counter and redraws the inventory. Camera sensitivity remains saved.
- Changed the return-button rule: on a planet's first visit, “Explore the Rest Universe” remains hidden while its narration plays and appears when narration ends. On later visits, it is available immediately during narration. Play Again also treats the planet as already discovered. Audio fallback/error states retain an available return control.
- Main source commits: c17ab1f650d2511b43fdd84e06582592cc05176e and 32af185ea35ea50f95080a198887a79c96b1bf6c. Source-level replacements and control wiring checked; no live browser, orbital camera or audio playback test has been performed.

## Planet conversation camera — opposite-side diagnostic (2026-12-31)
- User reported the selected planet still appears to move behind the camera during the conversation and suspects the rear-view orientation.
- Changed only the focus-camera side: the direction vector is now inverted so the camera deliberately moves to the opposite side of the selected planet, while still looking directly at it and tracking its orbital position. This is a diagnostic orientation test, not a final camera redesign. No character model added.
- Source commit: 447e919033512d2c3ebfafc34ad7b3ee68f84001. Source-level replacement verified; visual behaviour must be checked in browser.



## Correct planet focus side and keep third-person camera as the only view (2026-12-31)
- User reported that selecting a planet still sent the camera to the far/opposite side, and returning to exploration pulled/threw the camera around.
- Corrected the focus direction: the cinematic camera now remains on the same side of the selected planet as the current exploration camera, rather than using the inverted direction that moved it to the opposite side.
- Added a 0.7-second eased camera return when “Explore the Rest Universe” is clicked. It transitions from the planet conversation framing back to the existing third-person follow-camera position instead of abruptly snapping.
- Removed the redundant “Third-person view” status label and its styling. There is no view-mode switch; the existing third-person follow camera remains the default and only exploration camera. No character model added.
- Main source commits: 62468e274816c64ee3525f6b502e3c4b3687a2da and 523b8e33ce37ffd86cbc89c7e3ff08eeb2665494. Source-level changes checked; live camera behaviour and GitHub Pages deployment have not been independently browser-tested.


## Keep planet conversation camera on its current side (2026-12-31)
- User reported that the camera still swung to the opposite side when selecting a planet. Removed the focus-camera orbit/offset calculation entirely. The selected planet is already under the centre aiming dot, so the cinematic now keeps the camera at its exact current world position and only eases its orientation toward the planet, then tracks the planet's orbit from that fixed camera position. This prevents a camera-side flip or a move around the planet during the conversation.
- Third-person follow-camera and the existing eased return to exploration are retained. No view switch or character model is added.
- Main source commit: bba58d602a3103a0a2e0c1a2a5da043f10213686.
- Source-level replacement checked; live browser camera behaviour and GitHub Pages deployment have not been independently tested.


## Freeze camera and selected body during planet entry (2026-12-31)
- User reports the focus movement still appears to swing from the opposite side (now from the left). Removed all focus camera rotation/translation. On click, preserve the exact camera position and quaternion; hold the selected body's orbital position during the 1.15-second focus transition and narration so it stays at the clicked screen position. The focus transition is now a timing gate for the card/audio, not a camera move.
- Third-person exploration resumes through the existing return transition. No view switch or character model.
- Main source commit: b8600c36426bcc17a0849e0e9e1f1cbcf5cbe597.
- Source-level checks only; no live browser/GPU test.


## Keep selected planet visible above narration card (2026-12-31)
- User reported that with the camera frozen, the selected planet disappeared behind the narration card. Kept camera position and quaternion fixed, but now project the selected planet to the upper-middle screen area at the same camera depth when focus begins, then hold that screen-space position throughout the narration. This keeps the planet visible above the lower-centre card without rotating or translating the camera. The selected planet returns to normal orbital updates after leaving the conversation.
- Main source commit: 2b3fc1aa311035b59bc1ee275b002713a938871a. Source-level replacement verified; live browser/WebGL rendering and GitHub Pages deployment have not been independently tested.


## Restore cinematic planet zoom and immediate narration (2026-12-31)
- Replaced the artificial screen-space planet relocation with a smooth 0.95-second dolly-in toward the selected planet. The planet remains in its real 3D world position, its orbital movement pauses during the conversation, and its mesh continues rotating behind the card. The camera eases forward and gently aims at the selected body; it does not jump to the opposite side or teleport the planet.
- Narration now starts directly in the selection click handler while the zoom runs; the card appears when the zoom completes. Caption timing remains tied to audio playback. Locked Earth guidance remains silent.
- Main source commit: 039839ff0397d5214474c5c17123c0adc8e3166a. Verified the source replacements and control flow only; live browser camera framing, audio autoplay and GPU performance have not been independently tested.


## Switch exploration camera to first-person eye view (2026-12-31)
- User clarified that the exploration camera must look from the explorer's own eyes, not from behind or in front of a character. Replaced the third-person orbit offset with a first-person camera positioned at the explorer's eye height (1.6 units above its position).
- Initial view now faces inward toward the Sun from the explorer's spawn point. Mouse/touch yaw and pitch drive the camera's gaze; WASD movement continues to use the camera's actual forward/right direction. Removed the third-person camera collision push so the lens stays at eye position. The existing cinematic planet dolly and return-to-exploration transition remain.
- Main source commit: af76e709f4c579d29c2132e28c1879089a160e90. Source-level replacements checked; live browser/WebGL framing and deployed behaviour have not been independently tested.


## Rotate initial view and correct vertical movement stick (2026-12-31)
- Rotated the first-person camera's initial yaw 180 degrees to the left from its previous starting direction.
- Fixed the mobile movement pad's vertical axis: pushing the left movement stick upward now moves forward rather than backward. Kept the right look/fly pad's vertical ascent control unchanged.
- Main source commit: 120814be141d05143fb919a6e20f53ca9928b86b. Source-level replacements checked; live touch-device behaviour has not been independently tested.


## Make laptop WASD movement follow full camera direction (2026-12-31)
- User clarified the site is for laptop use. The previous movement code flattened the camera-forward vector to the horizontal plane, preventing W/S movement from following vertical look direction.
- Removed that flattening: W/S now move along the full 3D camera forward/back vector, so looking up and pressing W ascends, and looking down and pressing W descends. A/D remain horizontal strafing perpendicular to the view. Desktop mouse vertical-look handling is unchanged: moving the mouse upward raises camera pitch.
- Main source commit: 901f6056abe70f7e06b31e9f9104849622dc851f. Source-level replacement checked; live browser movement has not been independently tested.


## Apply vertical camera-forward movement to explorer position (2026-12-31)
- User reported vertical movement remained unchanged after the prior camera-forward movement update. Source inspection found the actual omission: `camera.getWorldDirection()` produced a 3D forward vector, but movement integration applied only its X and Z components; explorer Y was never updated by WASD.
- Added a smoothed vertical movement velocity derived from the camera-forward Y component and W/S input, and applied it to explorer Y with the existing vertical bounds. Looking upward + W now changes altitude upward; looking downward + W changes altitude downward. A/D remain horizontal strafe; Shift sprint and separate fly input remain intact.
- Main source commit: fce9bf943d7ba81818d41113b9848309c7d10cd9. Source-level checks confirm the Y velocity is calculated and integrated. Live browser movement and GitHub Pages deployment are not independently tested.


## Align WASD movement with fixed-centre mouse aim (2026-12-31)
- User confirmed the white aiming dot must remain fixed at screen centre; mouse movement rotates the camera around that centre point. Mouse-up increases camera pitch (looks up), mouse-down decreases it (looks down).
- Removed the dependency on `camera.getWorldDirection()` for WASD movement because it reads the camera's interpolated quaternion and can lag behind the current mouse yaw/pitch. The movement forward vector is now calculated directly from the same `cameraYaw` and `cameraPitch` used to aim the camera. That shared vector drives both the camera aim and W/S movement, including its vertical Y component. A/D remain horizontal strafing.
- Mouse input remains pointer-lock relative motion; `movementY` is subtracted from pitch so upward mouse movement raises the view. The centre dot remains fixed.
- Main source commit: a2fdb4447e8a0ea57d482a03f38a092d14a602ff. Source-level replacement verified; live browser behaviour and deployment have not been independently tested.


## Revert experimental movement-direction calculation (2026-12-31)
- User reported that all movement directions became incorrect after the experimental change that calculated WASD direction directly from yaw/pitch. Reverted that experimental movement vector to the prior `camera.getWorldDirection(movementForward)` implementation while retaining the vertical Y velocity calculation and fixed-centre dot / mouse pitch input.
- Main source commit: d906a44398708e6a23edd17d36412f8256f612ed. Source-level rollback verified; live browser behaviour not independently tested. Further diagnosis should isolate mouse-look orientation from movement axes rather than change both together.


## Invert vertical mouse-look input for testing (2026-12-31)
- Swapped only the vertical mouse delta sign in the pointer-lock mousemove handler: camera pitch now adds `e.movementY * 0.0028 * cameraSensitivity` instead of subtracting it. Thus mouse-up should look down and mouse-down should look up, the exact inverse of the previous behaviour.
- Horizontal mouse yaw, fixed centre aiming dot, WASD movement vectors/integration, sprint, camera follow, and all planet interactions are unchanged. This is an isolated mouse-look sign test.
- Main source commit: 7ed1dc7555fc289b366095275e727985387a7828. Source expression replacement verified; live browser behaviour and GitHub Pages deployment have not been independently tested.


## Add left camera turn after planet focus (2026-12-31)
- Preserved the existing 0.95-second planet dolly/focus animation and all movement/mouse-look code unchanged.
- After the dolly finishes, camera smoothly rotates 180 degrees left around world-up over 0.65 seconds. The audio card reveal callback runs only after this turn finishes, so the card appears facing the reversed view. Existing narration still starts at click as before.
- Applies to the planet focus callback, including the locked-Earth guidance state. No WASD, vertical movement, sprint, mouse delta, or camera sensitivity logic was changed.
- Main source commit: 6ca1658dc19f942fb710ac521792e313f7c920be. Source-level edit verified; live camera framing, audio timing, and Pages deployment have not been independently tested.


## Increase planet narration caption readability (2026-12-31)
- Increased the main planet-dialogue caption font from 20–27px to 28–36px, widened the narration panel from 560px to 640px, and increased caption vertical space so the larger animated 2–3-word chunks remain comfortably readable on laptop screens. Preserved the Pixel Game font, caption wording, chunk animation/timing, audio, camera and movement controls.
- Main source commit: 89585c76d4001adc0bd5502859c748e9c03f78d1.
- Source CSS replacement verified; no live browser visual test or GitHub Pages deployment confirmation.


## Integrate Earth cinematic finale into the main experience (2026-12-31)
- Connected the unlocked Earth selection in `index.html` to the existing standalone `earth-preview.html` cinematic. Earth remains locked until all ten non-Earth bodies are discovered; the existing Earth focus/dolly and 180-degree camera turn run first, then a full-screen finale overlay loads the Earth scene.
- Added an `autostart=1` query mode to the preview so it begins its Earth descent automatically when opened inside the overlay, without requiring a second click. The preview then performs its existing atmospheric descent and reveals the above-the-clouds starry mountain night scene.
- The main solar-system page and all movement/mouse-look code remain unchanged apart from the Earth-selection handoff. The finale is a one-way ending in this implementation; returning to the universe/reset behaviour has not been added.
- The existing preview caption remains the personal Romanized line `Hey Kastu, kay kartes, kashi ahes? Jevlis ka?`; no Earth voice recording or synced audio is present, so this integration does not add spoken narration or claim audio synchronization.
- Main source commit: 1f2bbfa145e6bd40685e346cf01d176810bcbef4. Preview source commit: 425ba1eb6745c545c1f14f64329ba6c6f8c5f8a2. Source-level insertion checks passed; no live browser, iframe autoplay, shader, or GPU test has been performed.


## Expand exploration bounds and outer universe (2026-12-31)
- Expanded laptop flight/exploration bounds: horizontal X/Z range from ±350 to ±1200 units; vertical Y range from -1.8..28 to -500..500 units. Both camera-forward WASD flight and the look-pad vertical input use the expanded vertical limits.
- Expanded the enclosing nebula shell from radius 285 to 900 so the outer planets, including Pluto at its 220 × 1.42 orbit radius, remain inside the visible universe backdrop. Expanded star-field spread and vertical distribution, and camera far clipping from 1200 to 5000 so the enlarged environment remains visible.
- Preserved orbit radii, planet positions, camera look/mouse sensitivity, movement speeds, focus animation, and Earth finale integration. This is a bounds/background expansion, not a change to planetary spacing.
- Source-level replacement checks passed. No live browser or visual rendering test has been performed.

## Keep the existing solar-system Earth through the crash transition (2026-12-31)
- Earth selection now runs the same close-in focus animation but skips the post-focus 180-degree camera turn, so the camera remains facing the original Earth from the main solar-system scene.
- The Earth overlay is transparent during the crash approach. It loads earth-preview.html?aftercrash=1 in a mode that hides its duplicate 3D Earth and renderer; the original main-scene Earth remains visible and spinning underneath.
- After the existing 5.85-second crash-transition interval, the existing above-the-clouds night scene is revealed and the Romanized personal caption begins. The post-crash environment itself is unchanged.
- Other planets retain their existing 180-degree camera turn and focus behaviour. Movement, planet geometry, orbit spacing, and normal planet narration are unchanged.
- Main source commit: 70d9c2652929202215b1a67ea4550709e2066e3b. Preview source commit: 54d8614415939d10f7f9177db5cd7a7418c5933a. Source-level replacements verified; no live browser visual test performed.

## Replace Earth white-screen handoff with continuous crash dive (2026-12-31)
- Earth selection now transitions from the original solar-system Earth directly into a camera crash dive. The existing 0.95-second Earth focus is followed by a 4.25-second eased camera flight through the same Earth, with subtle impact shake and a fade to dark; no duplicate replacement Earth is used during the crash.
- Only after the crash completes does the main page load the existing above-the-clouds night scene. The post-crash scene is revealed after its embedded scene finishes loading, then the personal Romanized message starts 2 seconds later.
- Removed the old 5.85-second transparent-iframe waiting period that left the screen blank while no crash animation was actually running. Other planet focus, camera movement, WASD, mouse-look and narration behaviour are unchanged.
- Main source commit: 027b32a69948926fc28aa7b71ac48f82ffb99e42. Preview source commit: 14a8a41389af1e85d01c8cc25349c453cc2846ab. Source-level replacement checks passed; no live browser/GPU/iframe test has been performed.

## Earth transition camera orientation correction (2026-12-31)
- Earth-only focus now preserves the camera's exact starting quaternion for the entire focus move; it does not use the normal planet look-at rotation or the 180-degree turn.
- Earth crash movement follows the camera's forward direction toward the Earth, while the camera orientation stays fixed through the dive. Other planets retain their existing focus and 180-degree turn behaviour.
- Main source commit: 3d62ffbb30a7bdaf1133a9e26854e9b8d2d2eeec. Source-level checks passed; no live browser test performed.
## Earth surface stop and immediate finale scene (2026-12-31)
- Corrected the Earth crash path to aim directly at Earth's centre and stop the camera 1.25 world units outside the body's collision radius; the camera no longer flies through Earth to the far side. Camera orientation and all non-Earth movement/focus behaviour remain unchanged.
- Preloads the post-crash preview while the crash animation is running. The above-clouds night scene is revealed as soon as its embedded scene finishes loading after impact; the personal caption is separately triggered by the parent page and begins 2 seconds after the scene is visible. The 2-second delay no longer holds back the scene.
- Main source and preview source updated; source-level checks only, not live browser/WebGL testing.

## Earth finale atmosphere, return control and normal movement speed (2026-12-31)
- User checked all planets and reported that caption/audio synchronization is the only remaining planet issue. Do not change planet visuals or interactions. Precise sync remains blocked until the ten planet WAV recordings are available for timestamp alignment; current duration-weighted chunk timing is only approximate. Request the ten WAVs together in a ZIP for alignment.
- Changed normal WASD movement speed from 8.5 to 12 world units/second. Shift sprint remains 35 units/second; camera look, movement direction, smoothing, bounds and other controls are unchanged.
- Removed the Earth preview's introductory/status overlay text (brand, Earth headline/subtitle, tap hint, status and experimental label). Kept the actual animated sample caption content and the above-the-clouds night scene intact.
- Added a “Return to Space” control over the post-crash Earth finale. It hides the finale overlay and transitions the camera back to the existing solar-system explorer position; it does not erase discovered planets or collected gifts.
- Source edits: `index.html` and `earth-preview.html`. Source-level replacements checked; live browser behaviour and GitHub Pages deployment still need user verification.

## Planet caption timing update using supplied recordings (2026-12-31)
- Received and inspected the user's ZIP containing all ten planet WAV recordings: Jupiter, Mars, Mercury, Moon, Neptune, Pluto, Saturn, Sun, Uranus and Venus. All are mono 24 kHz recordings, approximately 42–63 seconds each.
- Updated `index.html` so each narration track is analysed from its actual decoded waveform. Caption progress now follows detected voiced/speech-active intervals rather than advancing uniformly through total file duration; pauses hold the current caption instead of consuming its timing. Existing 2–3-word caption chunks, audio playback, gift cue and fallback behaviour are retained.
- This is pause-aware, waveform-derived synchronisation, not forced word-level speech alignment. The runtime has no available speech-recognition/forced-alignment model, so exact phoneme/word timestamps cannot honestly be claimed; residual timing drift within continuous spoken phrases may remain.
- Main source commit: 7e6293ffaf77eeac022558a83a6ad614e882975d. Source-level checks passed; live browser playback still needs user verification.


## Fix main-site loading failure fallback (2026-12-31)
- The main loading overlay was only removed at the end of the Three.js startup module. The module depended on a single jsDelivr import, so if that CDN failed the page could remain on the loading screen indefinitely.
- Replaced the single import-map dependency with a direct Three.js module import that falls back from jsDelivr to unpkg. If both CDNs fail, the loading screen now displays a clear connection/retry message rather than appearing to load forever.
- Main source commit: 8cd13156f2331a6028e0332f4e74cb8038fc2573. This is a source-level resilience fix; live GitHub Pages loading and browser/network behaviour have not been independently verified in this environment.


## Main loading screen presentation (2026-12-31)
- Replaced the previous loading copy with the exact three-part message: “Whole Universe Wants to Say Something”, an animated loading bar, and “To YOU”.
- Raised the loading overlay above all page controls so the gift inventory, camera settings, header and other interface elements remain covered during startup and appear only after the loading overlay fades away. No planet, movement, narration, or finale behaviour changed.
- Main source commit: b84dadb7d296ee27de7fd20dbfa7080a3fb67be6. Source-level markup/CSS change only; live visual deployment has not been independently tested.


## Add audio-reactive sound wave below planet captions (2026-12-31)
- Added a horizontal, mirrored sound-wave visualizer directly beneath the planet caption text in each narration card. Its bars are symmetric around the centre and extend visually toward both ends.
- Connected a Web Audio analyser to the active planet narration track. The wave responds to the live audio waveform, and each caption-chunk change triggers a brief visual beat accent. It returns to a low resting line when narration ends.
- Kept existing caption wording/timing, narration audio/reverb, gift cue, card layout controls, planet visuals, camera and movement logic unchanged.
- Main source commit: 79693cf49fa0626eccc43b4c6b3915e6eafe3011. Source-level replacements verified; live browser playback and visual rendering have not been independently tested.


## Diagnose persistent main-site loading overlay (2026-12-31)
- User reported that the updated loading-screen design is visible, but the site never proceeds to the interactive universe. This indicates the page HTML/CSS is arriving, while the module startup is likely failing before the existing loading-overlay dismissal.
- Added early, non-module global handlers for JavaScript errors and unhandled promise rejections. If startup fails, the loading overlay now displays the error label and a truncated stack/message, plus a Refresh button, rather than remaining indefinitely on the decorative loading message.
- Main source commit: 863464ee276cad44029898d40092bab3e36eafd9.
- This is a diagnostic step, not yet the underlying startup fix. The next required evidence is the error text displayed on the loading screen after deployment.


## Fix startup syntax error (2026-12-31)
- Identified the exact parse failure in `index.html`: a literal backslash-n sequence had been inserted between the Return to Space click handler and the Reset Progress handler, making the module invalid JavaScript.
- Replaced that literal sequence with a real source newline. No feature logic or interaction behaviour was changed.
- Main source commit: 9f0009e643f8669a445ab2fdeb1de58a763ffd1f. Source-string checks confirm the malformed sequence is gone; live browser startup still requires user verification.


## Remove post-crash text overlay and reposition return control (2026-12-31)
- Removed the top cinematic label, top-right scene label, and bottom subtitle from `assets/images/above_the_clouds_night (1).html`. The above-clouds night environment and its existing subtle icon controls remain; this does not remove the personal animated caption rendered by `earth-preview.html`.
- Repositioned the main-site `Return to Space` button from top-centre to top-left (24px desktop inset, 14px small-screen inset).
- Main source commit: 3439bfdbc5f62ecfa291a9decc3e4b4f42f63fd2. Preview-scene asset commit: e3dd07422211ee91de9698490448391326976918. Caption sync was not altered: current caption timing is based on voice-activity detection plus proportional word counts, not actual word timestamps, so it can still drift. Accurate alignment requires per-phrase/word timestamps from the ten recordings; this needs a forced-alignment/transcription pass rather than another visual timing tweak.

## Integrate exact planet caption timestamps and personal Earth voice message (2026-12-31)
- Added `assets/captions/planet-caption-timestamps.json` from the user's Gemini output: all 10 planets and 369 timestamped caption chunks. Main-site narration now displays each supplied chunk directly from its start/end timestamps instead of distributing captions by word count or waveform speech activity. Existing planet audio, gift cues, sound-wave visualizer, and card interactions are retained.
- Added `assets/captions/earth-message-timestamps.json` from the user's `My_VOICE.json`: 46 timestamped chunks. The post-crash Earth finale now loads the user's actual recording after the existing 2-second caption delay and synchronizes each caption chunk to the audio playback clock.
- Converted the uploaded `My_VOICE.wav` file, which was AAC audio in a misleading .wav container, into mono 48 kHz PCM WAV named `Earth.wav`. The user subsequently uploaded the converted file to `assets/audio/Earth.wav`; verified the repository blob SHA against the local file's Git blob SHA (`0d3f636ba3c2fa18d5a3e6bebb2a90fe9a720de2`), confirming the exact binary is present.
- JSON syntax, timestamp bounds/order, and source-level code replacements checked. Timestamp values are used as supplied and have not been independently re-aligned by listening to each source recording. Live browser/audio playback and deployed GitHub Pages behaviour have not been tested.

## Add subtle effects and ambient music to personal Earth message (2026-12-31)
- Applied audio processing only to the user's personal Earth finale voice recording in `earth-preview.html`; the ten planet narrations are unchanged.
- Set the voice path to 90% gain and added a subtle short delay/reverb return (115 ms delay, 13% feedback, 10.5% wet return) to add a little depth without a pronounced echo.
- Added a quiet, low-pass-filtered, sustained C-major ambient pad generated with Web Audio (no external music file required). It fades in gently and fades out when the voice recording ends; the voice remains the foreground element.
- Applied the same voice level/effects to the retry playback path. Browser playback and subjective mix balance still need user verification; source-level checks only.
- Preview source commit: 52941815931a37fa43d35b599a3263f2d097114c.

## Refine Earth voice tone and make ambient bed audible (2026-12-31)
- User reported that the prior ambient music was inaudible and the personal voice recording sounded too close to the microphone.
- Updated only the Earth finale voice chain in `earth-preview.html`: voice gain remains 90%; reduced low-frequency proximity buildup (190 Hz low shelf -3.8 dB), softened upper-mid presence (3.1 kHz -2.2 dB) and high-frequency edge (7.6 kHz -2.8 dB), and slightly increased the short room-like delay return.
- Raised the generated soft ambient pad level and made its fade-in explicitly resume the audio context on the voice playback event, addressing the likely suspended-context/inaudible-mix issue. The ambient pad is a gentle sustained chord, not a sourced music recording.
- Source-level checks passed. Actual sound and balance still need user listening; EQ can soften the close-mic impression but cannot fully recreate a naturally distant microphone recording.
- Preview source commit: 9e19810811daaefbd8e8a4fa996933437b8051af.

## Raise Earth finale background music to 50% (2026-12-31)
- Increased the generated ambient background pad's target Web Audio gain from 0.095 to 0.5 (50% linear gain) in `earth-preview.html`. The voice remains at 90% gain and its EQ/reverb chain is unchanged.
- Music fade-in timing and fade-out behaviour are unchanged. This is a source-level change; listen in the browser to confirm the subjective balance, since 50% gain may make the pad more prominent than the previous mix.
- Preview source commit: b8a7cebec1a8aa6b6c267f8ac13427d7fb0ea621.

## Add Earth finale replay control and post-message fireworks (2026-12-31)
- Added a `Play Again` button directly below `Return to Space` in the main finale overlay. It asks the embedded Earth preview to replay the personal Earth recording and its timestamp-synced captions without restarting the crash/scene transition. Returning to Space hides both controls.
- Added a celebratory fireworks canvas over the above-clouds night scene. Fireworks launch when the recording playback clock reaches 81.56 seconds, immediately after the supplied final `I love you.` caption interval ends; replay resets the fireworks so they launch again at the same moment.
- The existing voice processing, ambient music level, caption timing data, return-to-space behaviour, and planet interactions are otherwise unchanged.
- Preview source commit: 8507d4693870a6bfea3d51d0560c17a6d93921b6. Main source commit: 9f937917bc15962c634a0c0eeb03249ab472e331. Source edits applied; browser rendering, playback and fireworks timing still require user verification.

## Make Earth finale fireworks continuous and surface replay control (2026-12-31)
- Changed the post-`I love you.` fireworks from a single finite burst sequence to a continuous loop: new bursts are emitted throughout the finale scene until replay resets the effect or the user returns to space.
- Moved the `Return to Space` and `Play Again` buttons outside the finale iframe container so they are independent top-level controls above the embedded scene. Raised their stacking order and added explicit hidden-state CSS; Play Again remains directly below Return to Space.
- Replay still restarts the Earth voice recording and timestamped captions, and the fireworks reset so the sequence starts again after the final line.
- Main and preview source edits were applied together; source-level checks only. Live browser rendering and playback still require user verification.


## Add laptop touchpad camera controls (2026-12-31)
- Added desktop trackpad click-and-drag camera look on the main canvas, so Kasturi can rotate the view without a physical mouse. A drag suppresses the follow-up click so it does not accidentally select a planet.
- Added two-finger trackpad scroll camera look: vertical scroll tilts the camera and horizontal scroll rotates it. Ctrl + two-finger scroll retains a zoom gesture. Existing mouse pointer-lock look and mobile touch controls remain intact.
- Desktop tap/click without pointer lock now selects the planet at the centre aim point; no pointer-lock dependency for trackpad-only use.
- Source-level event-handler checks passed; actual device gesture behaviour still needs testing on Kasturi's laptop/browser. If the touchpad driver emits different gestures, adjust based on her device feedback.

## Restore free mouse-look without click-and-drag (2027-01-01)
- Removed the recently added desktop click-and-drag camera control, which required holding the left mouse button while moving and changed the earlier interaction.
- Restored the previous pointer-lock flow: click the canvas once to capture the pointer, then move the mouse normally without holding any button. A click while pointer lock is already active still selects the planet at the centre aim point.
- Kept the existing pointer-lock mouse sensitivity and vertical direction, keyboard flight, touchpad wheel gestures, planet focus, and other scene behaviour unchanged.
- Source-level checks only; actual browser pointer-lock behaviour should be confirmed on the target laptop/browser.


## Add soft ambient music and a separate space-volume control (2027-01-01)
- Added original, procedurally generated soft space ambience to the main solar-system exploration scene using the Web Audio API: a low, sustained harmonic pad with sparse, gentle high notes. No external music file or third-party song is used.
- Added a small fixed “Space Music: On/Off” button near the upper-right controls. It independently controls the space ambience; the existing planet narration volume button and narration audio graph are unchanged.
- Because browsers block autoplay, the ambient track begins after the first user interaction (mouse/touch/keyboard). The music fades out when the Earth crash/finale begins and fades back in when the user returns to the solar system.
- No planet geometry, orbit, captions, voice recordings, camera movement, controls, gifts, or Earth finale visuals were intentionally changed. Source-level checks only; actual sound balance and device playback still require browser listening.
