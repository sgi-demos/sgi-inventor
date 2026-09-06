![SGI Open Inventor Logo](sgi-inventor-logo.png)

## SGI Open Inventor
_Open Inventor source and an SDL2/GLES2 port of its demos, for the web and modern desktops_

- [inventor-sdl2-gles2/](inventor-sdl2-gles2/README.md): the port. SGI's Open Inventor built against SDL2 and OpenGL ES 2 so its demos run natively and in the browser via Emscripten. It derives from the aumuell tree below.
- [aumuell/](aumuell/): [Martin Aumüller's open-inventor](https://github.com/aumuell/open-inventor), SGI's tree plus the patches Linux distributions applied and macOS build fixes. LGPL 2.1.
- [oss.sgi.com/](oss.sgi.com/): SGI's original Open Inventor release, extracted from an [archive.org mirror](https://web.archive.org/web/20171010104743/http://oss.sgi.com/cgi-bin/cvsweb.cgi/inventor/) of the oss.sgi.com CVS with [cvsweb-extract](https://github.com/sgi-demos/cvsweb-extract). LGPL 2.1.
- [inventor-games-cd/](inventor-games-cd/README.md): the sources and data of the games on SGI's 1994 Inventor Games CD (Slotcar, Maze, and the others), the intended next ports. See its README for provenance and license.

Two other Inventor code bases were considered and not used, so they are not included here:

- [Coin](https://github.com/coin3d/coin) (Kongsberg, BSD-3-Clause since version 4) is a clean-room reimplementation of the Inventor 2.1 API, actively maintained, with extensions SGI's tree never had (VRML97, shaders, 3D textures) and its own GUI bindings (SoQt, SoWin, SoXt, Quarter). It is the right choice for new Inventor applications. It was not forked because this project's aim is to run SGI's own code as SGI wrote it; Inventor's original source is available under the LGPL, so there is nothing to reimplement, and Coin's renderer would have needed its own GLES2 port on top of being a different implementation.
- [MeVisLab Open Inventor](https://www.mevislab.de/mevislab/features/open-inventor) (MeVis Medical Solutions, LGPL 2.1) is a descendant of SGI's release maintained for the MeVisLab medical-imaging platform, built for 64-bit Windows, macOS, and Linux and extended for that use. Its source ships inside the MeVisLab SDK rather than as a repository, and it carries changes made for MeVisLab's needs. The aumuell tree was chosen instead because it stays closest to SGI's original, adding only the build fixes Linux distributions and macOS required, which keeps the port's own changes to SGI's code as small as possible.

Provenance, licensing, and fair-use record for all sgi-demos repositories: [sgi-demos/docs/COPYRIGHT.md](https://github.com/sgi-demos/sgi-demos/blob/main/docs/COPYRIGHT.md). This project is not affiliated with or endorsed by Hewlett Packard Enterprise or Silicon Graphics; Open Inventor and the SGI logo are their owner's marks, used to identify the software being preserved.
