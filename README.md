# BetterOutlook

**English** · [简体中文](https://github.com/Xposed-Modules-Repo/io.github.buffcow.betteroutlook/blob/main/README.zh-CN.md)

> Make Outlook better. A lightweight LSPosed module for Outlook on Android.

BetterOutlook runs only in Outlook’s main process and leaves the original APK untouched.

## Installation

1. Open [BetterOutlook Releases in the LSPosed module repository](https://github.com/Xposed-Modules-Repo/io.github.buffcow.betteroutlook/releases).
   Under **Assets**, download and install the `.apk` file.
2. Enable **BetterOutlook** in LSPosed and select **Microsoft Outlook** (`com.microsoft.office.outlook`) in its scope.
3. Force stop Outlook, then reopen it.
4. In Outlook, go to **Settings → More → BetterOutlook** to configure the module.

Settings apply to all accounts on this device. **Fix message scrolling** and **Show translation bar early** are off by default.
To restore Outlook’s original behavior, disable the module in LSPosed and restart Outlook.

## Features

| Feature                                         | Description                                                                                             | Minimum Xposed API |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------|:------------------:|
| **Inbox ad blocking**                           | Blocks ad requests and removes inbox ads and placeholders.                                              |        101         |
| **Mark all as read**                            | Tap the toolbar button and confirm to mark the entire folder as read.                                   |        101         |
| **Junk Email unread count**                     | Shows only the unread count for Junk Email in the folder list and Favorites.                            |        101         |
| **Prefer Mark as Read**                         | Prioritizes **Mark as Read** when you select both read and unread messages.                             |        101         |
| **Fix message scrolling**                       | Lets the header and translation bar scroll with the text and fixes lost momentum in some long messages. |        101         |
| **[Message translation](#message-translation)** | Switch engines and languages in a message, read bilingual text and reuse cached translations.           |        101         |
| **BetterOutlook settings**                      | Manage features and translation preferences in Outlook settings.                                        |        101         |

> **You can’t undo Mark all as read.** It covers both **Focused** and **Other**, including messages that haven’t been
> downloaded. In the unified inbox, it applies to all accounts.

### Message translation

Open **Settings → More → BetterOutlook → Message translation** or tap **… → Translation settings** on the translation bar.
Tap an engine’s name to configure it and test the connection. Use the radio button on the right to set the default.

- **Microsoft Translator** (default) and **Google Translate** require no key. Their unofficial endpoints may limit requests or become unavailable.
- **Microsoft Azure**, **AI Translator** and **DeepL** require API keys. Providers may charge for connection tests and translations.

Only translate text you can share with the provider and any custom proxy. By default, BetterOutlook stores encrypted
translations on this device for up to 7 days. You can clear the cache for all accounts in translation settings.

See the [translation guide](https://github.com/buffcow/BetterOutlook#message-translation) for engine setup, display options and custom proxies.

## Compatibility

| Component | Requirement                    |
|-----------|--------------------------------|
| Android   | 10 (API 29) or later           |
| ABI       | `arm64-v8a` only               |
| LSPosed   | Modern Xposed API 101 or later |

BetterOutlook targets Outlook **5.2648.2** (build **82648023**). Outlook updates may affect individual features.
The module follows Outlook’s language settings but may use the system language on Android 10 and 11.

### Updating the module

Before installing the new APK, close any open messages, the **Mark all as read** confirmation and both the Outlook
and BetterOutlook settings screens. Wait for translations to finish.

- **Xposed API 101** — Restart Outlook after each update.
- **Xposed API 102 or later** — The module reloads automatically. Restart Outlook if the reload fails or the previous
  version doesn’t support hot reload.

## Troubleshooting

If **BetterOutlook** is missing from Outlook settings, check the module’s scope in LSPosed and restart Outlook.
If ads still appear, check that ad blocking is enabled. The change takes effect the next time Outlook checks for ads.

Search the LSPosed log for `BetterOutlook`. When [reporting an issue](https://github.com/buffcow/BetterOutlook/issues),
include your BetterOutlook and Outlook versions, the affected screen and relevant log lines. Remove personal information
before sharing logs.

## Source code and license

[BetterOutlook source code](https://github.com/buffcow/BetterOutlook) · [Apache License 2.0](https://github.com/buffcow/BetterOutlook/blob/main/LICENSE)
