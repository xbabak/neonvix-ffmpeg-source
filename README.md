# Media library source for NeonVix IPTV Player

## Mac 1.1.21 and later: libmpv (LGPL)

From version 1.1.21 the Mac app (downloaded from neonvix.com) plays video with an unmodified
LGPL build of **libmpv** (`libmpv.2.dylib`, universal, mpv built with `-Dgpl=false`, LGPL 2.1
or later) with **FFmpeg** (LGPL 2.1 or later) and its other libraries linked in. Each
`libmpv-lgpl-macos-*` release holds the exact library, the source of every library in it, the
build script and the build log. Set `NEONVIX_LIBMPV` to the full path of another
`libmpv.2.dylib` to use your own build.

## Windows 1.1.18 and later: libmpv (LGPL)

From version 1.1.18 the Windows app plays video with an unmodified LGPL build of **libmpv**
(`libmpv-2.dll`, mpv built with `-Dgpl=false`, LGPL 2.1 or later) with **FFmpeg** linked
into it (LGPL 3 or later). Each `libmpv-lgpl-*` release holds the exact DLL archive, the mpv
and FFmpeg source at the commits used, the complete build recipe and the build log. NeonVix
loads the DLL at run time and does not modify it; set `NEONVIX_LIBMPV` to the full path of
another `libmpv-2.dll` to use your own build.

## Windows up to 1.1.17: FFmpeg

Neonvix IPTV Player for Windows is distributed through the
[Microsoft Store](https://apps.microsoft.com/detail/9NMT6305CGSH). It includes an
unmodified FFmpeg build (BtbN `win64-lgpl-shared`), which is licensed under the
GNU Lesser General Public License version 3 or later.

This repository publishes the **complete corresponding source** for that FFmpeg
build. Each [release](https://github.com/xbabak/neonvix-ffmpeg-source/releases)
matches one Neonvix version and contains:

- `neonvix-ffmpeg-source-<version>.tar.gz`: the exact FFmpeg source snapshot,
  the BtbN build scripts and patches, the source of every library built into it,
  and a `SOURCE_MANIFEST.json` listing each file with its SHA-256 hash.
- `ffmpeg-<version>-win64-lgpl-shared-<branch>.zip`: the exact FFmpeg runtime
  archive that Neonvix ships.
- `.sha256` checksum files for both archives.

Large source archives are split into `.partNN` pieces (GitHub limits files to 2 GiB);
the release notes explain how to rejoin and verify them.

The archive is produced by `scripts/prepareMediaSource.cjs` from the pins in
`config/media-compliance.json` through the **Publish FFmpeg source** workflow.

Neonvix's own application code is proprietary and is not published here. It runs
FFmpeg as a separate program and does not modify FFmpeg.

Questions: [support@neonvix.com](mailto:support@neonvix.com)

FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.
