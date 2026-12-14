---
name: flutter-setup
description: Set up the base architecture of a new Flutter app using GetX (state, routing, DI, translations) and Dio (HTTP with token refresh). Creates the full folder skeleton, shared services, common widgets, theme, localization, and sample Login + Shell (Home / More) screens, then runs flutter analyze until clean. Use when the user asks to create, start, scaffold, bootstrap or initialise a new Flutter project or app, or asks for the "Flutter base setup", "GetX Dio setup" or "initial Flutter structure".
---

# Flutter base setup (GetX + Dio)

Build only the skeleton, the shared infrastructure, and the sample screens described in the spec. Do not build business features.

## Step 1: Collect the project inputs

Ask the user for any of these that they have not already given, all in one message. Offer the default shown and use it if they say "default" or skip one.

| Input | Example / default |
|---|---|
| App / project name (snake_case) | `my_app` |
| Target folder | current working directory |
| API base URL | `https://api.example.com/api` |
| Storage key prefix (short app code) | `app` |
| Primary colour (hex) | `#1E5EFF` |
| Accent colour (hex) | `#FF8A00` |
| Google Font | `Manrope` |
| Second language (locale code) | `hi_IN` |

## Step 2: Create the Flutter project

If the target folder has no `pubspec.yaml`, run `flutter create <app_name>` (add `--org <reverse.domain>` if the user gave one). If a Flutter project already exists there, set it up in place and do not overwrite files the user has written without asking first.

## Step 3: Build the architecture

Read [references/spec.md](references/spec.md) and follow it **exactly**: packages, folder structure, the rules for each layer, code style, and deliverables. Replace each `{{...}}` placeholder with the values from Step 1.

Notes on the spec:
- The Shell uses Lucide icons, but the spec's package list has no icon package. Add `lucide_icons_flutter` to `pubspec.yaml` (run `flutter pub add lucide_icons_flutter`), or use Material `Icons` if the user prefers.
- Prefer `flutter pub add <package>` so you get versions that resolve with the installed Flutter SDK. Use the spec's versions as minimums.
- Put a placeholder `assets/images/logo.png` in place so the asset path resolves.

## Step 4: Verify

1. Run `flutter pub get`.
2. Run `flutter analyze` and fix every issue. Repeat until it reports **No issues found**.
3. Run `flutter test`. The default widget test must pass. Update `test/widget_test.dart` so it matches the new `MyApp`.

## Step 5: Report

Tell the user:
- the values used for each input
- the commands run and their final result (analyze and test output)
- anything left as a TODO (for example screens still on `MockRepository`)
- how to add a new feature (the 5 steps in the README)
