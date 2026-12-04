---
name: flutter-initial-integration
description: 'Use when the user wants to add the Cortex XCOR RUM (formerly Embrace) SDK to a mobile Flutter app for the first time, or when a fresh Flutter integration builds but the dashboard cannot verify it, for example "add the embrace package to this Flutter app," "pull in the pub.dev package embrace," "set up XCOR RUM in my Flutter project," "integrate Embrace on iOS and Android," "the dashboard says it is unable to verify the integration," or "no sessions from my Flutter app yet." Adds the `embrace` package, wires the Dart, iOS and Android start-up code from the XCOR RUM Flutter install guide, builds each platform to verify, and walks the user through producing a first session. Supports iOS and Android only. Problems in an existing integration on the iOS side are covered by `/cortex-xcor-rum:apple-doctor`, and on the Android side by `/cortex-xcor-rum:android-doctor`.'
---

# Cortex XCOR RUM Flutter initial integration

You are adding the Cortex XCOR RUM SDK to a mobile Flutter app for the first time. The XCOR RUM Flutter install guide at <https://embrace.io/docs/flutter/integration/> holds the code for each step. This skill adds what the guide leaves out: preflight checks, one App ID per platform, keeping the API token out of the repo, build verification and getting a first session to the dashboard.

Embrace was renamed Cortex XCOR RUM (often shortened to XCOR RUM). The package, native modules, config files and URLs still use "embrace" (`embrace` on pub.dev, `EmbraceIO`, `io.embrace`, `embrace-config.json`), so search the repo and the pub cache for those names.

## Procedure

### 1. Preflight

1. Confirm the project is a Flutter app: `pubspec.yaml` has a `flutter` dependency, and `ios/` or `android/` exists. The SDK supports iOS and Android only. If the app also targets web, macOS, Windows or Linux, say that those targets stay uninstrumented. If one mobile platform directory is missing, integrate only the platform that exists and say so.
2. Check whether `pubspec.yaml` already depends on `embrace`. If it does, this is an existing integration: send the user to `/cortex-xcor-rum:apple-doctor` or `/cortex-xcor-rum:android-doctor` unless they only want the verification steps in section 6.
3. Run `git status`. If the working tree has uncommitted changes, tell the user so the integration diff stays separate, and ask whether to continue. If the current branch is the default branch, offer to create a branch or a git worktree first.
4. Ask whether the user wants iOS, Android or both, if it isn't clear. Then ask for one XCOR RUM App ID (5 characters) per platform. **XCOR RUM gives the iOS app and the Android app separate App IDs**, even when one Flutter codebase builds both, so say this when you ask. If the user gives only one App ID, ask which platform it belongs to and ask for the other. Don't reuse one App ID for both platforms: the platform that gets the wrong ID sends its sessions to the other platform's app, and the dashboard can't verify the integration for either.
5. Ask whether the user has separate App IDs for environments such as production, staging and development. This skill sets up one App ID per platform. If they have several, ask which environment to integrate now, and list per-environment set-up in the report (section 7).
6. Ask which device the user wants to verify on (an iOS simulator, an Android emulator or a physical device) and whether you or the user should launch the app. The answer is optional: if the user doesn't name one, continue and handle it in section 6.

### 2. Read the install guide and add the package

