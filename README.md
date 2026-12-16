# AndroidModule

A collection of Java libraries for Android and JVM development: files, archives, encryption, networking, QR codes, storage, media, root utilities and UI components.

## Modules

| Module | Type | Package | Min SDK | What's inside |
|---|---|---|---|---|
| [`Senestro`](Senestro) | Java library | `com.senestro` | n/a | AES, CSRF tokens, archives, HTTP clients, QR codes, file helpers, socket server |
| [`SenestroAndroid`](SenestroAndroid) | Android library | `com.official.senestro.core` | 24 | Storage/SAF, networking, WebSockets, root utilities, media playback and recording, UI components |
| [`SenestroAndroidVideoAndAudio`](SenestroAndroidVideoAndAudio) | Android library | `com.official.senestro.video.audio.ffmpeg` | 21 (declared) | Audio conversion, PCM encoding, video transcoding with FFmpeg |

`SenestroAndroidVideoAndAudio` depends on `SenestroAndroid`, so its effective minimum SDK is 24.

## Features

- **Files and storage:** `XFile`, `AdvanceFile`, `SAFManager`, `StorageUtils`, `StorageObserver`, `AdvanceFilePicker`
- **Archives:** ZIP (with passwords), TAR, GZIP, BZIP2
- **Security:** `Aes`, `AESUtils`, `CryptoUtils`, `SecureSharedPreference`
- **Networking:** OkHttp wrappers, local HTTP servers, WebSocket client/server, Socket.IO client, `AdvanceWifi`
- **Media:** ExoPlayer activity, audio/media recorders, waveform views, FFmpeg conversion and transcoding
- **UI:** dialogs, progress dialogs, material toasts, floating views and video, animations, gesture helpers
- **System:** `RootUtils`, `IRBlaster`, `ApkInfoExtractor`, `PackageLauncher`, notifications, clipboard, permissions

## Requirements

- JDK 11 or newer
- Android Studio and Android SDK 35 for the Android modules

## Installation

The modules are used as local Gradle projects.

1. Clone the repository:

   ```bash
   git clone https://github.com/SenestroDev/AndroidModule.git
   ```

2. Copy the modules you need into your project's root directory.

3. Include them in `settings.gradle.kts`:

   ```kotlin
   include(":SenestroAndroid")
   include(":SenestroAndroidVideoAndAudio") // optional
   ```

4. Add them to your app's `build.gradle.kts`:

   ```kotlin
   dependencies {
       implementation(project(":SenestroAndroid"))
       implementation(project(":SenestroAndroidVideoAndAudio")) // optional
   }
   ```

Your project must provide the Android Gradle Plugin and the `google()` and `mavenCentral()` repositories. Some dependencies may need additional repositories.

## Usage

### AES encryption

```java
import com.senestro.Aes;
import java.nio.charset.StandardCharsets;
import java.security.SecureRandom;

byte[] key = new byte[32];
new SecureRandom().nextBytes(key);

Aes.EncryptResult enc = Aes.encrypt("Hello".getBytes(StandardCharsets.UTF_8), key);
Aes.DecryptResult dec = Aes.decrypt(enc.getResultBytes(), key, enc.getIvBytes());

String text = new String(dec.getResultBytes(), StandardCharsets.UTF_8);
```

### Archives

```java
import com.senestro.Archive;
import java.io.File;

Archive.createZipFromPath(new File("backup.zip"), "data", "password", "My backup", false);
Archive.extractZip(new File("backup.zip"), "restored", null, "password");
```

### QR codes on Android

```java
import com.official.senestro.core.QrCode;

QrCode qr = new QrCode(this, this); // Context, Activity
Bitmap bitmap = qr.createQrCode("https://example.com", 512, 512);
String value = qr.readQrCode(bitmap);
```

### Clipboard

```java
import com.official.senestro.core.utils.ClipboardUtils;

new ClipboardUtils(context).copy("label", "Text to copy");
```

### Root commands

```java
import com.official.senestro.core.utils.RootUtils;

RootUtils root = new RootUtils(context);
if (root.isRooted() && root.requestRootAccess()) {
    root.executeCommand("id", null);
}
```

## Project structure

```
AndroidModule/
├── Senestro/                       # Java library
├── SenestroAndroid/                # Core Android library
└── SenestroAndroidVideoAndAudio/   # FFmpeg audio/video add-on
```

## Notes

- `SenestroAndroid` declares a large set of permissions (camera, microphone, location, overlay and more), which will merge into your app's manifest. Review them and remove what you don't need with `tools:node="remove"`.
- The FFmpeg module uses `mobile-ffmpeg`, which has been retired upstream and may be difficult to resolve.
- `com.senestro.Csrf` currently uses a hardcoded key and should not be used in production as is.

## Author

[SenestroDev](https://github.com/SenestroDev)
