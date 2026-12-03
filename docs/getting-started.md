# Getting started with PWDGEN Mobile

PWDGEN Mobile is subtitled **Personal Password Algorithm**. It applies a set of character-picker instructions to a seed to produce a password. Using the same algorithm and seed reproduces the same result.

## Install the test app

During testing, use the TestFlight invitation for iPhone or iPad, or the Google Play tester opt-in link for Android. Use the account invited to that testing channel. You do not need Xcode or Android Studio to install a store-distributed test build.

This repository does not provide installers or automatically enroll people as app testers. Contact [support@messaging.mentatic.com](mailto:support@messaging.mentatic.com) for help with an existing invitation.

## Try a practice algorithm

1. Open **Details > New**.
2. Generate a random algorithm or build one using the guided pickers. You can also use the editor's Text view.
3. Enter a made-up **Test seed**, such as `practice123`, and observe the live preview.
4. Save under a separate name such as `Practice.algo`.
5. Select the practice file in the main generator and enter the same seed to reproduce the result.

Keep practice algorithms separate from those used for real accounts. The app's **Help** explains every picker and provides additional fictional examples.

## Save and protect your algorithms

An algorithm file stores its instructions, not the test seed or generated password. **Encrypt this file** encrypts the saved instructions using the key you provide. The app does not save that key.

**Save As** creates another file in the same local library. It is not an independent backup. The current app does not provide algorithm-library sync, export, import or restore. Clearing app data or uninstalling may remove your saved algorithms; Mentatic cannot recover lost algorithms or keys.

Review **Help > Security** and **Help > Privacy** before using personal data. The app's native screen cover protects the app-switcher preview; it does not lock an unlocked algorithm or clear its memory.

## Find help and report problems

The installed app's Help is available offline. **Settings > About** shows the app version, and **Settings > Feedback** offers email support with the public app name and version in the subject. Updated app builds also provide direct GitHub links for bug reports, suggestions and discussions. GitHub posts are public and require a GitHub account; reading this guide does not. External links and sending email require a connection.

When reporting a problem, include the app version/build and device/OS details. Use the [bug report form](https://github.com/mentatic-software-solutions/pwdgen/issues/new?template=bug-report.yml), [Discussions](https://github.com/mentatic-software-solutions/pwdgen/discussions), or [support email](mailto:support@messaging.mentatic.com). Follow the [feedback guidance](../CONTRIBUTING.md) to keep private values out of reports.
