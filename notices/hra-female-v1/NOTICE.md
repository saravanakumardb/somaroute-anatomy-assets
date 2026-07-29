# SomaRoute HRA Visible Human Female anatomy assets

The atlas derivatives covered by this notice are based only on the exact Human Reference Atlas (HRA) Visible Human Female records below. Each record and file version was independently verified as Creative Commons Attribution 4.0 International (CC BY 4.0) on 2026-07-23.

## Required attribution

- Browne, Kristen, and Heidi Schlehlein. 2024. *3D Reference Organ for Skin, Female v1.5*. https://doi.org/10.48539/HBM453.MVPL.398.
- Browne, Kristen, and Heidi Schlehlein. 2024. *3D Reference Organ for Heart, Female v1.3*. https://doi.org/10.48539/HBM449.SHRV.225.
- Browne, Kristen, and Heidi Schlehlein. 2024. *3D Reference Organ for Lung, Female v1.4*. https://doi.org/10.48539/HBM994.HXJP.575.
- Browne, Kristen, and Heidi Schlehlein. 2024. *3D Reference Organ for Kidney, Female, Left v1.3*. https://doi.org/10.48539/HBM449.JPXL.964.
- Browne, Kristen, and Heidi Schlehlein. 2024. *3D Reference Organ for Kidney, Female, Right v1.3*. https://doi.org/10.48539/HBM968.HSNL.854.
- Browne, Kristen. 2024. *3D Reference Organ for Liver, Female v1.2*. https://doi.org/10.48539/HBM599.GZLD.639.
- Browne, Kristen, and Heidi Schlehlein. 2024. *3D Reference Organ for Brain, Female v1.4*. https://doi.org/10.48539/HBM674.NTLM.353.
- Offline alignment reference: Browne, Kristen, and Heidi Schlehlein. 2026. *3D Reference Organ Set for Female, v1.10*. https://doi.org/10.48539/HBM637.DWBM.744.

License: https://creativecommons.org/licenses/by/4.0/

## Exact inputs

| Record | File SHA-256 | Crosswalk SHA-256 |
|---|---|---|
| `skin-female/v1.5` | `b7dc8b3e5bae070f22f2619b10194b012a6f3cf930836d251828d5893e69594c` | `bc49cd23a77552d7ce6a1998f86097dd3104f6a07f1d3db3df586624d6e4009e` |
| `heart-female/v1.3` | `98f66e46b149bfc3836592d9404c50290e21d302ec55c98813435e2d9847b1d9` | `a529992b6e444d40fa9e361542fd694d773de429f611276b292133aa30be1cb2` |
| `lung-female/v1.4` | `101f48ec64f2ed762fde03fc1193eaae583a0d35c47b72a9ca007d72eefb5f71` | `8598d9953dc373049c2939fc0bff2e2101451c0b6e9cd9426e33258bea8060e0` |
| `kidney-female-left/v1.3` | `58f0227d45b14d7bcfd2ed05a7bcd76000051ea08d52f844feebd70d612f8084` | `19fbe87b7df8cf6b840456c7477ae5aaada30a7d535751d59e20941214bee445` |
| `kidney-female-right/v1.3` | `d80ee5a109a5cd5c90ca0770d1087e28786e2c545747cbae15a5ea22b4b0af86` | `a8b8cb5108a3e5baf6f94d35047db7c985a742dffecabd29bb0a93f650e93a36` |
| `liver-female/v1.2` | `2ab712216dc8af026f87c43b0ad783273fffdf080bb312bcb4c34724f53e5fa6` | `bbe0fe05526f6bf24ad039c160164e14533e06850d63348d0d4e87e82f1d5f55` |
| `brain-female/v1.4` | `f20d87a347f8d5c6467439cba7db18f19307d29b2c3e0c2b6ddb7e9d49e1c1fc` | `605da1bee8d0a2df6e81081924571fcb175fe022aa96736e919510ad8a761d96` |
| `united-female/v1.10` | `95f0c3d2f918582608692ca1139e8bdb18c147a16470e9ee9af8b276bd77c422` | `2a367d3ad8c1cf1b083c884aed7d99fb3b504d482e1e49570ecdb4f03c84d55f` |

## Modifications and lineage

W12-T3 publishes deterministic low/mid/high derivatives and stable structure maps. The content-addressed generated manifest records every source/output/map checksum, byte size, exact argument, validation measurement, and tool version. The derivatives change mesh resolution, quantization/compression, and invalid source normals only. Atlas coordinates, handedness, named structure identity/hierarchy, source-relative transforms, material classes, and conservative topology classification are preserved.

SomaRoute is an educational anatomical reference, not a diagnostic device or a substitute for professional medical advice.

## W16 staged candidates — not yet runtime anatomy

