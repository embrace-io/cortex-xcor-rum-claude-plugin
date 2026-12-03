---
name: flutter-integrate
description: 'Use when the user wants to add the Cortex XCOR RUM (formerly Embrace) SDK to a Flutter app, or when a fresh Flutter integration builds but the dashboard can''t verify it, for example "add the embrace package to this Flutter app," "pull in the pub.dev package embrace," "set up XCOR RUM in my Flutter project," "integrate Embrace on iOS and Android," "the dashboard says it is unable to verify the integration," or "no sessions from my Flutter app yet." Adds the `embrace` package, wires the Dart, iOS and Android start-up code for the package version that resolves, builds each platform to verify, and walks the user through producing a first session. Problems in an existing integration on the iOS side are covered by `/cortex-xcor-rum:apple-doctor`, and on the Android side by `/cortex-xcor-rum:android-doctor`.'
---

# Cortex XCOR RUM Flutter integration

You are adding the Cortex XCOR RUM SDK to a Flutter app. Your job: add the `embrace` package from pub.dev, start the SDK from Dart and from each native host app, build each platform, and get one session to reach XCOR RUM so the dashboard can verify the integration.

Embrace was renamed Cortex XCOR RUM (often shortened to XCOR RUM). The package, native modules, config files and URLs still use "embrace" (`embrace` on pub.dev, `EmbraceIO`, `io.embrace`, `embrace-config.json`), so search the repo and the pub cache for those names.

A Flutter integration has three parts. The Dart call `Embrace.instance.start` captures Flutter errors and Dart telemetry. The iOS host app starts the Apple SDK in `AppDelegate`. The Android host app applies the XCOR RUM Gradle plugin and reads `embrace-config.json`. The `embrace` package pins the native SDK versions, so the native code must match the Apple and Android SDKs that the resolved package version depends on, not the latest native releases.

## Procedure

### 1. Preflight

1. Confirm the project is a Flutter app: `pubspec.yaml` has a `flutter` dependency, and `ios/` and `android/` exist. If one platform directory is missing, integrate only the platforms that exist and say so.
2. Grep `pubspec.yaml` for `embrace`. If the package is already a dependency, this is an existing integration: send the user to `/cortex-xcor-rum:apple-doctor` or `/cortex-xcor-rum:android-doctor` unless they only want the verification steps in section 5.
3. Run `git status`. If the working tree has uncommitted changes, tell the user so the integration diff stays separate, and ask whether to continue. If the current branch is the default branch, offer to create a branch first.
4. Ask which platforms the user wants if it isn't clear. Then ask for one XCOR RUM App ID (5 characters) per platform, plus the API token if Android is in scope. **XCOR RUM gives the iOS app and the Android app separate App IDs**, even when one Flutter codebase builds both, so say this when you ask. If the user gives only one App ID, ask which platform it belongs to and ask for the other. Don't reuse one App ID for both platforms: the platform that gets the wrong ID sends its sessions to the other platform's app, and the dashboard can't verify the integration for either. Never repeat the token back in your answers.

### 2. Add the package and read the pinned native versions

1. Run `flutter pub add embrace`. Read the resolved version from `pubspec.lock`.
2. Find the package in the pub cache (`~/.pub-cache/hosted/pub.dev/embrace-<version>`, or `$PUB_CACHE` if it is set) and read these files. They are the source of truth for the rest of the procedure:
   - `embrace_ios-<version>/ios/embrace_ios.podspec` and `embrace_ios-<version>/ios/embrace_ios/Package.swift`: the pinned `EmbraceIO` version and the minimum iOS version.
   - `embrace_android-<version>/android/gradle.properties`: the `emb_android_sdk` value, which is the XCOR RUM Android SDK and Gradle plugin version.
   - `embrace-<version>/example/`: the package's example app. Its `lib/main.dart`, `ios/Runner/AppDelegate.swift`, `android/build.gradle`, `android/app/build.gradle` and `android/app/src/main/embrace-config.json` show the start-up code that matches this version.
3. If the example app's code differs from the snippets below, follow the example app. The snippets were verified with `embrace` 4.9.0, which pins `EmbraceIO` 6.21.0 and `emb_android_sdk` 8.4.0. A different major version of either native SDK can change the API.

### 3. Wire the start-up code

**Dart.** In `lib/main.dart`, import `package:embrace/embrace.dart` and wrap the existing `runApp` call. Keep the app's own widget and arguments unchanged:

```dart
Future<void> main() async {
  await Embrace.instance.start(
    action: () => runApp(MyApp()),
  );
}
```

If `main` already does work before `runApp` (for example `WidgetsFlutterBinding.ensureInitialized()` or other SDK set-up), keep that work and move only the `runApp` call into `action`.

**iOS.** Check how the iOS project gets plugins. If `ios/Podfile` exists, it uses CocoaPods and the next build runs `pod install`. If there is no `Podfile` and `ios/Runner.xcodeproj/project.pbxproj` references `FlutterGeneratedPluginSwiftPackage`, it uses Swift Package Manager and Xcode resolves `embrace-apple-sdk` on the next build. Either way, `import EmbraceIO` works in the app target, so no project edits are needed.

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

