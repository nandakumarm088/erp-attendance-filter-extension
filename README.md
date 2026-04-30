# ERP Attendance Filter Extension

A Chrome extension that helps automate repeated attendance filter selection on the Jain ERP attendance page. It saves filter presets, restores recent dates, caches dropdown options, and can add a floating quick-access panel directly on the website for faster daily use.

## Features

- Save and reuse attendance filter presets
- Restore recent dates quickly
- Cache dropdown options for faster loading
- Sync live dropdown options from the ERP website
- Apply filters in the correct website order
- Supports Theory and Lab attendance modes
- Handles current date and previous date flow
- Adds an optional floating quick-access box on the website
- Stores data locally in the browser
- No external server or cloud sync

## Supported Website

This extension is designed for the Jain ERP attendance page:
`https://jained.jainuniversity.ac.in/`

It is meant for users who already have valid access to the ERP system.

## Install Locally

1. Click the green **Code** button on this GitHub page.
2. Click **Download ZIP**.
3. Extract the ZIP file.
4. Open Chrome.
5. Go to:
   ```text
   chrome://extensions
   ```
6. Turn on **Developer mode** in the top-right corner.
7. Click **Load unpacked**.
8. Select the extracted extension folder.
9. Open the ERP attendance page and use the extension.

## How To Use

1. Open the ERP attendance page.
2. Open the extension popup.
3. Select **Theory** or **Lab**.
4. Enter a date in `dd/mm` format, or leave it blank if you want to continue without setting a date.
5. Select the required filters:
   - Program
   - Academic Batch
   - Course Year / Semester
   - Specialization
   - Course
6. Click **Set Filters**.

> The extension will apply the filters on the website in the correct order.

## Saved Selections

You can save commonly used filter combinations as presets.

A preset stores:
- Program
- Academic Batch
- Course Year / Semester
- Specialization
- Course

Saved selections can be loaded from the extension popup or pinned to the floating website box.

## Floating Website Box

The extension can add a floating quick-access box directly on the ERP website.

The floating box supports:
- Date entry
- Recent date shortcuts
- Theory/Lab mode
- Selected saved presets
- Website reset button
- Dragging the box to a preferred position

**To add it:**
1. Open the extension popup.
2. Click **Float Box**.
3. Select the saved presets you want to show.
4. Click **Show Box**.

*The floating box stays available across ERP page refreshes until removed.*

## Updating The Extension

Since this is installed locally from GitHub, Chrome will not auto-update it.

**To update manually:**
1. Download the latest ZIP from this repository.
2. Extract it.
3. Replace the old extension folder with the new one.
4. Go to:
   ```text
   chrome://extensions
   ```
5. Find the extension.
6. Click the reload button.

## Privacy

This extension stores data locally in your browser using Chrome extension storage and local storage.

It stores:
- Saved filter presets
- Recent dates
- Cached dropdown options
- Current draft selections
- Floating box preferences

This extension does not send your data to any external server.

## Permissions Used

The extension uses the following permissions:
- `storage`: to save presets, date history, and cached dropdown options
- `activeTab`: to work with the currently open ERP page
- `scripting`: to apply filters on the ERP website
- Host access for `jained.jainuniversity.ac.in`: to run only on the supported ERP website

## Troubleshooting

If the extension does not work:
- Make sure you are on the correct ERP attendance page.
- Reload the ERP page.
- Reload the extension from `chrome://extensions`.
- Click the Sync buttons to refresh dropdown options.
- Remove and add the floating box again if needed.

*If a saved option no longer exists on the website, the extension may ask you to reselect that field.*

## Disclaimer

This is an unofficial helper extension. It is not affiliated with, endorsed by, or maintained by Jain University or the ERP website provider.

Use it only with accounts and pages you are authorized to access.
