# Range Rover Sport 2018 — RootArx Driver ID Mapping & Material Recipes

- **Manba model fayli:** `range_rover_sport_2018.glb` (glTF 2.0 binary, 29,420,884 bayt)
- **Geometrik ko‘rsatkichlar:** 37 tugun (10 transform/guruh, 27 mesh), 14 material, 9 tekstura/rasm, 348,473 vertex, 523,344 uchburchak
- **O‘lcham (1 birlik ≈ 1 m):** uzunlik `4.870 m` (`X: -2.394 .. +2.476`), eni ko‘zgular bilan `2.172 m` (`Z: -1.419 .. +0.753`), balandlik `1.807 m` (`Y: 0.016 .. +1.823`), g‘ildirak bazasi `2.937 m`
- **Koordinata o‘qlari (world space):** `+X` old, `-X` orqa, `+Y` tepa, `-Z` chap, `+Z` o‘ng (markaziy `Z ≈ -0.334`)
- **Dvigatel qatlami holati:** RootArx Drive papkasi (`1-hv4t9w3m0C0FCUlJleiWPMAb6okhgUu`) HTTP 404 qaytargani uchun `composite_id` lar `CompositeIdRegistry` uchun deterministik `rrs18.<guruh>.<qism>.<node>` sxemasida berilgan; `driver` interfeysi ulanishlari (`CoreMeshBridge`, `MeshPhysicsDriver`, `MeshVisualSync`) shu ID larga to‘g‘ridan-to‘g‘ri bog‘lanadi.

---

## 1. Ierarxiya va Transform Tugunlari (`Scene Graph`)

| `node_idx` | `mesh_node_name` | `parent_node` | `composite_id` | `role / layer` | `core_bridge_notes` |
|---|---|---|---|---|---|
| 0 | `Sketchfab_model` | `<scene_root>` | `rrs18.root.model_root` | `transform_root` | Global Z-up -> Y-up matritsa aylantirish ildizi; fizika kolleksiyasi yo‘q |
| 1 | `root` | `Sketchfab_model` | `rrs18.root.container` | `transform_group` | Identik matritsa; bolalar guruhini birlashtiradi |
| 2 | `GLTF_SceneRootNode` | `root` | `rrs18.root.vehicle_origin` | `transform_rig` | Avtomobilning mahalliy koordinata boshi; `MeshPhysicsDriver` asosiy `RigidBody` markazi |
| 3 | `FL Wheel_24` | `GLTF_SceneRootNode` | `rrs18.wheel.fl.pivot` | `wheel_pivot` | Old chap g‘ildirak aylanish va rul burilish o‘qi (`[1.607, 0.428, -1.171]`, masshtab `1.6211`) |
| 5 | `Body_25` | `GLTF_SceneRootNode` | `rrs18.body.assembly` | `body_group` | Asosiy kuzov/optika/oyna yig‘masi ildizi (`[0.922, 0.864, -0.334]`, masshtab `1.6211`) |
| 23 | `BL Wheel_26` | `GLTF_SceneRootNode` | `rrs18.wheel.rl.pivot` | `wheel_pivot` | Orqa chap g‘ildirak aylanish o‘qi (`[-1.330, 0.428, -1.171]`, masshtab `1.6211`) |
| 25 | `BR Wheel_27` | `GLTF_SceneRootNode` | `rrs18.wheel.rr.pivot` | `wheel_pivot` | Orqa o‘ng g‘ildirak aylanish o‘qi (`[-1.330, 0.428, 0.506]`, masshtab `1.6211`) |
| 27 | `FR Wheel_28` | `GLTF_SceneRootNode` | `rrs18.wheel.fr.pivot` | `wheel_pivot` | Old o‘ng g‘ildirak aylanish va rul burilish o‘qi (`[1.607, 0.428, 0.506]`, masshtab `1.6211`) |
| 29 | `FR Brake_29` | `GLTF_SceneRootNode` | `rrs18.brake.fr.assembly` | `brake_pivot` | Old o‘ng tormoz supporti (aylanmaydi, rul bilan buriladi; `[1.607, 0.428, 0.506]`) |
| 33 | `FL Brake_30` | `GLTF_SceneRootNode` | `rrs18.brake.fl.assembly` | `brake_pivot` | Old chap tormoz supporti (aylanmaydi, rul bilan buriladi; `[1.607, 0.428, -1.171]`) |