In `EmbraceIO` 6.21.0, `Embrace.Options(appId:platform:)` installs the automatic capture services and `KSCrashReporter`, so crash reporting is on without more options. Pass `captureServices:` and `crashReporter:` explicitly only when the user wants extra services, such as push notification capture, and copy the form from the example app.

Check that the iOS deployment target in `project.pbxproj` meets the minimum from step 2. If it doesn't, tell the user and confirm before you raise it.

**Android.** The `embrace_android` plugin's Gradle script reads the `emb_android_sdk` property and fails the build with `Missing 'emb_android_sdk' in gradle.properties` when it is absent.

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
4. Create `android/app/src/main/embrace-config.json`:

   ```json
   {
       "app_id": "<ANDROID_APP_ID>",
       "api_token": "<API_TOKEN>",
       "ndk_enabled": true,
       "sdk_config": {
           "app_framework": "flutter"
       }
   }
   ```

5. Tell the user that `embrace-config.json` now holds their API token, which is a credential. Ask whether to add the file to `.gitignore`. If they do, their CI must write the file before the Android build.

### 4. Build to verify

Tell the user which command you're about to run, then run:

1. `flutter analyze`.
2. `flutter build ios --release --no-codesign` for iOS. The first build resolves the Apple SDK packages, which can take several minutes.
3. `flutter build apk --debug` for Android.

Fix XCOR RUM errors and rebuild. If a build fails for a reason unrelated to the integration (no network for the Gradle download, a signing team, a pre-existing error), report it with the relevant output lines and continue with the other platform. Say clearly which platforms built and which didn't.

### 5. Produce a first session

The dashboard verifies the integration when it receives a session. A build that compiles doesn't prove that, so walk the user through producing one:

1. Find a device with `flutter devices`. If the user wants you to launch it, run `flutter run --release -d <device id>`. Debug builds on a physical iOS device can only be launched from Flutter tooling and can stall while Xcode attaches a debugger, so release mode is the reliable way to verify. Release builds don't print the app's logs to the terminal.
2. Ask the user to use the app for 10 to 20 seconds, then send it to the background with the Home gesture. **Don't force-quit or terminate the process.** The SDK uploads a session when the app moves to the background. A terminated process skips that upload, so the session isn't sent until the next launch, and the dashboard reports that it can't verify the integration.
3. After about a minute, ask the user to check the dashboard. If XCOR RUM MCP tools are available, under any server name, query sessions with each platform's App ID to confirm that data arrived for that platform. If a tool responds, even with an error such as an unknown App ID, the connection works: don't suggest signing in with `/mcp`.
4. If no session arrives after the app was backgrounded, check that `AppDelegate.swift` holds the iOS App ID and `embrace-config.json` holds the Android App ID, and that the two differ. Then send the user to the platform's doctor skill.

### 6. Report

Report the package version, the App ID used for each platform, the native SDK versions it pins, every file you changed, which builds passed, and whether a session was confirmed. List what this skill doesn't set up: dSYM upload for symbolicated iOS crashes (see `/cortex-xcor-rum:apple-doctor`), and network capture or custom spans beyond the SDK defaults.

## Hard rules

- **Never reproduce secrets.** Before you quote a file or build output, replace every credential with `<redacted>`: `api_token` in `embrace-config.json`, any `*_TOKEN`, `*_KEY`, `*_SECRET` or `*PASSWORD*` value, signing and keystore values, repository credentials and `Authorization` headers. Write the API token only into `embrace-config.json` and never echo it in an answer. Don't read `.env` files, keystores, `local.properties` or provisioning profiles. Quote only the lines that support a change, never a whole file.
- **Run only the commands this procedure names:** `git status`, `git checkout -b`, `flutter pub add embrace`, `flutter pub get`, `flutter analyze`, `flutter build`, `flutter devices` and `flutter run`. Say which command you're about to run before you run it. Don't commit, push, or run other scripts or network commands. When you need anything else, give the command to the user to run and ask for the output.
- **Follow the resolved package version.** Read native SDK versions and start-up code from the pub cache. Don't invent APIs, and don't upgrade the native SDKs past what the package pins.
- **Edit only what the integration needs:** `pubspec.yaml`, `pubspec.lock`, `lib/main.dart`, `AppDelegate.swift`, the Gradle files, `gradle.properties`, `embrace-config.json` and, after the user confirms, the iOS deployment target and `.gitignore`. Never delete a file.
- **Call the product XCOR RUM** in your answers, even when the user says Embrace. Code, package and file names stay as they are.

## What this skill does NOT do

- Diagnose an existing integration. Send iOS-side problems to `/cortex-xcor-rum:apple-doctor` and Android-side problems to `/cortex-xcor-rum:android-doctor`.
- Integrate the native Apple or Android SDKs into apps that aren't Flutter apps.
- Upgrade an existing `embrace` package version.
