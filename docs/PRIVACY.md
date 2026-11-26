# Privacy and reports

LOTRO sign-in takes place in the official launcher. LOTRO Imito does not ask you to send a password to its developer or enter it into a separate reporting form.

Manual reports contain your description, app version, Android version, device model and a limited graphics/configuration snapshot. The reporting form explains that reports will be public when this repository becomes public. Do not include account names, passwords, payment information or private conversations.

Raw launcher logs, game chat, account configuration and memory dumps are not attached by the initial reporting implementation. No GitHub token is embedded in the APK. The report service uses its own restricted server-side credential.

A report is saved on the device before transmission. Retries reuse the same identifier and body to prevent duplicate issues. A queued report is not shown as published; publication requires a confirmed GitHub issue URL. The service retains pending report content for up to seven days and delivery receipts for 30 days; GitHub issues have separate retention.

The service uses temporary IP-based rate limiting to prevent abuse. Hosting/proxy operational logging must be reviewed during deployment. The service is not yet enabled for players in this development build.

LOTRO itself and GitHub have their own privacy policies. This project cannot control data handled by those services.
