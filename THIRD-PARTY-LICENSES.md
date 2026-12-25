# Third-Party Licenses for the Dash Home Windows Installer

The Dash Home Windows installer (DashHome-Setup.exe) includes third-party software. This file gives the required notices, license text and source-code information for that software.

## FFmpeg and FFprobe

Dash Home includes **FFmpeg** and **FFprobe**, version **6.1.1**, from the Windows build **6.1.1-essentials_build-www.gyan.dev** published by Gyan Doshi (gyan.dev).

- FFmpeg is copyright the FFmpeg developers. See https://ffmpeg.org/copyright.html
- FFmpeg project: https://ffmpeg.org
- Build provider: https://www.gyan.dev/ffmpeg/builds/ and https://github.com/GyanD/codexffmpeg

Installed locations inside Dash Home:

- `resources\app.asar.unpacked\node_modules\ffmpeg-static\ffmpeg.exe`
- `resources\app.asar.unpacked\node_modules\ffprobe-static\bin\win32\x64\ffprobe.exe`

Dash Home runs these programs as separate command-line processes. They are not modified.

### License

This build is configured with `--enable-gpl --enable-version3`, which makes it licensed under the **GNU General Public License, version 3 or later (GPL-3.0-or-later)**. The complete license text is in [COPYING-GPLv3.txt](COPYING-GPLv3.txt) in this repository, and at https://www.gnu.org/licenses/gpl-3.0.html.

The build configuration reported by the bundled ffmpeg.exe is:

```
--enable-gpl --enable-version3 --enable-static --pkg-config=pkgconf --disable-w32threads --disable-autodetect --enable-fontconfig --enable-iconv --enable-gnutls --enable-libxml2 --enable-gmp --enable-bzlib --enable-lzma --enable-zlib --enable-libsrt --enable-libssh --enable-libzmq --enable-avisynth --enable-sdl2 --enable-libwebp --enable-libx264 --enable-libx265 --enable-libxvid --enable-libaom --enable-libopenjpeg --enable-libvpx --enable-mediafoundation --enable-libass --enable-libfreetype --enable-libfribidi --enable-libharfbuzz --enable-libvidstab --enable-libvmaf --enable-libzimg --enable-amf --enable-cuda-llvm --enable-cuvid --enable-ffnvcodec --enable-nvdec --enable-nvenc --enable-dxva2 --enable-d3d11va --enable-libvpl --enable-libgme --enable-libopenmpt --enable-libopencore-amrwb --enable-libmp3lame --enable-libtheora --enable-libvo-amrwbenc --enable-libgsm --enable-libopencore-amrnb --enable-libopus --enable-libspeex --enable-libvorbis --enable-librubberband
```

The bundled programs include GPL-licensed libraries such as x264 and x265, and other libraries under their own licenses.

File identification (SHA-256), from DashHome-Setup 0.8.82:

- ffmpeg.exe: `04e1307997530f9cf2fe35cba2ca7e8875ca91da02f89d6c7243df819c94ad00`
- ffprobe.exe: `4303ec85855340689b1f8aa5d9c1dc06ef3e3090682de3034edc3fca2b0798d5`

### Corresponding source code

The corresponding source code for FFmpeg 6.1.1 is available from the FFmpeg project:

- FFmpeg 6.1.1 source release: https://ffmpeg.org/releases/ffmpeg-6.1.1.tar.xz
- FFmpeg source releases index: https://ffmpeg.org/releases/
- FFmpeg source repository: https://github.com/FFmpeg/FFmpeg (the Gyan 6.1.1 build was made from FFmpeg commit e38092ef93: https://github.com/FFmpeg/FFmpeg/commit/e38092ef93)
- Build scripts used by the build provider: https://github.com/GyanD/codexffmpeg/tree/6.1.1
- Build provider release page: https://github.com/GyanD/codexffmpeg/releases/tag/6.1.1

The source code for the external libraries enabled in the configuration above is available from each library's own project.

### Written offer for corresponding source code

Radler Publishing & Media LLC offers to provide any third party, for a charge no more than the cost of physically performing source distribution, a complete machine-readable copy of the corresponding source code for the FFmpeg and FFprobe programs distributed with the Dash Home installer, under the GNU General Public License version 3. This offer is valid for at least three years from the date you received the installer, and for as long as Radler Publishing & Media LLC distributes these programs or offers spare parts or customer support for them.

To request the source code, contact Radler Publishing & Media LLC through https://markradler.com and state "Dash Home FFmpeg source request" and the Dash Home version.

You may also obtain the FFmpeg and FFprobe programs directly from the build provider at the links above.

## Electron and Chromium

Dash Home is built on Electron, which includes Chromium. Their license notices are installed with Dash Home as `LICENSE.electron.txt` and `LICENSES.chromium.html`.

## Other components

Other third-party packages included in Dash Home remain under their own licenses.

---

© Radler Publishing & Media LLC. This notice concerns third-party software only.
