# FFmpeg-Kit Custom Build Instructions

This repo contains a fork of now-archived ffmpeg-kit repo. We keep it to maintain and own building process, to ensure ffmpeg libraries used by Promethean / Explain Everything are clear of any proprietary (GPL-licenced) parts.

## 📁 Location
This is the **PROMETHEAN fork** of ffmpeg-kit with fixes for building and packaging ffmpeg-min AAR ready to be imported to our projects.

## 🔨 Building

Edit environment variables in `./build-all-architectures.sh`, make sure it's executable and run it:

```bash
# Run from the ffmpeg-kit directory
./build-all-architectures.sh
```

**AAR Output Location:**
```
prebuilt/bundle-android-aar/ffmpeg-kit/ffmpeg-kit.aar
```

### 🚀 **Using the Built AAR**
1. **Run the build:**
   ```bash
   ./build-all-architectures.sh
   ```

2. **Copy to your project:**
   ```bash
   cp prebuilt/bundle-android-aar/ffmpeg-kit/ffmpeg-kit.aar /path/to/your/android/project/app/libs/
   ```

3. **Update build.gradle:**
   ```gradle
   dependencies {
       // Custom built AAR with x86 support
       implementation files('libs/ffmpeg-kit.aar')
       
       // Required dependency for FFmpeg-kit
       implementation 'com.arthenica:smart-exception-java:0.2.1'
   }
   ```

   **Note:** The smart-exception dependency is required because local AAR files don't automatically resolve transitive dependencies.

## 🩹 FFmpeg source patches

Besides the changes of ffmpeg-kit itself (thread local log levels in `libavutil/log.c`, the SAF protocol in
`libavformat/file.c`, `libavformat/protocols.c`, `libavutil/file.*`), `scripts/android/ffmpeg.sh` applies these patches
to the FFmpeg source (`src/ffmpeg`) before building:

- `tools/patch/ffmpeg/libavcodec_tiff.patch`: the tiff decoder of FFmpeg 6.0+ rejects a TIFF without the RowsPerStrip
  tag in one strip of all components ("rps 0 invalid"), e.g. the RGBA images of ActivInspire flipcharts, which
  FFmpeg 5.1 decoded. Without the tag the whole image is one strip, as in the TIFF specification. Check whether it
  still applies when moving to another FFmpeg version (unfixed upstream up to n9.1).

## 📃 References

- <https://github.com/arthenica/ffmpeg-kit/wiki/How-to-Decrease-Binary-Size>
- <https://github.com/explaineverything/ffmpeg-kit>
