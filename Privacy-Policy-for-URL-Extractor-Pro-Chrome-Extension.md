**Effective Date**: April 12, 2025

Thank you for using URL Extractor Pro (the "Extension"), developed by Biplab Prasad. This Privacy Policy explains what information the Extension handles, how it's used and stored, and the purpose of the permissions it requests. Your privacy is important to us, and this Extension is designed with a focus on local processing and minimal data handling.

## 1. Information We Handle

The Extension interacts with information in the following ways:

### A. Information Accessed (but Not Stored Long-Term):

Web Page HTML Content: When you explicitly click the "Extract URLs from Current Tab" button within the Extension popup, the Extension temporarily accesses the full HTML source code (document.documentElement.outerHTML) of the web page currently active in your browser tab. This HTML content is used solely for the purpose of matching against your defined regular expressions during that specific extraction process and is not stored by the Extension after the matching is complete (except for the URLs themselves that are added to the History, see below).

### B. Information Stored Locally by the Extension:

User-Defined Regular Expressions: The custom regular expression patterns (including their assigned names and the regex string values) that you create, edit, and save using the "Manage Regex" tab within the Extension.

Extraction History: A list containing the unique URLs that have been successfully extracted from web page HTML using your defined regex patterns. Each history entry includes the extracted URL and the timestamp when it was first added to the history log.

## 2. How We Use Information

Web Page HTML Content: Used exclusively as the input text for matching against your saved regular expression patterns during an extraction event initiated by you.

User-Defined Regular Expressions: Used exclusively by the Extension's internal logic to perform the URL matching process against the accessed Web Page HTML Content.

Extraction History: Used exclusively to display the log of previously extracted URLs within the Extension's "History" tab, allowing you to search, sort, and reopen these URLs.

## 3. Data Storage, Security, and Transmission

**Storage Location:** All data stored by the Extension (User-Defined Regular Expressions and Extraction History) is saved only locally on your computer within your Chrome browser's profile using the standard chrome.storage.local API.

**No Transmission:** The Extension does not collect, transmit, send, share, or sell any of the accessed HTML content, your defined regex patterns, your extraction history, or any other personal or browsing data to Biplab Prasad or any external servers, databases, or third parties. All functionality related to data processing and storage occurs entirely on your local device.

**Security:** We rely on the built-in security features of the Google Chrome browser and the chrome.storage.local API to protect the locally stored data.

## 4. Permissions Explained

The Extension requests the following permissions, which are necessary for its core functionality. We strive to request only the minimum permissions required:

### activeTab:

**Purpose:** Grants the Extension temporary access to the currently active tab only when the user explicitly interacts with the Extension (i.e., clicks the extension's icon in the toolbar).

**Usage:** This permission is essential to allow the scripting permission (see below) to function correctly on the page the user is currently viewing when they decide to perform an extraction. It does not allow the Extension to access or modify information on tabs automatically or in the background. This is considered the most privacy-preserving way to grant access to a page on user demand.

### scripting:

**Purpose:** Allows the Extension to inject a small script into the web page currently active in the browser tab (when access is granted by activeTab after a user click).

**Usage:** This permission is used solely to execute the code document.documentElement.outerHTML within the context of the active page. This code simply reads the page's HTML source and sends it back to the Extension's popup for processing (matching against your regex). The Extension does not inject scripts to modify page content, track user behavior across sites, or execute arbitrary code other than reading the HTML source upon user request.

### storage:

**Purpose:** Allows the Extension to store and retrieve data locally on the user's machine.

**Usage:** This permission is used exclusively to save your custom "User-Defined Regular Expressions" and your "Extraction History" using the chrome.storage.local API. This ensures your patterns and history persist between browser sessions. As stated above, this data is never transmitted off your device by the Extension.

### tabs:

**Purpose:** Allows the Extension to interact with the browser's tab system, specifically to create new tabs.

**Usage:** This permission is used only when you click an "Open" button next to an extracted URL (either in the "Extract" tab results or the "History" tab). The Extension uses chrome.tabs.create with the active: false option to open the selected URL in a new background tab without automatically switching focus away from your current tab. The Extension does not monitor, modify, or close other tabs.

## 5. Data Retention and User Control

**Retention:** The User-Defined Regular Expressions and Extraction History stored locally will persist as long as the Extension is installed, or until you manually clear the data.

**Deletion:** You have full control over your data:

You can delete individual regular expression patterns using the "Delete" button in the "Manage Regex" tab.

You can clear the entire stored data (regex patterns and history) by uninstalling the Extension from Chrome.

You may also be able to clear extension-specific data through Chrome's "Clear browsing data" settings (look for options related to "Hosted app data" or "Cookies and other site data" potentially including extension storage, though this varies by Chrome version).

## 6. Third-Party Services

The Extension does not integrate with or rely on any third-party services, analytics tools, or external APIs for its core functionality.

## 7. Children's Privacy

The Extension is not intended for use by children under the age of 13 (or the relevant age in your jurisdiction). We do not knowingly handle data from children under this age.

## 8. Changes to This Privacy Policy

We may update this Privacy Policy occasionally to reflect changes in the Extension's functionality or compliance requirements. If significant changes are made, we will update the effective date at the top of this policy. We encourage you to periodically review the policy linked from the Chrome Web Store listing for the latest information. Your continued use of the Extension after changes constitutes acceptance of the revised policy.

## 9. Contact Us

If you have any questions, concerns, or feedback regarding this Privacy Policy or the Extension's handling of data, please contact us at:

cyberopenroot@gmail.com

Thank you for using URL Extractor Pro!