---

## 2. Barcha Mesh Tugunlari — To‘liq ID Mapping va Material Retseptlari (27/27)

> Har bir `material_recipe` yig‘indisi aniq **100%** ga teng.

| # | `mesh_node_name` | `mesh_name` / `parent` | `composite_id` | GLB `material` | `verts` / `tris` | `material_recipe` (yig‘indisi 100%) | `role / layer` | `core_bridge_notes` (`CoreMeshBridge` / `MeshPhysicsDriver` / `MeshVisualSync`) |
|---|---|---|---|---|---|---|---|---|
| 1 | `Object_4` | `Object_0` / `FL Wheel_24` | `rrs18.wheel.fl.tire_rim_hub` | `[0] Tyre` | `10204` / `14555` | `C:38, H:8, Al:30, Fe:14, Si:6, S:2, Zn:2` | `rezina_va_metall_kompozit` | Aylanuvchi qattiq jism + shina elastik deformatsiyasi (`spin+steer`, radius `0.411 m`, eni `0.296 m`); `MeshVisualSync`: burchak tezligi va suspension offset sync |
| 2 | `Object_6` | `Object_1` / `Body_25` | `rrs18.body.exterior.shell_main` | `[1] Car_Paint` | `65532` / `116682` | `Al:86, Mg:3, Si:2, Fe:1, C:5, O:2, Ti:1` | `metall_laklangan` | Plastik deformatsiyalanuvchi kuzov (kuchli zarbada ezilish, sinmaydi); `clearcoat=1.0`, `metallic=0.856`, `roughness=0.0`; `MeshVisualSync`: dent displacement map + scratch roughness |
| 3 | `Object_7` | `Object_2` / `Body_25` | `rrs18.body.roof.rail_trim_left` | `[1] Car_Paint` | `167` / `220` | `Al:86, Mg:3, Si:2, Fe:1, C:5, O:2, Ti:1` | `metall_laklangan` | Qattiq jism (`Y: 1.719..1.763`, `Z: -1.044..-0.333`, chap tom molding/mahkamlagich); kuchli zarbada kuzovdan ajralish ehtimoli bor |
| 4 | `Object_8` | `Object_3` / `Body_25` | `rrs18.body.trim.plastic_primary` | `[2] Plastic` | `65532` / `87629` | `C:74, H:12, O:6, N:4, Si:2, Ti:2` | `plastmassa_tashqi` | Qisman deformatsiya + mo‘rt sinish (old/orqa bamper qismlari, arkalar, tom relsi asosi); `CoreMeshBridge`: zarba kuchida yorilish chegarasi |
| 5 | `Object_9` | `Object_4` / `Body_25` | `rrs18.bumper.front.grille_mesh` | `[2] Plastic` | `65533` / `91146` | `C:76, H:12, N:5, O:4, Si:3` | `plastmassa_panjara` | Old qism (`X: 2.019..2.440`, `Y: 0.425..1.029`); to‘qnashuvda birinchi bo‘lib sinadi va bo‘laklanadi; havo oqimi/radiator himoyasi |
| 6 | `Object_10` | `Object_5` / `Body_25` | `rrs18.body.trim.plastic_secondary` | `[2] Plastic` | `33143` / `47427` | `C:78, H:13, O:4, Si:3, Ca:2` | `plastmassa_himoya` | Pastki himoya plastiklari, orqa diffuzor, ustun qoplamalari (`Y: 0.265..1.724`); tirnalish va sinish (`detachable` chegara) |
| 7 | `Object_11` | `Object_6` / `Body_25` | `rrs18.glass.cabin.all_windows` | `[3] Glass` | `1878` / `3100` | `Si:34, O:46, Na:9, Ca:7, Mg:2, C:2` | `shisha_qoraytirilgan` | Old, yon va orqa oynalar birlashtirilgan (`X: -2.233..1.098`, `Y: 1.236..1.724`); mo‘rt sinish (o‘rgimchak to‘ri yoriq + sochilish); `opaque` (alphaMode=None) |
| 8 | `Object_12` | `Object_7` / `Body_25` | `rrs18.badge.accent.red_metal` | `[4] Red_Metal` | `72` / `72` | `Fe:62, Al:24, Cr:8, C:4, O:2` | `metall_emblema` | Qattiq jism (2 ta qizil aksent: orqa `X≈-2.30`, old `X≈+2.42`); yengil zarbada uchib ketuvchi detal (`detachable`) |
| 9 | `Object_13` | `Object_8` / `Body_25` | `rrs18.body.trim.metallic_chrome` | `[5] Metalic` | `11753` / `16102` | `Fe:70, Cr:18, Ni:8, C:2, Mn:1, Si:1` | `metall_xrom` | Qattiq jism (glushitel uchlari, molding, emblemalar, tutqichlar); yuqori aks ettirish (`roughness=0.049`); `MeshVisualSync`: deformatsiyaga minimal moyil |
| 10 | `Object_14` | `Object_9` / `Body_25` | `rrs18.aero.carbon.kit` | `[6] Carbon` | `13725` / `22380` | `C:82, H:6, O:7, N:4, Si:1` | `karbon_kompozit` | Qattiq lekin mo‘rt sinuvchi aero qismlar (kapot paneli, yon ko‘zgu qopqoqlari, yon jabralar); delaminatsiya va parchalarga bo‘linish |
| 11 | `Object_15` | `Object_10` / `Body_25` | `rrs18.mirror.side.glass_pair` | `[7] Mirror` | `856` / `1484` | `Si:32, O:44, Na:8, Ca:6, Ag:6, Al:4` | `shisha_kozguli` | Qattiq -> sinuvchi (2 ta yon ko‘zgu, 428v dan); `metallic=0.967`, `roughness=0.0`; `MeshVisualSync`: dinamik reflection probe / cubemap sync |
| 12 | `Object_16` | `Object_11` / `Body_25` | `rrs18.light.mirror_indicator.amber` | `[8] Yellow_Glass` | `98` / `124` | `C:72, H:6, O:18, N:2, S:2` | `shisha_polikarbonat_yoruglik` | Mo‘rt sinuvchi sariq burilish chirog‘i linzasi (2×49v); `MeshVisualSync`: blink emissive toggle |
| 13 | `Object_17` | `Object_12` / `Body_25` | `rrs18.body.frame.black_metal` | `[9] Black_Metal` | `29751` / `50508` | `Fe:93, C:2, Mn:2, Cr:1, Si:1, O:1` | `metall_qora` | Qattiq strukturaviy ramka va fara/stop ichki korpuslari (old `17465v`, orqa `11986v`, o‘rta `300v`); og‘ir zarbada egiladi |
| 14 | `Object_18` | `Object_13` / `Body_25` | `rrs18.light.headlight.led_emitter` | `[10] Head_Light` | `1008` / `1644` | `Al:48, Ga:14, N:14, Si:8, O:10, Cu:4, Au:2` | `yoruglik_manbai_led` | Old LED fara yadrosi (2×504v, `emissiveStrength=10.0`); qattiq, zarbada o‘chadi va sinadi; `MeshVisualSync`: beam/intensity toggle |
| 15 | `Object_19` | `Object_14` / `Body_25` | `rrs18.body.atlas.rear_calipers_and_emblem` | `[0] Tyre` | `6506` / `9142` | `Al:64, Si:8, Fe:14, C:7, Cr:3, Cu:2, Mg:2` | `metall_aralash_atlas` | Birlashtirilgan atlas mesh: orqa tormoz supportlari (2×2668v), old oval emblema (`909v`), orqa pastki aksentlar (`159v+102v`); qattiq jism (`RigidBody`) |
| 16 | `Object_20` | `Object_15` / `Body_25` | `rrs18.light.taillight.led_emitter` | `[11] Tail_Light` | `2130` / `2898` | `Al:44, C:20, O:14, Ga:8, P:6, In:4, Cu:4` | `yoruglik_manbai_led` | Orqa LED stop/gabarit moduli (2×1065v, `emissiveStrength=10.0`); zarbada o‘chadi; `MeshVisualSync`: brake/tail emissive intensity sync |
| 17 | `Object_21` | `Object_16` / `Body_25` | `rrs18.light.taillight.reflector` | `[12] Reflectors` | `2100` / `2544` | `C:62, O:16, H:6, Al:12, Si:4` | `yoruglik_reflektor` | Orqa fara ichki reflektor optikasi (2×1050v); sinuvchi ichki detal (`normalTexture` + `metallicRoughnessTexture`) |
| 18 | `Object_22` | `Object_17` / `Body_25` | `rrs18.light.lens.outer_transparent` | `[13] Trasnsparent_Glass` | `1812` / `3040` | `C:74, O:19, H:6, Si:1` | `shisha_shaffof_polikarbonat` | 4 ta shaffof linza (`alphaMode=BLEND`, `alpha=0.152`): 2 old fara (525v dan) + 2 orqa stop (381v dan); mo‘rt sinadi va ajraladi |
| 19 | `Object_24` | `Object_18` / `BL Wheel_26` | `rrs18.wheel.rl.tire_rim_hub` | `[0] Tyre` | `10204` / `14555` | `C:38, H:8, Al:30, Fe:14, Si:6, S:2, Zn:2` | `rezina_va_metall_kompozit` | Aylanuvchi qattiq jism + shina elastik deformatsiyasi (`spin`, radius `0.411 m`); `MeshVisualSync`: burchak tezligi va suspension sync |
| 20 | `Object_26` | `Object_19` / `BR Wheel_27` | `rrs18.wheel.rr.tire_rim_hub` | `[0] Tyre` | `10204` / `14555` | `C:38, H:8, Al:30, Fe:14, Si:6, S:2, Zn:2` | `rezina_va_metall_kompozit` | Aylanuvchi qattiq jism + shina elastik deformatsiyasi (`spin`, radius `0.411 m`); `MeshVisualSync`: burchak tezligi va suspension sync |
| 21 | `Object_28` | `Object_20` / `FR Wheel_28` | `rrs18.wheel.fr.tire_rim_hub` | `[0] Tyre` | `10204` / `14555` | `C:38, H:8, Al:30, Fe:14, Si:6, S:2, Zn:2` | `rezina_va_metall_kompozit` | Aylanuvchi qattiq jism + shina elastik deformatsiyasi (`spin+steer`, radius `0.411 m`); `MeshVisualSync`: burchak tezligi va suspension sync |
| 22 | `Object_30` | `Object_21` / `FR Brake_29` | `rrs18.brake.fr.caliper_body` | `[0] Tyre` | `2667` / `3811` | `Al:72, Si:9, Fe:12, Cu:4, Mg:2, C:1` | `metall_tormoz_support` | Qattiq jism (aylanmaydi, `FR Brake_29` bilan buriladi); `MeshVisualSync`: qizish (thermal emissive) sync |
| 23 | `Object_31` | `Object_22` / `FR Brake_29` | `rrs18.brake.fr.caliper_bolt` | `[5] Metalic` | `60` / `112` | `Fe:95, C:1, Cr:2, Mn:1, Mo:1` | `metall_mahkamlagich` | Qattiq jism (old o‘ng support shtifti/bolti); deformatsiyalanmaydi |
| 24 | `Object_32` | `Object_23` / `FR Brake_29` | `rrs18.brake.fr.caliper_bracket` | `[9] Black_Metal` | `289` / `568` | `Fe:94, C:3, Si:2, Mn:1` | `metall_tormoz_ramka` | Qattiq jism (old o‘ng support ushlagich/kolodka plitasi); deformatsiyalanmaydi |
| 25 | `Object_34` | `Object_24` / `FL Brake_30` | `rrs18.brake.fl.caliper_bolt` | `[5] Metalic` | `77` / `112` | `Fe:95, C:1, Cr:2, Mn:1, Mo:1` | `metall_mahkamlagich` | Qattiq jism (old chap support shtifti/bolti); deformatsiyalanmaydi |
| 26 | `Object_35` | `Object_25` / `FL Brake_30` | `rrs18.brake.fl.caliper_bracket` | `[9] Black_Metal` | `300` / `568` | `Fe:94, C:3, Si:2, Mn:1` | `metall_tormoz_ramka` | Qattiq jism (old chap support ushlagich/kolodka plitasi); deformatsiyalanmaydi |
| 27 | `Object_36` | `Object_26` / `FL Brake_30` | `rrs18.brake.fl.caliper_body` | `[0] Tyre` | `2668` / `3811` | `Al:72, Si:9, Fe:12, Cu:4, Mg:2, C:1` | `metall_tormoz_support` | Qattiq jism (aylanmaydi, `FL Brake_30` bilan buriladi); `MeshVisualSync`: qizish (thermal emissive) sync |

