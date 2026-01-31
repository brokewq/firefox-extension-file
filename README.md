# Firefox Hybrid Sidebar Configuration

This repository contains a customized `userChrome.css` file for Firefox that implements a "Hybrid" sidebar behavior.

## Features
- **Auto-hiding Navigation Sidebar:** Sidebery (or any navigation sidebar) auto-hides to a thin strip and expands on hover.
- **Pinned AI Sidebar:** The AI Chatbot sidebar stays pinned/expanded for easy chatting.
- **Optimized UI:** Hidden close buttons for navigation to prevent accidental closure and fixed "traffic light" buttons for Mac users.

## Installation Instructions

### 1. Locate your Firefox Profile Folder
1. Open Firefox.
2. Type `about:support` in the address bar and press **Enter**.
3. Look for the **Profile Folder** entry and click the **Show in Finder** (Mac) or **Open Folder** (Windows/Linux) button.

### 2. Setup the `chrome` directory
1. Inside your profile folder, check if there is a folder named `chrome`.
2. If it doesn't exist, create a new folder and name it `chrome` (all lowercase).
3. Copy the `userChrome.css` file from this repository into that `chrome` folder.

### 3. Enable Legacy Stylesheet Support
Firefox requires a specific setting to be enabled for `userChrome.css` to work:
1. Type `about:config` in the Firefox address bar and press **Enter**.
2. Click "Accept the Risk and Continue".
3. Search for: `toolkit.legacyUserProfileCustomizations.stylesheets`
4. Double-click it (or click the toggle button) to set it to **true**.

### 4. Restart Firefox
Restart Firefox for the changes to take effect.

---
*Note: This configuration is optimized for Mac users and specifically targets the AI Chatbot sidebar with the ID `viewGenaiChatSidebar`.*
