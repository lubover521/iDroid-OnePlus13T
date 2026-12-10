# Fork notes: OnePlus 13T adaptation

This fork of [tiann/iDroid](https://github.com/tiann/iDroid) adapts iDroid for the
OnePlus 13T (PKX110, Snapdragon 8 Elite / SM8750, Adreno 830, ColorOS).

## Identity (per TRADEMARKS.md)

- Android package: `io.github.lubover521.idroid` (was `dev.idroid.panel`);
  the Java package moved with it, and the JNI exports in `app/jni/display.c`
  were renamed to match.
- App label: "iDroid (13T fork)"; launcher/boot picture recoloured
  (`#3DDC84` -> `#FF7A1A` in the app's drawables and boot animation).
- iOS-side launchd labels (`dev.idroid.installd`, `dev.idroid.dns`,
  `dev.idroid.audio`) are unchanged: they are internal guest identifiers,
  not the Android package identity.

## Building

CI (`.github/workflows/apk.yml`) builds the APK on a Mac runner on pushes to
`main`. Signing uses the repository secret `ANDROID_KEYSTORE` (base64 of a
PKCS12 keystore, password `android`, alias `debug`), so fork builds install
over each other. Without the secret each run signs with a throwaway key and
every install would need an uninstall first (losing the downloaded firmware).

## Adaptation log

- Baseline: fork identity rename only; no functional changes yet.
  Next: first boot on the 13T, then fix what ColorOS/Adreno 830 breaks,
  driven by the app's shared logs.
