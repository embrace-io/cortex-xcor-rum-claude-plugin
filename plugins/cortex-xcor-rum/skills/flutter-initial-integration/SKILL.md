---
name: flutter-initial-integration
description: 'Use when the user wants to add the Cortex XCOR RUM (formerly Embrace) SDK to a mobile Flutter app for the first time, or when a fresh Flutter integration builds but the dashboard can''t verify it, for example "add the embrace package to this Flutter app," "pull in the pub.dev package embrace," "set up XCOR RUM in my Flutter project," "integrate Embrace on iOS and Android," "the dashboard says it is unable to verify the integration," or "no sessions from my Flutter app yet." Adds the `embrace` package, wires the Dart, iOS and Android start-up code for the package version that resolves, builds each platform to verify, and walks the user through producing a first session. Supports iOS and Android only. Problems in an existing integration on the iOS side are covered by `/cortex-xcor-rum:apple-doctor`, and on the Android side by `/cortex-xcor-rum:android-doctor`.'
---

# Cortex XCOR RUM Flutter initial integration

You are adding the Cortex XCOR RUM SDK to a mobile Flutter app for the first time. Your job:

- Add the `embrace` package from pub.dev.
- Start the SDK from Dart and from the iOS host app, and apply the Gradle plugin in the Android host app.
- Build each platform.
- Get one session to reach XCOR RUM so the dashboard can verify the integration.

Embrace was renamed Cortex XCOR RUM (often shortened to XCOR RUM). The package, native modules, config files and URLs still use "embrace" (`embrace` on pub.dev, `EmbraceIO`, `io.embrace`, `embrace-config.json`), so search the repo and the pub cache for those names.

A Flutter integration has three parts:

- **Dart.** `Embrace.instance.start` captures Flutter errors and Dart telemetry.
- **iOS.** The host app starts the Apple SDK in `AppDelegate`.
- **Android.** The host app applies the XCOR RUM Gradle plugin, which reads `embrace-config.json`. There is no native Android start call.

The `embrace` package pins the native SDK versions, so the native code must match the Apple and Android SDKs that the resolved package version depends on, not the latest native releases.

## Procedure

### 1. Preflight

1. Confirm the project is a Flutter app: `pubspec.yaml` has a `flutter` dependency, and `ios/` or `android/` exists. The SDK supports iOS and Android only. If the app also targets web, macOS, Windows or Linux, say that those targets stay uninstrumented. If one mobile platform directory is missing, integrate only the platform that exists and say so.
2. Check whether `pubspec.yaml` already depends on `embrace`. If it does, this is an existing integration: send the user to `/cortex-xcor-rum:apple-doctor` or `/cortex-xcor-rum:android-doctor` unless they only want the verification steps in section 6.
3. Run `git status`. If the working tree has uncommitted changes, tell the user so the integration diff stays separate, and ask whether to continue. If the current branch is the default branch, offer to create a branch or a git worktree first.
4. Ask whether the user wants iOS, Android or both, if it isn't clear. Then ask for one XCOR RUM App ID (5 characters) per platform. **XCOR RUM gives the iOS app and the Android app separate App IDs**, even when one Flutter codebase builds both, so say this when you ask. If the user gives only one App ID, ask which platform it belongs to and ask for the other. Don't reuse one App ID for both platforms: the platform that gets the wrong ID sends its sessions to the other platform's app, and the dashboard can't verify the integration for either.
5. Ask whether the user has separate App IDs for environments such as production, staging and development. This skill sets up one App ID per platform. If they have several, ask which environment to integrate now, and list per-environment set-up in the report (section 7).

### 2. Add the package and read the pinned native versions

