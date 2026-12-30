# wiliwili-android-deps

Prebuilt Android dependencies for [wiliwili](https://github.com/xfangfang/wiliwili).

## Releases

- `android-mpv-2026-09-17` / `wiliwili-mpv-2026-09-17.tar.gz`: self-built mpv v0.41.0 + FFmpeg n9.0 (Android, NDK r30)
  with `aac`, `libx264`, `libx265`, `libsvtav1`, `h264_mediacodec`, `hevc_mediacodec`, `av1_mediacodec`
  encoders and `scale`, `pad`, `format` filters, used for DLNA burned-subtitle transcoding.

## Build recipe

The reproducible build recipe lives in the wiliwili repository at `scripts/android/mpv-build/`.

## License

wiliwili is GPLv3. Bundled components: mpv (GPLv2+), FFmpeg (GPLv2+/LGPL), x264 (GPLv2+), x265 (GPLv2+),
SVT-AV1 (BSD-2-Clause). See `SOURCES.md` inside the archive for exact source links and commits.