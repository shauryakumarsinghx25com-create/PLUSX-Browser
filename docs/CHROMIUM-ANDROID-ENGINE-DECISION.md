# PLUSX Chromium Android Engine Decision

## Status
Proposed technical decision.

## Selected Engine
Chromium open-source project.

## Initial Build Target
chrome_public_apk

This is the full Chromium browser target used for local
development and testing. Final release packaging will
be evaluated separately.

## Android Compatibility
Target: Android 10 and above is a provisional product goal.
The actual minimum SDK must be verified from the selected
Chromium revision and generated APK before confirmation.

## Build Host Requirements
- Linux x86-64.
- Minimum 8 GB RAM.
- More than 16 GB RAM highly recommended.
- At least 100 GB free disk space.

## Android Target Architecture
arm64-v8a for the initial device target.

## Product Customization
PLUSX requires its own:
- Browser interface and branding.
- Navigation and tab experience.
- AI modules.
- Privacy controls.
- Performance optimizations.

## Rejected Final Shortcuts
- Android WebView as the final browser engine.
- Content Shell as the final browser.
- A superficial Chromium reskin.

## Cloud Build Decision
Do not begin the full source checkout until a suitable
build machine is verified.

Do not start paid cloud resources without explicit approval.

## Verification Requirements
- Verify the Chromium revision.
- Verify Android minimum SDK.
- Verify ARM64 APK output.
- Test installation and browsing on a real Android device.
- Evaluate release signing and packaging separately.

## Official References
https://chromium.googlesource.com/chromium/src/+/main/docs/android_build_instructions.md

https://docs.github.com/en/actions/reference/runners/github-hosted-runners