---

## 3. Birlashtirilgan Sub-Klasterlar (Tashqi / Fizika Bo‘linishi Uchun)

GLB faylida alohida mesh sifatida ajratilmagan, ammo geometrik klasterlash orqali aniqlangan asosiy sub-qismlar:

| Asl tugun (`mesh_node_name`) | Sub-klaster `composite_id` | Vertices | Chegaraviy zona (World `[X / Y / Z]`) | Qism tavsifi | `material_recipe` (100%) | `core_bridge_notes` |
|---|---|---|---|---|---|---|
| `Object_11` | `rrs18.glass.windshield.front` | `565` | `X: 0.20..1.10` | Old oyna (lobovoy) | `Si:34, O:46, Na:9, Ca:7, Mg:2, C:2` | Sinuvchi laminatsiyalangan oyna; `MeshVisualSync` yoriq maskasi |
| `Object_11` | `rrs18.glass.side.doors_quarters` | `836` | `X: -1.60..0.20` | Yon eshik va orqa burchak oynalari | `Si:34, O:46, Na:9, Ca:7, Mg:2, C:2` | Maydalanib sochiluvchi temperlangan oyna |
| `Object_11` | `rrs18.glass.rear.tailgate` | `477` | `X: -2.23..-1.60` | Orqa bagaj oynasi | `Si:34, O:46, Na:9, Ca:7, Mg:2, C:2` | Temperlangan oyna, zarbada sinadi |
| `Object_14` | `rrs18.aero.carbon.hood_center` | `4675` | `X: 1.09..2.41, Y: 0.86..1.28` | Kapot markaziy karbon paneli / havo tuynugi | `C:82, H:6, O:7, N:4, Si:1` | Kapot bilan birga deformatsiya / delaminatsiya |
| `Object_14` | `rrs18.aero.carbon.mirror_cap_l` | `3583` | `X: 0.41..0.66, Z: -1.42..-1.20` | Chap ko‘zgu karbon qopqog‘i | `C:82, H:6, O:7, N:4, Si:1` | Ajraluvchi (`detachable`) yon qism |
| `Object_14` | `rrs18.aero.carbon.mirror_cap_r` | `3583` | `X: 0.41..0.66, Z: 0.54..0.75` | O‘ng ko‘zgu karbon qopqog‘i | `C:82, H:6, O:7, N:4, Si:1` | Ajraluvchi (`detachable`) yon qism |
| `Object_14` | `rrs18.aero.carbon.fender_vent_l` | `942` | `X: 0.99..1.27, Z: -1.27..-1.24` | Chap qanot karbon jabra | `C:82, H:6, O:7, N:4, Si:1` | Qattiq dekorativ qism, zarbada sinadi |
| `Object_14` | `rrs18.aero.carbon.fender_vent_r` | `942` | `X: 0.99..1.27, Z: 0.58..0.61` | O‘ng qanot karbon jabra | `C:82, H:6, O:7, N:4, Si:1` | Qattiq dekorativ qism, zarbada sinadi |
| `Object_15` | `rrs18.mirror.side.glass_l` | `428` | `X: 0.43..0.55, Z: -1.41..-1.21` | Chap ko‘zgu oynasi | `Si:32, O:44, Na:8, Ca:6, Ag:6, Al:4` | Dinamik aks ettirish, sinadi |
| `Object_15` | `rrs18.mirror.side.glass_r` | `428` | `X: 0.43..0.55, Z: 0.54..0.75` | O‘ng ko‘zgu oynasi | `Si:32, O:44, Na:8, Ca:6, Ag:6, Al:4` | Dinamik aks ettirish, sinadi |
| `Object_16` | `rrs18.light.mirror_indicator.l` | `49` | `X: 0.43..0.61, Z: -1.42..-1.32` | Chap burilish ko‘rsatkichi | `C:72, H:6, O:18, N:2, S:2` | Blink kanaliga bog‘lanadi |
| `Object_16` | `rrs18.light.mirror_indicator.r` | `49` | `X: 0.43..0.61, Z: 0.66..0.75` | O‘ng burilish ko‘rsatkichi | `C:72, H:6, O:18, N:2, S:2` | Blink kanaliga bog‘lanadi |
| `Object_18` | `rrs18.light.headlight.l` | `504` | `X: 1.86..2.33, Z: -1.20..-0.81` | Old chap LED fara | `Al:48, Ga:14, N:14, Si:8, O:10, Cu:4, Au:2` | Alohida emissive/damage kanal |
| `Object_18` | `rrs18.light.headlight.r` | `504` | `X: 1.86..2.33, Z: 0.14..0.54` | Old o‘ng LED fara | `Al:48, Ga:14, N:14, Si:8, O:10, Cu:4, Au:2` | Alohida emissive/damage kanal |
| `Object_19` | `rrs18.brake.rl.caliper_body` | `2668` | `X: -1.35..-1.09, Z: -1.18..-1.11` | Orqa chap tormoz supporti | `Al:72, Si:9, Fe:12, Cu:4, Mg:2, C:1` | Qattiq jism (`BL Wheel_26` pozitsiyasida) |
| `Object_19` | `rrs18.brake.rr.caliper_body` | `2668` | `X: -1.34..-1.08, Z: 0.45..0.51` | Orqa o‘ng tormoz supporti | `Al:72, Si:9, Fe:12, Cu:4, Mg:2, C:1` | Qattiq jism (`BR Wheel_27` pozitsiyasida) |
| `Object_19` | `rrs18.badge.front.oval_emblem` | `909` | `X: 2.33..2.37, Z: -0.72..-0.62` | Old panjara oval emblemasi | `Al:40, Fe:30, Cr:10, C:14, O:6` | Qattiq dekorativ detal |
| `Object_19` | `rrs18.trim.rear.lower_l` | `102` | `X: -2.28..-2.15, Z: -1.11..-0.95` | Orqa pastki chap aksent | `C:74, H:12, O:6, N:4, Si:2, Ti:2` | Bamper bilan sinuvchi detal |
| `Object_19` | `rrs18.trim.rear.lower_r` | `159` | `X: -2.28..-2.15, Z: 0.28..0.44` | Orqa pastki o‘ng aksent | `C:74, H:12, O:6, N:4, Si:2, Ti:2` | Bamper bilan sinuvchi detal |
| `Object_20` | `rrs18.light.taillight.l` | `1065` | `X: -2.27..-1.90, Z: -1.16..-0.96` | Orqa chap LED stop/gabarit | `Al:44, C:20, O:14, Ga:8, P:6, In:4, Cu:4` | Alohida emissive/damage kanal |
| `Object_20` | `rrs18.light.taillight.r` | `1065` | `X: -2.27..-1.90, Z: 0.29..0.49` | Orqa o‘ng LED stop/gabarit | `Al:44, C:20, O:14, Ga:8, P:6, In:4, Cu:4` | Alohida emissive/damage kanal |
| `Object_21` | `rrs18.light.taillight.reflector_l` | `1050` | `X: -2.13..-2.01, Z: -1.12..-0.99` | Orqa chap ichki reflektor | `C:62, O:16, H:6, Al:12, Si:4` | `Object_20` bilan juftlikda ishlaydi |
| `Object_21` | `rrs18.light.taillight.reflector_r` | `1050` | `X: -2.13..-2.01, Z: 0.32..0.45` | Orqa o‘ng ichki reflektor | `C:62, O:16, H:6, Al:12, Si:4` | `Object_20` bilan juftlikda ishlaydi |
| `Object_22` | `rrs18.light.lens.head_l` | `525` | `X: 1.82..2.42, Z: -1.22..-0.72` | Old chap shaffof linza | `C:74, O:19, H:6, Si:1` | Sinuvchi va ajraluvchi tashqi linza |
| `Object_22` | `rrs18.light.lens.head_r` | `525` | `X: 1.82..2.42, Z: 0.06..0.56` | Old o‘ng shaffof linza | `C:74, O:19, H:6, Si:1` | Sinuvchi va ajraluvchi tashqi linza |
| `Object_22` | `rrs18.light.lens.tail_l` | `381` | `X: -2.28..-1.89, Z: -1.16..-0.96` | Orqa chap shaffof linza | `C:74, O:19, H:6, Si:1` | Sinuvchi va ajraluvchi tashqi linza |
| `Object_22` | `rrs18.light.lens.tail_r` | `381` | `X: -2.28..-1.89, Z: 0.29..0.50` | Orqa o‘ng shaffof linza | `C:74, O:19, H:6, Si:1` | Sinuvchi va ajraluvchi tashqi linza |