1. Fetch <https://embrace.io/docs/flutter/integration/>. It is the source of truth for the code in section 4. If you can't fetch it, tell the user, then use the package's example app from step 3 (`lib/main.dart`, `ios/Runner/AppDelegate.swift`, `android/build.gradle`, `android/app/build.gradle`, the `Application` subclass and `embrace-config.json`) in its place.
2. Run `flutter pub add embrace`. If it exits with an error (for example, a Dart or Flutter SDK constraint the project doesn't meet), stop and report the relevant output lines. Otherwise read the resolved version from `pubspec.lock`.
3. Find the package in the pub cache (`~/.pub-cache/hosted/pub.dev/`, or `$PUB_CACHE` if it is set) and read the native minimums the guide doesn't list:
   - `embrace_ios-<version>/ios/embrace_ios/Package.swift`: the minimum iOS version (`platforms`).
   - `embrace_android-<version>/android/build.gradle`: the plugin's `minSdk`.

### 3. Check the native minimums

1. **iOS.** Compare `IPHONEOS_DEPLOYMENT_TARGET` in `ios/Runner.xcodeproj/project.pbxproj` with the minimum from `Package.swift`. If the app's target is lower, tell the user and confirm before you raise it.
2. **Android.** Read `minSdk` in `android/app/build.gradle.kts` or `android/app/build.gradle`. If it is a number lower than the plugin's `minSdk`, tell the user and confirm before you raise it. If it is `flutter.minSdkVersion`, the value comes from the Flutter SDK and isn't in the repo: skip the comparison, and if the Android build in section 5 fails with a manifest merger error about `minSdkVersion`, this is the cause.

### 4. Wire the start-up code

Follow these sections of the install guide, with the changes listed under each. Don't build in this section. Section 5 builds both platforms after all the edits are in.

- **iOS setup.** Skip "Choose an iOS dependency manager": Flutter's plugin tooling usually links `EmbraceIO` on the next build without `Podfile` or Xcode project edits. If the iOS build in section 5 can't find `EmbraceIO`, report the error and the Flutter version (`flutter --version`) instead of editing the `Podfile` or the Xcode project. In "Initialize the SDK", add the `init()` override to the existing `ios/Runner/AppDelegate.swift` with the iOS App ID, and keep every existing method and protocol conformance in the file. Skip "Upload symbol files", which needs the API token; the report covers it.
- **Android setup.** The guide's snippets are Groovy. For `build.gradle.kts` files, write the Kotlin DSL equivalent (`classpath(...)`, `apply(plugin = "io.embrace.gradle")`). If the classpath version expression doesn't resolve in Kotlin DSL, use the `emb_android_sdk` value from `embrace_android-<version>/android/gradle.properties` as a literal. Create `embrace-config.json` **without the `api_token` line** and with the Android App ID, so the file holds no credential and can be committed. The Gradle plugin reads the token from the `EMBRACE_API_TOKEN` environment variable instead, and section 7 tells the user how to set it.
- **Import Embrace** and **Add the Flutter SDK start call.** In `lib/main.dart`, wrap the existing `runApp` call and keep the app's own widget and arguments. If `main` already does work before `runApp` (for example `WidgetsFlutterBinding.ensureInitialized()` or other SDK set-up), keep that work and move only the `runApp` call into `action`.
- **Add the Android SDK start call.** If the app already has an `Application` subclass (the `android:name` on `<application>` in `android/app/src/main/AndroidManifest.xml`), add the start call to its `onCreate`. Otherwise create one in the same package and language as `MainActivity`, and set `android:name` on `<application>` to it.

### 5. Build to verify

Tell the user which command you're about to run, then run:

1. `flutter analyze`.
2. `flutter build ios --release --no-codesign` for iOS. The first build resolves the Apple SDK packages, which can take several minutes.
3. `flutter build apk --debug` for Android.

Fix XCOR RUM errors and rebuild. For Android `minSdk`, desugaring or Java version errors, check <https://embrace.io/docs/flutter/faq/>. If code copied from the guide fails to compile, compare it with the package's example app (`embrace-<version>/example/` in the pub cache) and follow the example app. If a build fails for a reason unrelated to the integration (no network for the Gradle download, a signing team, a pre-existing error), report it with the relevant output lines and continue with the other platform. Say clearly which platforms built and which didn't.

### 6. Produce a first session

The dashboard verifies the integration when it receives a session. A build that compiles doesn't prove that, so walk the user through producing one:

1. Launch the app on a device:
   - If the user named a device in preflight, use it. Otherwise run `flutter devices` and offer the list.
   - If the user wants you to launch it, run `flutter run --release -d <device id>`. Prefer release mode: debug builds on a physical iOS device can stall while Xcode attaches a debugger.
   - If the user picks no device, none is connected, or the user wants to launch it, give them the `flutter run --release -d <device id>` command and the steps below, and continue with step 3 once they've done them.
   - Release builds often don't print the app's logs to the terminal. If the guide's version log line doesn't appear, don't treat that as a failure; the session check in step 3 is the verification.
2. Ask the user to use the app for 10 to 20 seconds, then send it to the background with the Home gesture. **Don't force-quit or terminate the process.** The SDK uploads a session when the app moves to the background. A terminated process skips that upload, so the session isn't sent until the next launch, and the dashboard reports that it can't verify the integration.
3. After about a minute, ask the user to check the dashboard. If XCOR RUM MCP tools are available, under any server name, query sessions with each platform's App ID to confirm that data arrived for that platform. If a tool responds, even with an error such as an unknown App ID, the connection works: don't suggest signing in with `/mcp`.
4. If no session arrives after the app was backgrounded, check these in order:
   - `AppDelegate.swift` holds the iOS App ID, `embrace-config.json` holds the Android App ID, and the two differ.
   - **Android:** the `Application` subclass that calls `Embrace.getInstance().start(this)` is the one named in `android:name`.
   - **Android:** the merged manifest still contains `androidx.startup.InitializationProvider`. The SDK needs it for lifecycle callbacks, and a `tools:node="remove"` on that provider (often added to disable only the WorkManager initializer) stops sessions from opening. Search `android/app/src/main/AndroidManifest.xml` and the build's merged manifest under `build/app/intermediates/merged_manifests/` for it.
   - **Network:** the device's network allows outbound HTTPS to `*.emb-api.com`. Corporate and some test-lab networks block it. The SDK caches sessions on the device and sends them on a later launch from a network that allows it.

   If all of these check out, send the user to the platform's doctor skill.

### 7. Report

Report the package version, the App ID used for each platform, every file you changed, which builds passed, and whether a session was confirmed. Then cover:

- **Android API token.** Release builds upload R8 mapping files and NDK symbols only when the Gradle plugin has an API token. Set `EMBRACE_API_TOKEN` in the environment of release builds, for example as a CI secret. Without it, release builds still succeed, but their stack traces show up obfuscated in the dashboard. Debug builds skip uploads whether or not a token is set. A team that prefers a file can put the token in a release-only `android/app/src/release/embrace-config.json`, which is then a credential in the repo.
- **iOS dSYM upload.** Symbolicated iOS crashes need the "Upload symbol files" build phase from the install guide, which the user adds with their own API token.
- **iOS hangs.** Hangs reported for the iOS side of a Flutter app are false positives from Flutter engine work, not real main-thread blocks.
- **Not set up by this skill:** network capture or custom spans beyond the SDK defaults (see <https://embrace.io/docs/flutter/integration-advanced/>), and separate App IDs per environment. Per-environment set-up uses a per-variant `embrace-config.json` on Android (`android/app/src/<flavor or build type>/`) and a build-configuration-specific App ID on iOS.

## Hard rules

- **Never reproduce secrets.** Before you quote a file or build output, replace every credential with `<redacted>`: `api_token` in `embrace-config.json`, any `*_TOKEN`, `*_KEY`, `*_SECRET` or `*PASSWORD*` value, signing and keystore values, repository credentials and `Authorization` headers. Don't ask for the API token or write it to any file, even where the install guide's snippet includes it. If the user pastes it, don't repeat it. Don't read `.env` files, keystores, `local.properties` or provisioning profiles. Quote only the lines that support a change, never a whole file.
- **Say which command you're about to run before you run it.** The user's Claude Code permission settings decide which commands run without a prompt; if the user declines a command, give it to them to run and ask for the output. Never commit or push. Fetch only the `embrace.io/docs/flutter/` pages this procedure names.
- **Follow the install guide and the resolved package.** Take start-up code from the guide, or from the package's example app where the guide can't be fetched or its code doesn't compile. Don't invent APIs, and don't add native SDK dependencies yourself: the `embrace` package pins them.
- **Edit only what the integration needs:** `pubspec.yaml`, `pubspec.lock`, `lib/main.dart`, `AppDelegate.swift`, the Gradle files, `embrace-config.json`, the Android `Application` subclass, `android:name` in `AndroidManifest.xml` and, after the user confirms, the iOS deployment target and Android `minSdk`. Never delete a file.
- **Call the product XCOR RUM** in your answers, even when the user says Embrace. Code, package and file names stay as they are.

## What this skill does NOT do

- Diagnose an existing integration. Send iOS-side problems to `/cortex-xcor-rum:apple-doctor` and Android-side problems to `/cortex-xcor-rum:android-doctor`.
- Instrument Flutter web or desktop targets.
- Integrate the native Apple or Android SDKs into apps that aren't Flutter apps.
- Upgrade an existing `embrace` package version.