The following female HRA records have passed W16-T0 source feasibility but are
not included in the delivered atlas until W16-T2 creates and immutably
publishes verified derivatives: blood vasculature, trachea, main bronchi,
bilateral ureters, urinary bladder, small and large intestine, pancreas,
spleen, sternum, manubrium, intervertebral disks, bilateral knees, spinal
cord, uterus, bilateral ovaries, bilateral fallopian tubes, thymus, bilateral
palatine tonsils, and lymph node. Their exact CC BY 4.0 citations, source and
crosswalk URLs, SHA-256 values, byte sizes, and record versions are retained
in `docs/evidence/W16-T0/official-hra-candidate-audit.json`; the validated
non-runtime manifest is `src/anatomy/W16CandidateManifest.ts`. They must not
be loaded, substituted for unavailable anatomy, or represented as published
assets before the W16-T2 immutable-publication gate succeeds.

## Generated W12-T3 lineage

Toolchain: Node 25.2.1; npm 11.6.2; glTF Transform 4.4.0; glTF Validator 2.0.0-dev.3.10; gltfpack 1.2.0; meshoptimizer 1.2.0.

| Asset | LOD | GLB SHA-256 | Structure map SHA-256 | Bytes | Arguments |
|---|---|---|---|---:|---|
| skin-female-v1.5 | low | `ac385a21b3768246e2023eb20f1654da351f938ca9bba1d0ca10945d7b913598` | `d526632f322dbe4810b74b2c06eb9140910b73a47561da9289d4d6fff80f9c29` | 80888 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| skin-female-v1.5 | mid | `c235a45a2cbce6c0ff5a1468bcfe9a1c2ba8fd35c821520efeaa58ec61119990` | `98ebed6b2c423f43202086a9adee0039b9e080365f99f58a7fd2b66e2c847220` | 983464 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| skin-female-v1.5 | high | `791e0cbb2b8efd5db19917d311093f7b3df799a12037d9b98867e2b6cba0195d` | `08ca794e6c42cb6f586995ce73eaad1fb4830189f36b2a58f863ddb07fc2ef68` | 2437084 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| heart-female-v1.3 | low | `bbe6da2f8676d3fd50c1364944dc5832a0720e2462c9ae8e95c5caa1b8833f25` | `d77cfef25ef7a90e0c82e8c9cd25e17a47df57bfbc705ce30e01586aadeb2252` | 105604 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| heart-female-v1.3 | mid | `36525091055be0bdb8cb0cee4a1ee23d00464cc133f579fd9f7a2368ded558ce` | `7d7ab9a7369ffde729eada9928b86bb98162b8e1f5580dea5785ad8e8e4c7e40` | 234748 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| heart-female-v1.3 | high | `c33bf08ef8fca431be1da17802b2bae36ca9aff01509b63c7a334e66a3b7ed51` | `f6a3b2dbbe32df4604ee9d60bf3de9dad27187ed0e00e3175c8dd2cfa74be769` | 386240 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| lung-female-v1.4 | low | `081b8cf3e239d73c3824db278b17d7a93271681339ded0af75c9d529ce3cb76c` | `aabddfba00340749bc008168791fbde5374961bfe7d0281ad9943691c10120c4` | 2778000 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003 --repair-structures VH_F_cartilage_of_tertiary_bronchus_L,VH_F_cartilage_of_tertiary_bronchus_R --recompress -i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| lung-female-v1.4 | mid | `fd26d2e8ed4dd937cce5868bcaa37735be200051106e748475ed7fcd6b21381d` | `0a8f533e72da3982dd95d16ba5353d0a1959d67a68b35eeca12c2bedaa14797d` | 3036004 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001 --repair-structures VH_F_cartilage_of_tertiary_bronchus_L,VH_F_cartilage_of_tertiary_bronchus_R --recompress -i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| lung-female-v1.4 | high | `521b80e7a1e0aa1aa437fc8a61b92347963bbedeabd1449b1c3f8e2c696f5fbd` | `d252a805709ef0ba9b6c61dc1e66076a009059b50c5d6b6364d3ae5624541372` | 3495728 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| kidney-female-left-v1.3 | low | `d090bf3eee1e875b13f31ca22de3c1bbe43c0ea187615362ca66d7bcea317770` | `ab14b01859c553857b90b5095dc3d6a21e74c9bdcdbaad0918f48c864ada5600` | 172364 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.002` |
| kidney-female-left-v1.3 | mid | `f2873727005c873591f7757b78adeb12d7c01b21fd59d9c926ceed113a843230` | `abad004d33d9d9bedf94d7ed4a4063a30ddb0d420492b073c3c8893c6152d890` | 260160 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| kidney-female-left-v1.3 | high | `bf44fc76461315bf7643b29e0d4dc2aa4d48d8ead5af9e6e76c790d2df0d3838` | `8353ea13e75fc1182045ca3cee827d6df9ef6750967fb222c70d813e35d0d209` | 348692 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| kidney-female-right-v1.3 | low | `7b9fced4c5bfe469cfe335a70d6aab9759279d78ba02936d4ce3ef0037d17fd1` | `aab3f6644d875e7a4a7ee4eb2f1d354109ae249b264939faa2b0daeae3c526c6` | 187068 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.002` |
| kidney-female-right-v1.3 | mid | `c18c7892e641ec9f1205ecf54c2ba5a82caf3a0dd269cb7836720dec976930f3` | `eacce1b057f808855428c3455cc6550bdcc24fbc960772d3f31cf7d8f716bd2a` | 277212 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| kidney-female-right-v1.3 | high | `19c00c677532498095616b5159b28aa829c137a3f9227ee3b0808c38dd2a8b57` | `e772ba039e5dcea6e10394b085e04dd04aa612eb91e3d74eece1978444f1fee8` | 357280 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| liver-female-v1.2 | low | `1afb5b728fa3e99cd0c04d7813745b1fb259ee8f77a57a256509e46ce2c68cea` | `c3753bd6cc1b0af1ce26321138801de12998f2a228351dd643231a91fc8977d6` | 62000 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| liver-female-v1.2 | mid | `c5c5cef898e6af0f6ea452e081403556005103116abc8b5373d18f6fd8df2d93` | `427955fc7b1d9f6fe067d6fe765eae5c8d7e34984f448466f7c008c522b29f09` | 184528 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| liver-female-v1.2 | high | `df2279c4711d8bca27df317ac09ff7d2f07f3c369acc2e6b5f96c5fa13e33130` | `34b19942157e0b1f3463cc8482f81f5f0a3004cdb8eadc057f10ab9ff000f501` | 409456 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| brain-female-v1.4 | low | `d04a0330cfc2cbafa52eaed37e9b4258acea122a43596c817723c0e6c9229b68` | `b8ca3a508a707ef9d1106fd9c7571868f22b91687ac707a0d249c0dd9968c14c` | 1029452 | `-i {source} -o {output} -cc -kn -km -ke -vp 15 -vn 10 -si 0.03 -sp -se 0.01 --repair-structures Allen_amygdaloid_complex_L,Allen_amygdaloid_complex_R,Allen_white_matter_of_forebrain_L,Allen_white_matter_of_forebrain_R --recompress -i {source} -o {output} -cc -kn -km -ke -vp 15 -vn 10` |
| brain-female-v1.4 | mid | `2227ba22fe6cd1b268ac47ce6806550616d1cd3f86de6777de407b9c5785e63d` | `f6eb684eaed629c3b7912b52fb7f60ab47523409415cd88e53ef5aa29446752d` | 2885964 | `-i {source} -o {output} -cc -kn -km -ke -vp 15 -vn 10 -si 0.35 -sp -se 0.001 --repair-structures Allen_amygdaloid_complex_L,Allen_amygdaloid_complex_R --recompress -i {source} -o {output} -cc -kn -km -ke -vp 15 -vn 10` |
| brain-female-v1.4 | high | `51335dbe9cf00f7e2006b1627b73835484b15f6b6397f4b0e3e0706599981b66` | `b4af598e9a46cddfd2cb069b380c196e9747815db8225378bb575e6ed0e6ac3b` | 3222132 | `-i {source} -o {output} -cc -kn -km -ke -vp 15 -vn 10` |
| ovary-female-left-v1.3 | low | `de2320a37f86d018f2ba82a49c46799798443caee4b22d609667cb486427358c` | `6ab3a543e4aed51baa668bd9943d9c31a8aa784be5773030c03b7d7422217516` | 4080 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| ovary-female-left-v1.3 | mid | `0aa1f3bc1626188bc8907171d9ffe0721d1585767a38d0badd01cc5b5dddda7e` | `caf810647b6210f209981c30099243630c5dc069a35d8489ae79aaf25e062898` | 4180 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| ovary-female-left-v1.3 | high | `0aa1f3bc1626188bc8907171d9ffe0721d1585767a38d0badd01cc5b5dddda7e` | `df007009ba3e2c0ccc5367058391342743c5ef66af69079f46723e49e03a7e50` | 4180 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| ovary-female-right-v1.3 | low | `bda04072e2d10024bf1c867f3fc1d10a907ed680105e6c93f7b016d7cf195770` | `1d6ba3f1820981a875b2ba9fe908c5b6c896afadb06d04478a27b75fbc922758` | 4004 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| ovary-female-right-v1.3 | mid | `cb131c8bc054df0aff7b16b6f94967a96aab0a60ba3741879971152218c79dfa` | `fd39b7988ab865e266c76758676aa75bdb235f2f41c03be569791692bd9d578d` | 4080 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| ovary-female-right-v1.3 | high | `cb131c8bc054df0aff7b16b6f94967a96aab0a60ba3741879971152218c79dfa` | `b9a37eab5a120d49d5f40e332a015c31636d7b66578eb3d29c7341a7208f1738` | 4080 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |

These derivatives change mesh resolution, quantization/compression, and invalid source normals only. They preserve the HRA female atlas coordinate frame, named structure identity, hierarchy, material classes, clinical handedness, and conservative source topology classification.
