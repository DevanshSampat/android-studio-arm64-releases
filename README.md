# Android Studio for Windows on ARM (Unofficial)

> **Unofficial build.** This is an independent project. It is not made, endorsed or supported by Google. Android and Android Studio are trademarks of Google LLC.

This repository publishes a native build of Android Studio for **Windows on ARM**: Windows 11 ARM64 PCs such as Snapdragon X Elite and Snapdragon X Plus laptops. It comes with an Android Emulator that runs on Windows Hypervisor Platform, so you can build and run Android apps on an ARM64 Windows laptop without x64 emulation for the IDE.

## Download

Get `AndroidStudio-2026.2.3-Windows-ARM64-Setup.exe` (about 1.5 GB) from the [latest release](https://github.com/DevanshSampat/android-studio-arm64-releases/releases/latest). It installs Android Studio Rabbit 3 (2026.2.3) and the Android Emulator.

The installer isn't signed with a commercial certificate, so SmartScreen may say it "prevented an unrecognized app from starting". Choose **More info**, then **Run anyway**. Or unblock it first in PowerShell:

```powershell
Unblock-File -Path .\AndroidStudio-2026.2.3-Windows-ARM64-Setup.exe
```

## If you used Google's x64 Android Studio before

Gradle may still build with the x64 JDKs it downloaded while you used Google's x64 Studio. They work, but run under Windows' x64 emulation, so Kotlin compilation, KSP and javac take two to several times longer. Gradle doesn't replace them on its own, because it reuses any installed JDK that matches the version a project asks for. To switch to ARM64:

1. Close Android Studio.
2. In `%USERPROFILE%\.gradle\jdks`, delete the folders with `amd64` or `x64` in their names.
3. Open Android Studio and sync your project. Gradle downloads ARM64 JDKs when a project asks for one.
4. In **Settings > Build, Execution, Deployment > Build Tools > Gradle**, check that **Gradle JDK** isn't an x64 JDK.

If a build then fails with "Supplied javaHome must be a valid directory", delete the project's `.gradle\configuration-cache` folder and build again.

## What this build is

Google publishes Android Studio for Windows on x64 only. This build runs natively on ARM64:

- **Android Studio's own code** is Google's official Rabbit 3 release, unchanged. Its Java code is the same on every platform.
- **Compose tool windows**, such as the Gemini agent panel, render through Direct3D 12 straight to the screen at your display's refresh rate (120 Hz on most Snapdragon X laptops). Studio normally copies each of their frames through the CPU into Swing, which held them near 60 fps with stutter on ARM64. This takes one launch option and a one-string change in JetBrains' Jewel library.
- **Everything that loads into the IDE process is ARM64:** the JetBrains Runtime (Java 25), the launcher and its helpers, and the native libraries for JNA, Skiko, pty4j and SQLite. These come from JetBrains' IntelliJ IDEA for Windows ARM64 on the same platform build (262.10968.63), so each one matches the Java code that calls it.
- **Layoutlib** (XML and Compose previews) uses ARM64 builds of `layoutlib_jni.dll` and `libandroid_runtime.dll`, compiled from AOSP in [layoutlib-windows-arm64](https://github.com/DevanshSampat/layoutlib-windows-arm64).
- **Robolectric** unit tests (native graphics, fonts, HWUI and SQLite) run natively on ARM64 through a bundled runtime loader and Gradle init script that reuse Layoutlib's `libandroid_runtime.dll`.
- **Device mirroring** of physical phones over USB or Wi-Fi decodes on the GPU through an ARM64 build of Google's Media Foundation decoder (`video_decoder.dll`) for H.264, HEVC, VP8 and VP9, and uses ARM64 builds of FFmpeg 7.1.1 and its JavaCPP bindings, which Google ships for x64 only, for everything else.
- **Running Devices** converts emulator frames with an ARM64 build of `image_converter.dll`, so Studio doesn't fall back to its slow Java loop.
- **WebP images** open, and Convert to WebP works, through an ARM64 build of libwebp 1.6.0 with the JNI wrapper Studio uses (`webp_jni.dll`).
- **Font previews** work through an ARM64 build of the OpenType Sanitizer (OTS 9.3.0, `ots_jni.dll`), which Studio runs every font file through before showing it.
- The standalone Profiler launcher (`bin\profiler.exe`) and the agent Studio uses to measure its own memory (`jni_object_tagger.dll`) are ARM64 too.
- **The tools Studio starts as separate programs** are ARM64 as well: clangd (C/C++ code analysis) and LLDB (the native debugger) from JetBrains' CLion for Windows ARM64 on the same platform build; the Profiler's trace processor and trace converter, built from the same Perfetto sources Google uses; and the Gemini plugin's local model server, llama.cpp's own Windows ARM64 release of the version Google ships.
- The About screen says "Unofficial Windows ARM64 build".

One tool stays x64 and runs under Windows' x64 emulation: `simpleperf.exe`, which converts native CPU recordings in the Profiler. It still works, only more slowly. Nothing Studio loads into its own process is x64.

The assembly script is `installer/assemble_studio.py` in [android-emulator-windows-arm64](https://github.com/DevanshSampat/android-emulator-windows-arm64).

## Related repositories

- [android-emulator-windows-arm64](https://github.com/DevanshSampat/android-emulator-windows-arm64): the Android Emulator for Windows ARM64, the installer and the Studio assembly script.
- [layoutlib-windows-arm64](https://github.com/DevanshSampat/layoutlib-windows-arm64): native Windows ARM64 Layoutlib.
- [android-studio-tools-base-arm64](https://github.com/DevanshSampat/android-studio-tools-base-arm64) and [android-studio-tools-adt-idea-arm64](https://github.com/DevanshSampat/android-studio-tools-adt-idea-arm64): the Bazel setup used to build the 2026.2.1 releases from source. Rabbit 2 and later releases use Google's published Studio code instead.
