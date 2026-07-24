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

## Generated W12-T3 lineage

Toolchain: Node 25.2.1; npm 11.6.2; glTF Transform 4.4.0; glTF Validator 2.0.0-dev.3.10; gltfpack 1.2.0; meshoptimizer 1.2.0.

| Asset | LOD | GLB SHA-256 | Structure map SHA-256 | Bytes | Arguments |
|---|---|---|---|---:|---|
| skin-female-v1.5 | low | `ac385a21b3768246e2023eb20f1654da351f938ca9bba1d0ca10945d7b913598` | `6c5db2e396d82c9613f46c1180c901a1870327278aa2bf9043fbde76de6d88aa` | 80888 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| skin-female-v1.5 | mid | `c235a45a2cbce6c0ff5a1468bcfe9a1c2ba8fd35c821520efeaa58ec61119990` | `b2544683b27b0ab521b17973b9e6fd16d41362c62b371066fa324e5e3ed98d55` | 983464 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| skin-female-v1.5 | high | `791e0cbb2b8efd5db19917d311093f7b3df799a12037d9b98867e2b6cba0195d` | `4313c41de9c602d0bdf97392d72a88f78c7fcb8331d2357d2d0a9e242e9f487e` | 2437084 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| heart-female-v1.3 | low | `bbe6da2f8676d3fd50c1364944dc5832a0720e2462c9ae8e95c5caa1b8833f25` | `b955a72731988bce3ed3f1c4c45b0e84d44bf313808acb95cfa106b1636ef5c9` | 105604 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| heart-female-v1.3 | mid | `36525091055be0bdb8cb0cee4a1ee23d00464cc133f579fd9f7a2368ded558ce` | `24d87d1fb354587d4d66beaf455e2acd3056d07d54aca411c376b5a7183ed905` | 234748 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| heart-female-v1.3 | high | `c33bf08ef8fca431be1da17802b2bae36ca9aff01509b63c7a334e66a3b7ed51` | `4aa60ebf8785d890cd21c7ff63a191e069092f953e4ea07bef83529f777f844b` | 386240 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| lung-female-v1.4 | low | `d5fa88f1c9bf424cffb085235a7134f4b9f5e4c89ead533be614f6a50f93cb17` | `12d3dfc02fb350659a1b8135357b575078fdf8b1c011710ee57f5ae9da43a706` | 573392 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| lung-female-v1.4 | mid | `d72f9f6664c709115c5468ae701852f4c55f0dd0424df419a1e726f077eb0bdb` | `593d97c57b8d1cece0597e8ac9353ea81b7e0c1a6efbc4ac37473c7c3718b614` | 1587460 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| lung-female-v1.4 | high | `521b80e7a1e0aa1aa437fc8a61b92347963bbedeabd1449b1c3f8e2c696f5fbd` | `b082d98b695f4eec5a05e27a7790e0580a0649bea01727383339e6c9fee6a925` | 3495728 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| kidney-female-left-v1.3 | low | `d090bf3eee1e875b13f31ca22de3c1bbe43c0ea187615362ca66d7bcea317770` | `080638eaf7b9dec96d7cabdf4b8a16f1d8123bbef11b5e74f6d4903ed0959d69` | 172364 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.002` |
| kidney-female-left-v1.3 | mid | `f2873727005c873591f7757b78adeb12d7c01b21fd59d9c926ceed113a843230` | `223c79c83ca3805aef0a08850cc69ef8564a21fcb4d9724a0b8bbb6148570cfe` | 260160 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| kidney-female-left-v1.3 | high | `bf44fc76461315bf7643b29e0d4dc2aa4d48d8ead5af9e6e76c790d2df0d3838` | `da5d3e7a02727e5f7345bafc1c4f06f1696b504d6188d23522e49857ca96880b` | 348692 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| kidney-female-right-v1.3 | low | `7b9fced4c5bfe469cfe335a70d6aab9759279d78ba02936d4ce3ef0037d17fd1` | `07d2e8b40b7bc8c408dd1fbf916bb622d8bbdd65f6f30b3f744b6e03dab10a43` | 187068 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.002` |
| kidney-female-right-v1.3 | mid | `c18c7892e641ec9f1205ecf54c2ba5a82caf3a0dd269cb7836720dec976930f3` | `32bb504a0dd441310ec7514e65159103e03d332668e4bf88a1394e8dac74ea73` | 277212 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| kidney-female-right-v1.3 | high | `19c00c677532498095616b5159b28aa829c137a3f9227ee3b0808c38dd2a8b57` | `0749bd0c30c92f02df2438c72e664191a0fcef89b4fa32031682ac57f028c4d9` | 357280 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| liver-female-v1.2 | low | `1afb5b728fa3e99cd0c04d7813745b1fb259ee8f77a57a256509e46ce2c68cea` | `5105e62a63d8d4cb400f1129c4e7e953cbe6abfbb7a42a31e3a4e49922f2fa23` | 62000 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.03 -sp -se 0.003` |
| liver-female-v1.2 | mid | `c5c5cef898e6af0f6ea452e081403556005103116abc8b5373d18f6fd8df2d93` | `f470f0d1aedfb566d1bf952b8d4b5ae92952804c129b706a702f722d49745c86` | 184528 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10 -si 0.35 -sp -se 0.001` |
| liver-female-v1.2 | high | `df2279c4711d8bca27df317ac09ff7d2f07f3c369acc2e6b5f96c5fa13e33130` | `5359d67d6bd281019164b6ea9d53a8e26c420e7b3261c0817f974a636a2e7955` | 409456 | `-i {source} -o {output} -cc -kn -km -ke -vp 14 -vn 10` |
| brain-female-v1.4 | low | `8bd58e26644fb59406e87392fda27ade41dd9b5e6067940f8340b13e38c977f8` | `69c204d4aa625cfbbb48b303b0259c4cd3332389efe1a9c7fb5eeeeba922ff71` | 740384 | `-i {source} -o {output} -cc -kn -km -ke -vp 15 -vn 10 -si 0.03 -sp -se 0.01` |
| brain-female-v1.4 | mid | `1290ccb90f0c4036d80b168f3f1a7bfafb038b12f2ac8067ab55390e9d723e09` | `3233de473e2bfd4887e090432717edf61ce016c12ece3eddce1616c6bcd1a3d1` | 2886620 | `-i {source} -o {output} -cc -kn -km -ke -vp 15 -vn 10 -si 0.35 -sp -se 0.001` |
| brain-female-v1.4 | high | `51335dbe9cf00f7e2006b1627b73835484b15f6b6397f4b0e3e0706599981b66` | `3f0451342ddbaf06cbf9a4be184b7106e3e0ff79337cb4e87488e29f17525854` | 3222132 | `-i {source} -o {output} -cc -kn -km -ke -vp 15 -vn 10` |

These derivatives change mesh resolution, quantization/compression, and invalid source normals only. They preserve the HRA female atlas coordinate frame, named structure identity, hierarchy, material classes, clinical handedness, and conservative source topology classification.
