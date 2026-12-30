# Third-party runtime source information

## 1.0.0 RC13 — Windows and Linux

[RC13 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc13) · [RC13 third-party notices and exact build manifests](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc13/RC13-Third-Party-Notices.zip). Earlier corresponding-source archives remain available. The full corresponding-source audit for every dependency has not been independently verified; contact the maintainer through Issues for matching source assistance.

## 1.0.0 RC12 — Windows and Linux

[RC12 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc12) · [RC12 third-party notices and exact build manifests](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc12/RC12-Third-Party-Notices.zip). Earlier corresponding-source archives remain available. The full corresponding-source audit for every dependency has not been independently verified; contact the maintainer through Issues for matching source assistance.

## 1.0.0 RC11 — Windows and Linux

[RC11 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc11) · [RC11 third-party notices and exact build manifests](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc11/RC11-Third-Party-Notices.zip). Consult the runtime package versions and licenses included in the tested packages and the source repositories below. Earlier corresponding-source archives remain available. The full corresponding-source audit for every dependency has not been independently verified; contact the maintainer through Issues for matching source assistance.

## 1.0.0 RC8 — Windows and Linux

[RC8 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc8) · [RC8 third-party notices and exact build manifests](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc8/RC8-Third-Party-Notices.zip). Use the exact package versions and licenses contained in the tested packages and the MSYS2/Ubuntu source repositories below. Earlier corresponding-source archives remain available. The full corresponding-source audit for every dependency has not been independently verified. Contact the maintainer through Issues for matching source assistance.

## 1.0.0 RC7 — Windows and Linux

[RC7 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc7) · [RC7 third-party notices and exact build manifests](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc7/RC7-Third-Party-Notices.zip). Extracted directly from the tested RC7 packages. Consult their exact BUILD-PACKAGES.txt and licenses for version-specific source records. The MSYS2 and Ubuntu source repositories listed below remain relevant; use the matching version rather than assuming all RC4/RC6 dependencies are unchanged. Earlier corresponding-source archives remain available. The full corresponding-source audit for every dependency has not been independently verified. Contact the maintainer through Issues for matching source assistance; proprietary application code is not included.

## 1.0.0 RC6 — Windows and Linux

[RC6 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc6) · [RC6 third-party notices and exact build manifests](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc6/RC6-Third-Party-Notices.zip). These were extracted from the original verified binary packages and include the runtime license files and exact package manifests. The Windows Qt Base 6.12.1-3, SVG and Image Formats 6.12.1-1, GLib 2.90.3-2 and GCC 16.2.0-9 match the RC4 versions listed below; Linux Qt Base, Qt Wayland, OpenCV and Python likewise use the versions listed below. Refer to the **RC6** manifest for all other versions and the relevant distribution source records. Earlier corresponding-source archives remain available. The full corresponding-source audit for all dependencies is not independently verified; contact the maintainer via Issues if any matching source cannot be obtained. The proprietary application source is not published.

## 1.0.0 RC4 — Windows and Linux