---

## 4. GLB Materiallari Reestri (14/14)

| Index | Material nomi (asl) | `alphaMode` | `baseColorFactor` | `metallic` | `roughness` | Teksturalar / Extensions |
|---|---|---|---|---|---|---|
| 0 | `Tyre` | `OPAQUE` | `[0.747, 0.747, 0.747, 1.0]` | tex | tex | `bc=img0, mr=img1, norm=img2`, `KHR_materials_specular` |
| 1 | `Car_Paint` | `OPAQUE` | `[0.020, 0.019, 0.019, 1.0]` | `0.856` | `0.000` | `KHR_materials_clearcoat (1.0/0.04)`, `KHR_materials_specular` |
| 2 | `Plastic` | `OPAQUE` | `[0.030, 0.030, 0.030, 1.0]` | `0.764` | `0.299` | — |
| 3 | `Glass` | `OPAQUE` | `[0.115, 0.115, 0.115, 1.0]` | default | `0.000` | — |
| 4 | `Red_Metal` | `OPAQUE` | `[0.739, 0.000, 0.000, 1.0]` | `0.764` | `0.205` | — |
| 5 | `Metalic` | `OPAQUE` | default | default | `0.049` | — |
| 6 | `Carbon` | `OPAQUE` | default | tex | tex | `bc=img3, mr=img4, norm=img5` |
| 7 | `Mirror` | `OPAQUE` | `[0.204, 0.204, 0.204, 1.0]` | `0.967` | `0.000` | — |
| 8 | `Yellow_Glass` | `OPAQUE` | `[1.000, 0.692, 0.000, 1.0]` | `0.702` | `0.000` | — |
| 9 | `Black_Metal` | `OPAQUE` | `[0.000, 0.000, 0.000, 1.0]` | default | `0.035` | — |
| 10 | `Head_Light` | `OPAQUE` | `[0.068, 0.068, 0.068, 1.0]` | `0.105` | `0.139` | `emissive=[1,1,1]`, `KHR_materials_emissive_strength (10.0)` |
| 11 | `Tail_Light` | `OPAQUE` | `[0.422, 0.000, 0.002, 1.0]` | `0.105` | `0.000` | `emissive=[0.422,0,0.002]`, `KHR_materials_emissive_strength (10.0)` |
| 12 | `Reflectors` | `OPAQUE` | default | tex | tex | `bc=img6, mr=img7, norm=img8` |
| 13 | `Trasnsparent_Glass` | `BLEND` | `[0.471, 0.471, 0.471, 0.152]` | `0.855` | `0.000` | — |

---

## 5. Modelda Mavjud Bo‘lmagan Qismlar (`Absent in Source GLB`)

- **Salon / interyer:** alohida tugun mavjud emas (`Glass` materiali `OPAQUE`, salon geometriyasi modelga kiritilmagan).
- **Dvigatel va transmissiya:** alohida tugun mavjud emas.
- **Alohida ochiladigan eshiklar / kapot / bagaj:** `Object_6` (`Car_Paint`) ichiga bitta umumiy shell sifatida birlashtirilgan; mustaqil hinging uchun mesh bo‘lish (split) talab qilinadi.
- **Shina va disk ajralishi:** har bir g‘ildirak (`Object_4`, `Object_24`, `Object_26`, `Object_28`) bitta `Tyre` atlas meshida birlashtirilgan.
