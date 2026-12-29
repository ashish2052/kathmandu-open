# Asset licences

Everything under `assets/` is named here. Code we wrote is MIT (see `/LICENSE`). Map footprints are OpenStreetMap, ODbL 1.0, © OpenStreetMap contributors, https://www.openstreetmap.org/copyright

## Poly Haven CC0 1.0

https://polyhaven.com/license — 1K JPG (phones load the same files scaled to 256 px in `assets/tex256/`), diffuse + OpenGL normal + ARM, file names `assets/tex/<id>_Diffuse.jpg`, `<id>_nor_gl.jpg`, `<id>_arm.jpg`.

| id | page |
| --- | --- |
| brick_wall_006 | https://polyhaven.com/a/brick_wall_006 |
| ceramic_roof_01 | https://polyhaven.com/a/ceramic_roof_01 |
| clay_roof_tiles_02 | https://polyhaven.com/a/clay_roof_tiles_02 |
| cobblestone_pavement | https://polyhaven.com/a/cobblestone_pavement |
| concrete_wall_001 | https://polyhaven.com/a/concrete_wall_001 |
| dark_planks | https://polyhaven.com/a/dark_planks |
| dark_wood | https://polyhaven.com/a/dark_wood |
| metal_plate | https://polyhaven.com/a/metal_plate |
| plastered_wall | https://polyhaven.com/a/plastered_wall |
| red_brick | https://polyhaven.com/a/red_brick |
| rusty_metal | https://polyhaven.com/a/rusty_metal |
| stone_tiles_02 | https://polyhaven.com/a/stone_tiles_02 |
| weathered_brown_planks | https://polyhaven.com/a/weathered_brown_planks |

Ground uses `cobblestone_pavement_Diffuse.jpg` on the Basantapur footprint only. Streets in `data/roads.json` are OpenStreetMap highway ways, same ODbL licence as the footprints.

Normal and roughness maps on the temples start loading after the first frames so the opening transfer stays smaller. Houses more than 150 m from the spawn import after the square is up.

## Own work

Temple meshes, house meshes, the sky gradient, canvas carvings, and `homes/_example/model.glb` are project geometry. The player (`client/body.js`) is an original rigged adult male with an original idle and walk. Default face morphs (glasses, jaw, nose, short dark hair) were tuned by eye. No photograph is shipped or used as a texture. No downloaded scan is in this repository.

## Guns (not under assets/; listed so the licence sits with the files)

Quaternius, CC0, via Poly Pizza. Flat colour, under 1,400 triangles.

| file | Poly Pizza | model |
| --- | --- | --- |
| attacks/pistol/pistol.glb | J3i9KDQ3kt | Pistol |
| attacks/ak47/ak47.glb | K2lXTYFSLC | Assault Rifle |
| attacks/sniper/sniper.glb | XCIC2Ae4Rb | Sniper Rifle |

## Engine

`vendor/three.module.js`, `vendor/addons/utils/BufferGeometryUtils.js`, and `vendor/addons/loaders/GLTFLoader.js` are three.js r170, MIT, https://github.com/mrdoob/three.js
