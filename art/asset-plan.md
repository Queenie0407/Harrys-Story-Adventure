# Harry's Ocean Rescue - 2D Asset Plan

- Viewport: responsive 16:9, logical 1600 x 900.
- Camera: fixed three-quarter/isometric island overview for the map; fixed front-facing stage camera for missions.
- Scene mode: baked_scene_mode for the island map and mission backdrops.
- World extent: one compact tropical island surrounded by open ocean; six clearly separated mission landmarks connected by a readable looping path.
- Actor scale: Harry displays at 220-300 px tall on desktop and 120-180 px on smaller screens.
- Harry footprint: visual ellipse about 42% of body width, bottom-center anchor.
- Route: built-in image_gen (`host_image`) because the shared generate2dmedia scripts are unavailable.
- Style: original Roblox-inspired low-poly 2.5D illustration; friendly Grade 5 classroom tone; chunky shapes; turquoise water; coral, yellow and leaf-green accents; no text inside generated art.
- Render order: ocean/sky, island terrain, landmarks, path, environmental props, characters, HTML interface.
- Interactions: six landmark buttons, animated mission selection, Harry buddy button, touch/mouse controls.
- Exits: each mission returns to the island map; mission completion unlocks visible restoration effects.
- Accessibility: high-contrast HTML labels sit outside generated images; generated art never contains essential instructions.

## Map landmarks

1. Story Cove - lighthouse and storybook pavilion.
2. Cleanup Pier - conveyor and sorting workshop.
3. Recycling Reef - five colorful recycling stations.
4. Green Market - reusable shopping and lunch gear.
5. Eco Academy - matching-card classroom pavilion.
6. Promise Peak - rainbow lookout and speaking stage.

## Sprite spec

- Name: Harry.
- Subject: brave young mouse ocean rescuer.
- Identity: warm gray-brown mouse, oversized round ears with pink interiors, large friendly dark eyes, small rounded muzzle, orange life vest over a teal shirt, teal shorts, tiny backpack, confident smile.
- Facing: front three-quarter toward camera.
- Finish: HD transparent cutout, low-poly 3D game illustration.
- Class: hero.
- Framing: full body, no cropped limbs, neutral standing/waving pose.
- Display: 240 px tall on desktop; bottom-center anchor.