1. Run `flutter pub add embrace`. If it exits with an error (for example, a Dart or Flutter SDK constraint the project doesn't meet), stop and report the relevant output lines. Otherwise read the resolved version from `pubspec.lock`.
2. Find the package in the pub cache (`~/.pub-cache/hosted/pub.dev/embrace-<version>`, or `$PUB_CACHE` if it is set) and read these files. They are the source of truth for the rest of the procedure:
   - `embrace_ios-<version>/ios/embrace_ios/Package.swift`: the pinned `embrace-apple-sdk` version and the minimum iOS version (`platforms`).
   - `embrace_android-<version>/android/gradle.properties`: the `emb_android_sdk` value, which is the XCOR RUM Android SDK and Gradle plugin version.
   - `embrace_android-<version>/android/build.gradle`: the plugin's `minSdk`.
   - `embrace-<version>/example/`: the package's example app. Its `lib/main.dart`, `ios/Runner/AppDelegate.swift`, `android/build.gradle`, `android/app/build.gradle` and `android/app/src/main/embrace-config.json` show the start-up code that matches this version.
3. The example app is authoritative. Where its code differs from the snippets below, follow the example app.

### 3. Check the native minimums

1. **iOS.** Compare `IPHONEOS_DEPLOYMENT_TARGET` in `ios/Runner.xcodeproj/project.pbxproj` with the minimum from `Package.swift`. If the app's target is lower, tell the user and confirm before you raise it.
2. **Android.** Read `minSdk` in `android/app/build.gradle.kts` or `android/app/build.gradle`. If it is a number lower than the plugin's `minSdk`, tell the user and confirm before you raise it. If it is `flutter.minSdkVersion`, the value comes from the Flutter SDK and isn't in the repo: skip the comparison, and if the Android build in section 5 fails with a manifest merger error about `minSdkVersion`, this is the cause.

### 4. Wire the start-up code

Don't build in this section. Section 5 builds both platforms after all the edits are in.

#### Dart

In `lib/main.dart`, import `package:embrace/embrace.dart` and wrap the existing `runApp` call. Keep the app's own widget and arguments unchanged:

```dart
Future<void> main() async {
  await Embrace.instance.start(
    action: () => runApp(MyApp()),
  );
}
```

If `main` already does work before `runApp` (for example `WidgetsFlutterBinding.ensureInitialized()` or other SDK set-up), keep that work and move only the `runApp` call into `action`.

#### iOS

Flutter's plugin tooling links `EmbraceIO` into the app target on the next build, so the Xcode project needs no edits for the dependency.

Start the Apple SDK in `ios/Runner/AppDelegate.swift` by overriding `init()`, so it starts before Flutter creates its engine. Keep every existing method and protocol conformance in the file:

```swift
import EmbraceIO
import Flutter
import UIKit

@main
@objc class AppDelegate: FlutterAppDelegate {
  override init() {
    super.init()
    do {
      try Embrace
        .setup(options: Embrace.Options(appId: "<IOS_APP_ID>", platform: .flutter))
        .start()
    } catch {
      print("Error starting Embrace: \(error.localizedDescription)")
    }
  }
  // Existing application(_:didFinishLaunchingWithOptions:) and engine methods stay as they are.
}
```

`Embrace.Options(appId:platform:)` installs the default capture services and crash reporter. Pass `captureServices:` and `crashReporter:` explicitly only when the user wants extra services, such as push notification capture, and copy the form from the example app.

#### Android

The `embrace_android` plugin's Gradle script reads the `emb_android_sdk` property and fails the build with `Missing 'emb_android_sdk' in gradle.properties` when it is absent.

1. Append `emb_android_sdk=<version from step 2>` to `android/gradle.properties`.
2. Put the XCOR RUM Gradle plugin on the build classpath in the root build file. For `android/build.gradle.kts`, add at the top:

   ```kotlin
   buildscript {
       repositories {
           google()
           mavenCentral()
       }
       dependencies {
           classpath("io.embrace:embrace-gradle-plugin:${project.property("emb_android_sdk")}")
       }
   }
   ```

   For a Groovy `android/build.gradle`, use the `buildscript` block from the example app.
3. Apply the plugin in the app module, after the existing `plugins` block: `apply(plugin = "io.embrace.gradle")` in `android/app/build.gradle.kts`, or `apply plugin: "io.embrace.gradle"` in Groovy.
4. Create `android/app/src/main/embrace-config.json` without an `api_token`, so the file holds no credential and can be committed:

   ```json
   {
       "app_id": "<ANDROID_APP_ID>",
       "ndk_enabled": true,
       "sdk_config": {
           "app_framework": "flutter"
       }
   }
   ```

   The SDK reads only `app_id` at runtime. The Gradle plugin uses the API token to upload R8 mapping files and NDK symbols from release builds, and reads it from the `EMBRACE_API_TOKEN` environment variable when the file has no `api_token`. Section 7 tells the user how to set it.

### 5. Build to verify

Tell the user which command you're about to run, then run:

1. `flutter analyze`.
2. `flutter build ios --release --no-codesign` for iOS. The first build resolves the Apple SDK packages, which can take several minutes.
3. `flutter build apk --debug` for Android.

Fix XCOR RUM errors and rebuild. If a build fails for a reason unrelated to the integration (no network for the Gradle download, a signing team, a pre-existing error), report it with the relevant output lines and continue with the other platform. Say clearly which platforms built and which didn't.

### 6. Produce a first session

The dashboard verifies the integration when it receives a session. A build that compiles doesn't prove that, so walk the user through producing one:

1. Find a device with `flutter devices`. If the user wants you to launch it, run `flutter run --release -d <device id>`. Debug builds on a physical iOS device can only be launched from Flutter tooling and can stall while Xcode attaches a debugger, so release mode is the reliable way to verify. Release builds don't print the app's logs to the terminal.
2. Ask the user to use the app for 10 to 20 seconds, then send it to the background with the Home gesture. **Don't force-quit or terminate the process.** The SDK uploads a session when the app moves to the background. A terminated process skips that upload, so the session isn't sent until the next launch, and the dashboard reports that it can't verify the integration.
3. After about a minute, ask the user to check the dashboard. If XCOR RUM MCP tools are available, under any server name, query sessions with each platform's App ID to confirm that data arrived for that platform. If a tool responds, even with an error such as an unknown App ID, the connection works: don't suggest signing in with `/mcp`.
4. If no session arrives after the app was backgrounded, check these in order:
   - `AppDelegate.swift` holds the iOS App ID, `embrace-config.json` holds the Android App ID, and the two differ.
   - **Android:** the merged manifest still contains `androidx.startup.InitializationProvider`. The SDK needs it for lifecycle callbacks, and a `tools:node="remove"` on that provider (often added to disable only the WorkManager initializer) stops sessions from opening. Search `android/app/src/main/AndroidManifest.xml` and the build's merged manifest under `build/app/intermediates/merged_manifests/` for it.
   - **Network:** the device's network allows outbound HTTPS to `*.emb-api.com`. Corporate and some test-lab networks block it. The SDK caches sessions on the device and sends them on a later launch from a network that allows it.

   If all of these check out, send the user to the platform's doctor skill.

### 7. Report

Report the package version, the App ID used for each platform, the native SDK versions it pins, every file you changed, which builds passed, and whether a session was confirmed. Then cover:

- **Android API token.** Release builds upload R8 mapping files and NDK symbols only when the Gradle plugin has an API token. Set `EMBRACE_API_TOKEN` in the environment of release builds, for example as a CI secret. Without it, release builds still succeed, but their stack traces show up obfuscated in the dashboard. Debug builds skip uploads whether or not a token is set. A team that prefers a file can put the token in a release-only `android/app/src/release/embrace-config.json`, which is then a credential in the repo.
- **iOS hangs.** Hangs reported for the iOS side of a Flutter app are false positives from Flutter engine work, not real main-thread blocks.
- **Not set up by this skill:** dSYM upload for symbolicated iOS crashes (see `/cortex-xcor-rum:apple-doctor`), network capture or custom spans beyond the SDK defaults, and separate App IDs per environment. Per-environment set-up uses a per-variant `embrace-config.json` on Android (`android/app/src/<flavor or build type>/`) and a build-configuration-specific App ID on iOS.

## Hard rules

- **Never reproduce secrets.** Before you quote a file or build output, replace every credential with `<redacted>`: `api_token` in `embrace-config.json`, any `*_TOKEN`, `*_KEY`, `*_SECRET` or `*PASSWORD*` value, signing and keystore values, repository credentials and `Authorization` headers. Don't ask for the API token or write it to any file. If the user pastes it, don't repeat it. Don't read `.env` files, keystores, `local.properties` or provisioning profiles. Quote only the lines that support a change, never a whole file.
- **Run only the commands this procedure names:** `git status`, `git checkout -b`, `git worktree add`, `flutter pub add embrace`, `flutter pub get`, `flutter analyze`, `flutter build`, `flutter devices` and `flutter run`. Say which command you're about to run before you run it. Don't commit, push, or run other scripts or network commands. When you need anything else, give the command to the user to run and ask for the output.
- **Follow the resolved package version.** Read native SDK versions and start-up code from the pub cache. Don't invent APIs, and don't upgrade the native SDKs past what the package pins.
- **Edit only what the integration needs:** `pubspec.yaml`, `pubspec.lock`, `lib/main.dart`, `AppDelegate.swift`, the Gradle files, `gradle.properties`, `embrace-config.json` and, after the user confirms, the iOS deployment target and Android `minSdk`. Never delete a file.
- **Call the product XCOR RUM** in your answers, even when the user says Embrace. Code, package and file names stay as they are.

## What this skill does NOT do

- Diagnose an existing integration. Send iOS-side problems to `/cortex-xcor-rum:apple-doctor` and Android-side problems to `/cortex-xcor-rum:android-doctor`.
- Instrument Flutter web or desktop targets.
- Integrate the native Apple or Android SDKs into apps that aren't Flutter apps.
- Upgrade an existing `embrace` package version.
