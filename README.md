<picture>
  <source srcset="assets/cortex-xcor-dark-bg.svg" media="(prefers-color-scheme: dark)" />
  <source srcset="assets/cortex-xcor-light-bg.svg" media="(prefers-color-scheme: light), (prefers-color-scheme: no-preference)" />
  <img src="assets/cortex-xcor-light-bg.svg" alt="Cortex XCOR Real User Monitoring" width="334" />
</picture>

# Cortex XCOR RUM&trade; plugin for Claude Code

This repository is a Claude Code plugin marketplace for Cortex XCOR RUM (Real User Monitoring), formerly Embrace. It publishes one plugin, `cortex-xcor-rum`, which holds our Claude skills and connects Claude Code to the XCOR RUM MCP server so the skills can read your app's data.

## Prerequisites

- [Claude Code](https://code.claude.com/docs/en/overview)
- An XCOR RUM account with access to at least one app

## Install

Add the marketplace, then install the plugin from it:

```bash
claude plugin marketplace add embrace-io/cortex-xcor-rum-claude-plugin
claude plugin install cortex-xcor-rum@cortex-xcor-rum
```

Restart Claude Code (or run `/reload-plugins`) so it loads the plugin. You can also run both steps inside a session with `/plugin marketplace add` and `/plugin install`.

## Sign in to the MCP server

The plugin bundles the XCOR RUM MCP server (`https://mcp.embrace.io/mcp`, named `xcor-rum`). It uses OAuth, so no token is stored in the plugin.

1. Start Claude Code and run `/mcp`.
2. Select `plugin:cortex-xcor-rum:xcor-rum` (or the name you gave it, if you added the server yourself) and choose to authenticate.
3. Sign in with your XCOR RUM account in the browser. The token carries your existing app permissions.

If you already added the server yourself with the same URL (for example with `claude mcp add`), Claude Code keeps one connection and you don't need to change anything.

For CI jobs or shared tooling, you can authenticate with a service-account token instead of OAuth. The [XCOR RUM MCP docs](https://embrace.io/docs/mcp/) describe how to create one and add the server with it.

## Skills

The plugin holds all of our Claude skills. Each skill runs as `/cortex-xcor-rum:<name>`, and Claude also loads one on its own when your request matches its description.

| Skill | What it covers |
| :- | :- |
| `/cortex-xcor-rum:apple-doctor` | Troubleshoots XCOR RUM SDK integration issues on Apple platforms (iOS, tvOS and watchOS), including the iOS side of React Native, Flutter and Unity apps, such as unsymbolicated crashes, missing crashes, uncaptured network calls, build failures after an upgrade, and dSYM upload failures. |
| `/cortex-xcor-rum:android-doctor` | Troubleshoots XCOR RUM SDK integration issues on native Android and the Android side of React Native, such as missing NDK crashes, failed mapping uploads, a stripped `embrace-config.json`, dependency conflicts, and missing sessions. |
| `/cortex-xcor-rum:apple-migrate-6-to-7` | Migrates an Apple platform app from the XCOR RUM Apple SDK 6.x to 7.x. It rewrites every 6.x call site, removes the dropped crash products, asks before changing anything that has no 7.x replacement, builds the project, and lists the behavior changes that compile cleanly, such as the new session model. |
| `/cortex-xcor-rum:flutter-initial-integration` | Adds the XCOR RUM SDK to a mobile Flutter app (iOS and Android) for the first time. It adds the `embrace` package, follows the XCOR RUM Flutter install guide to start the SDK from Dart, `AppDelegate.swift` and an Android `Application` class, builds each platform, and walks you through producing a first session so the dashboard can verify the integration. |

Both doctor skills match your problem against a catalog of recurring tech-support patterns. They check your codebase and your app's data from the MCP server, then return a diagnosis, a fix, or an escalation package for XCOR RUM support. Each one sends issues for the other platform to its counterpart.

The migration skill edits your code and runs your build (`xcodebuild`, `swift build`, or `pod install` for CocoaPods), so start it on a clean working tree. It escalates instead of guessing when it finds Objective-C calls to the SDK, a custom `CrashReporter`, an `appGroupId`, or a call it has no mapping for.

The Flutter integration skill edits your code and runs `flutter pub add`, `flutter build` and, if you ask, `flutter run`. It asks for a separate App ID for iOS and for Android, because XCOR RUM gives each platform its own app. It doesn't ask for your API token or write it to a file: `embrace-config.json` holds only the Android App ID and is safe to commit, and release builds read the token from the `EMBRACE_API_TOKEN` environment variable to upload mapping files and symbols.

## Example prompts

Call a skill by name and describe the problem:

```text
/cortex-xcor-rum:apple-doctor crashes aren't symbolicated since we moved to Xcode Cloud
/cortex-xcor-rum:android-doctor NDK crashes stopped after upgrading to 7.x
/cortex-xcor-rum:apple-migrate-6-to-7
/cortex-xcor-rum:flutter-initial-integration
```

Or describe the problem in plain language and let Claude pick the skill:

```text
Crashes stopped showing up in the XCOR RUM dashboard for our iOS app.
Mapping file upload fails on CI after our AGP 8 upgrade.
Our React Native app has sessions on iOS but none on Android.
Upgrade this app from the Embrace Apple SDK 6 to 7.
Add the embrace package from pub.dev to this Flutter app.
```

## Troubleshooting

**The MCP server needs authentication.** Run `/mcp`, select `plugin:cortex-xcor-rum:xcor-rum` (or the name you gave it, if you added the server yourself) and authenticate. If the sign-in has expired, authenticate again from the same menu.

**The MCP server can't see your app.** The server returns the apps your XCOR RUM user can access, so confirm that you signed in with an account that has access to the app and that you gave the skill the right App ID. With a bearer token, check that the service account has access to the app and that the token has the `mcp:tools:call` scope plus `mcp:read` and/or `mcp:write`.

**A skill says the knowledge base is missing.** Each doctor skill reads `MCP_SKILL_QA_INDEX.yaml` from its own folder in the installed plugin, and the migration skill reads `API_MAPPING.md` the same way. If that file can't be read, the skill stops instead of guessing. Update or reinstall the plugin to restore it.

**You don't see a new release.** Claude Code doesn't update plugins from this marketplace automatically unless you turn on auto-update for it in `/plugin` under Marketplaces. Follow the update steps below.

## Get help

If a doctor skill escalates or you have a question it can't answer, send the escalation package to your XCOR RUM tech-support Slack channel if you have one. Otherwise, ask in the [XCOR RUM community Slack](https://community.embrace.io) or email [xcorsupport@paloaltonetworks.com](mailto:xcorsupport@paloaltonetworks.com).

## Update and uninstall

Update the marketplace listing, then the plugin, and restart Claude Code to apply it:

```bash
claude plugin marketplace update cortex-xcor-rum
claude plugin update cortex-xcor-rum@cortex-xcor-rum
```

To uninstall, remove the plugin and, if you no longer want its listing, the marketplace:

```bash
claude plugin uninstall cortex-xcor-rum@cortex-xcor-rum
claude plugin marketplace remove cortex-xcor-rum
```

## Privacy

The plugin sends no data on its own. The migration and Flutter integration skills run your project's build, which can download SDK packages from pub.dev, GitHub, CocoaPods or Maven. After you sign in to the MCP server, Claude Code requests your app's data from XCOR RUM when a skill or prompt calls the server's tools, and passes the results to Claude. See the [privacy policy](https://embrace.io/docs/privacy-policy) for how XCOR RUM handles data.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add a skill, bump the version and test changes locally.

## Trademarks

CORTEX XCOR™ is our trademark. This plugin is built for Claude Code by the Cortex XCOR RUM team. It is not an official Anthropic repository, and Anthropic does not maintain or endorse it.

## License

Apache License 2.0. See [LICENSE](LICENSE).
