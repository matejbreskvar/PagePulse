# Privacy Policy — PagePulse

**Last updated:** February 16, 2026

## Overview

PagePulse is a browser extension that monitors website elements for changes. Your privacy is important to us. This policy explains what data PagePulse handles and how.

## Data Collection

**PagePulse does NOT collect, transmit, or store any personal data on external servers.**

All data is stored locally in your browser using Chrome's `chrome.storage.local` API. This includes:

- Monitor configurations (URLs, CSS selectors, check intervals)
- Change history and diffs
- Your settings (theme, notification preferences)

This data **never leaves your browser** unless you explicitly choose to:

1. **Export** your monitors (downloads a JSON file to your computer)
2. **Configure a webhook URL** (sends change notifications to a URL you specify)

## Website Access

PagePulse requires the `<all_urls>` host permission to:

- Fetch web pages you choose to monitor
- Inject the element picker when you select an element to monitor

PagePulse only accesses websites **you explicitly add as monitors**. It does not access, scan, or track any other browsing activity.

## Webhooks

If you configure a webhook URL for a monitor, PagePulse sends a POST request to that URL when a change is detected. The request contains:

- Monitor name, URL, and CSS selector
- A summary of the detected change
- A snippet of the new content (up to 2,000 characters)

Webhook URLs are configured entirely by you. PagePulse does not send data to any third-party service unless you set up a webhook.

## Analytics & Tracking

PagePulse contains:

- **No analytics** (no Google Analytics, no telemetry)
- **No tracking pixels or scripts**
- **No third-party SDKs**
- **No advertising**

## Data Storage

All data is stored locally via `chrome.storage.local`. You can delete all PagePulse data at any time by:

1. Removing all monitors through the extension
2. Uninstalling the extension (automatically clears all stored data)

## Permissions Explained

| Permission      | Why it's needed                                              |
| --------------- | ------------------------------------------------------------ |
| `storage`       | Save monitors, settings, and change history locally          |
| `alarms`        | Schedule periodic checks for monitored pages                 |
| `notifications` | Show desktop notifications when changes are detected         |
| `activeTab`     | Access the current tab for the element picker                |
| `scripting`     | Inject the element picker and extract content from open tabs |
| `tabs`          | Find open tabs to extract content from JS-rendered pages     |
| `contextMenus`  | Add "Monitor this page" to the right-click menu              |
| `offscreen`     | Parse HTML in the background using DOMParser                 |
| `<all_urls>`    | Fetch any website the user chooses to monitor                |

## Changes to This Policy

If this policy is updated, the changes will be noted here with an updated date.

## Contact

If you have questions about this privacy policy, please open an issue on the project's GitHub repository.
