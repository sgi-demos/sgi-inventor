# SGI Inventor Games CD (1994)

The Games CD that SGI shipped to showcase Open Inventor: DROP, HOHOHO, MAZE, PBN (paint by numbers), PUCK, SLOTCAR, SpaceCadet, linkatron, and the Movieola movie player, with a Showcase tour (`RUNME`). Slotcar and Maze are the intended future ports; see [sgi-demos](https://github.com/sgi-demos/sgi-demos).

- `Sources/`: the C++ sources SGI put on the CD. Most files carry SGI's 1994 "unpublished proprietary source code" legend, which SGI nonetheless distributed to every CD recipient; the legend is retained unchanged. This tree is not covered by the LGPL `COPYING` files of the Inventor library trees elsewhere in this repository. See [sgi-demos/docs/COPYRIGHT.md](https://github.com/sgi-demos/sgi-demos/blob/main/docs/COPYRIGHT.md) section 4.4 for the provenance and fair-use record.
- `Games/`: the runtime directories with each game's models, textures, sounds, puzzles, and help files. The IRIX executables that were in them were removed from the repository on 2026-09-05 (verbatim SGI binaries; the sources are what a port needs). They are kept offline. Hashes for verification:

| Executable | SHA-256 |
|---|---|
| Games/DROP/DROP | e6070808e91ea38d92bb2d8fa5de3da450637bfbd95d14a0eec84e1b5fc520e5 |
| Games/HOHOHO/HOHOHO | f136518887cc300e38ecebc3d236b7501c5fbb1dec568deb8edafad5769038c8 |
| Games/MAZE/MAZE | c8c00a4ce1428a2af9d7a9bfb3219a6fc8884f22296e550279f8626a8574387f |
| Games/PBN/pbncreate | 5fd9fb86613964713e33d807faf6bf6a01b55559c3df026e32ffc915fccd7822 |
| Games/PBN/PBNSOLVE | 9ea7e1472a40b51afb7fb2059cc8f45d3a9fd4136a4c63fed842656a9a04a5bd |
| Games/PUCK/PUCK | d7f5290b4311b5436dd1bd158f3fa51049cc0b5b6be57fbc9cceb9f7f961cab7 |
| Games/SLOTCAR/SLOTCAR | 2faef4c2ad8908fc33418f8ee80c909e8ef5f039d6076a12daab3262358f07c9 |
| Games/SpaceCadet/SpaceCadet | cedc30600fb508a38d7dc041b12244cf251b1aab9872a7526453281d2cb5caca |
| Games/linkatron/linkatron | 53046eb93bb78b5a0a305d11eedfc9ba950b37933eaeaae0dd33ba2e08d13cbd |
| Games/Movieola/Movieola_system/BIN/Movieola | 4605523621c63e4a912b593c0ffef8630733c14be8fd7152011e88057194b403 |
| Games/Movieola/Movieola_system/BIN/IBROWSE | 4c93613133ba9be5ce8d2f5c6084e1f6e00f22894985611c64c5df8d913eb21e |
| Games/Movieola/Movieola_system/BIN/RSPASTE | 7f43ec100d3fbb26d26c588174825dc53b83ecaf2a97b98ec8c4769d5840f57e |
| Games/Movieola/Movieola_system/BIN/RsConfirm | 14d74a4ec898bc5408fd0310dec1d3710e0f434b3331c4eca6a06651516e3451 |

These files were extracted from SGI's published Inventor Games CD.