[RC4 release](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v1.0.0-rc4) · [RC4 third-party notices and exact build manifests](https://github.com/arminfelkel/DayZSuite-Downloads/releases/download/v1.0.0-rc4/RC4-Third-Party-Notices.zip).

Windows uses MSYS2 UCRT64 packages; package versions and source recipes are listed in the [MSYS2 package records](https://packages.msys2.org/) and [source directory](https://repo.msys2.org/mingw/sources/). The older exact-version Qt source archives below remain relevant to unchanged Qt packages (Qt Base 6.12.1-3, SVG and Image Formats 6.12.1-1). RC4 has newer GLib 2.90.3-2 and GCC 16.2.0-9, so do not substitute the .37 versions for these. Source recipes: [GLib](https://mirror.msys2.org/mingw/sources/mingw-w64-glib2-2.90.3-2.src.tar.zst) and [GCC](https://mirror.msys2.org/mingw/sources/mingw-w64-gcc-16.2.0-9.src.tar.zst). These links identify recipes, not separately verified complete allsource archives.

Linux uses Ubuntu 24.04 packages. Exact versions are recorded in the notices archive; upstream distribution source records include [Qt Base](https://launchpad.net/ubuntu/+source/qt6-base/6.4.2+dfsg-21.1build5), [Qt SVG](https://launchpad.net/ubuntu/+source/qt6-svg/6.4.2-4ubuntu3), [Qt Wayland](https://launchpad.net/ubuntu/+source/qt6-wayland/6.4.2-5build3), [OpenCV](https://launchpad.net/ubuntu/+source/opencv/4.6.0+dfsg-13.1ubuntu1), [Python](https://launchpad.net/ubuntu/+source/python3.12/3.12.3-1ubuntu0.19), and the [Ubuntu source archive](https://archive.ubuntu.com/ubuntu/pool/). The [AppImage runtime](https://github.com/AppImage/type2-runtime) and parser helper have separate licenses. LZOkay uses the same upstream reference below. The AppImage can be extracted with `--appimage-extract` and ABI-compatible dynamic libraries replaced in its extracted directory before running AppRun. Use the matching licenses and build sources. The proprietary application source is not distributed.

If a current exact source is unavailable at the referenced upstream distribution, contact the maintainer through the Issues page. The full corresponding-source audit for every RC4 dependency is not yet independently verified.

## Historical 0.9.9.9.40 Windows Alpha

The corresponding third-party library sources for these exact runtime versions are available as separate assets on the .37 release. They are intentionally reused rather than duplicated for .40. The normal portable ZIP contains the runtime, launcher, manuals, and license notices; no source download is needed to run the Studio. It does not contain DayZ Retexture Studio's proprietary C++ sources. The Windows binary uses dynamically linked Qt and other runtime libraries. The separate ODOL helper contains source and notices already included in the app bundle.

## Source recipes and corresponding source

MSYS2 UCRT64 package records list the exact package versions and links to source recipes. The source-only MSYS2 packages include packaging instructions and patches; a complete source archive must also include the upstream downloads referenced by the recipe. The release provides complete source bundles prepared from the listed versioned recipes using MSYS2 makepkg --allsource with source checksums verified. See BUILD-PACKAGES.txt in the portable ZIP.

| Package | Version | Source recipe archive |
|---|---|---|
| Qt Base | 6.12.1-3 | https://mirror.msys2.org/mingw/sources/mingw-w64-qt6-base-6.12.1-3.src.tar.zst |
| Qt SVG | 6.12.1-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-qt6-svg-6.12.1-1.src.tar.zst |
| Qt Image Formats | 6.12.1-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-qt6-imageformats-6.12.1-1.src.tar.zst |
| GLib | 2.90.3-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-glib2-2.90.3-1.src.tar.zst |
| libiconv | 1.19.1-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-libiconv-1.19.1-1.src.tar.zst |
| gettext runtime | 1.0-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-gettext-1.0-1.src.tar.zst |
| GCC runtime | 16.2.0-7 | https://mirror.msys2.org/mingw/sources/mingw-w64-gcc-16.2.0-7.src.tar.zst |
| XZ (if bundled) | 5.8.5-1 | https://mirror.msys2.org/mingw/sources/mingw-w64-xz-5.8.5-1.src.tar.zst |

LZOkay (MIT): https://github.com/AxioDL/lzokay/tree/3827d2139dae9c962fec388ba6bb64fc3d263169

The relevant runtime DLLs and Qt plugins are ordinary replaceable files next to the executable. Users may replace them with ABI-compatible modified versions; this distribution does not restrict modifications to LGPL libraries or reverse engineering needed to debug those modifications. Save copies of original DLLs, close the Studio, replace matching DLLs/plugins, then restart via the launcher. Rebuild libraries using the corresponding MSYS2 package recipes and matching UCRT64 toolchain. Preserve all third-party licenses.

## Downloads

See the [corresponding source release assets](https://github.com/arminfelkel/DayZSuite-Downloads/releases/tag/v0.9.9.9.37-alpha):

- `ThirdParty-QtBase-6.12.1-3-Source.zip`
- `ThirdParty-GCC-16.2.0-7-Source.zip`
- `ThirdParty-OtherRuntimeSources-0.9.9.9.37.zip`

SHA256 hashes are provided with the release.

