# Privacy-police----SnipText-OCR-for-any-image-or-webpage

# Privacy Policy — Image Text Extractor

**Last updated:** 2026-04-23

This privacy policy describes how the **Image Text Extractor** Chrome extension
("the extension", "we") handles information. The extension is a free tool that
lets you select a region of any webpage and extract text from it using
on-device OCR (optical character recognition).

## TL;DR

- **We do not collect, transmit, sell, or share any of your personal data.**
- **Your screenshots and extracted text never leave your browser.** OCR runs
  locally on your device using WebAssembly.
- The only data stored is your chosen OCR language (e.g., `"eng"`), saved in
  your browser's local storage.
- The extension makes one type of outbound network request: it downloads
  Tesseract language model files from a public CDN the first time you use a
  given language. No personal data is included in those requests.

## What the extension does

When you activate the extension and draw a selection on a webpage:

1. The extension takes a screenshot of the currently visible browser tab using
   the standard Chrome `tabs.captureVisibleTab` API.
2. It crops the screenshot to the region you selected.
3. It runs OCR on the cropped image using [Tesseract.js](https://tesseract.projectnaptha.com/),
   which executes entirely inside your browser as WebAssembly.
4. It displays the recognized text back to you.

The screenshot, the cropped image, and the recognized text exist only in
browser memory and are discarded when you close the result.

## Data we store

The extension uses `chrome.storage.local` to store a single value:

| Key       | Value example | Purpose                                  |
|-----------|---------------|------------------------------------------|
| `ocrLang` | `"eng"`       | Remembers the OCR language you selected. |

This value never leaves your device and is removed when you uninstall the
extension.

## Data we do not collect

We do **not** collect, log, transmit, or have access to any of the following:

- Screenshots or any image data
- Text extracted by OCR
- Browsing history, URLs, or page content
- IP address, device identifiers, or location
- Analytics, telemetry, or crash reports
- Account information (the extension has no accounts)

There is no backend server operated by this extension. There is no account to
create, and no sign-in.

## Network requests made by the extension

The extension makes outbound network requests in exactly one situation:

**Tesseract language models.** The first time you use a particular OCR
language, Tesseract.js downloads the corresponding trained-data file (for
example, `eng.traineddata`) from its default public CDN
(`tessdata.projectnaptha.com`, served via jsDelivr / GitHub). These files are
static, publicly available language models — the request contains no personal
data beyond what any browser sends with a normal HTTP request (user agent, IP
address as seen by the CDN). Once downloaded, the file is cached by your
browser and not fetched again.

The extension does **not** send any screenshot, cropped image, OCR text, URL,
or other content from pages you visit over the network.

## Permissions, and why each is required

Chrome requires the extension to declare permissions in its manifest. Each one
is used only as follows:

- **`activeTab`** — lets the extension act on the tab that is currently focused
  when you click the extension icon.
- **`scripting`** — lets the extension inject the selection overlay into the
  active tab so you can draw a box on the page.
- **`tabs`** — needed to read basic information about the active tab and to
  call `captureVisibleTab`.
- **`offscreen`** — runs the OCR in a hidden background document, which is
  required because Tesseract.js needs DOM APIs (canvas, `Image`) that aren't
  available in a service worker.
- **`storage`** — stores your chosen OCR language locally on your device.
- **Host permission `<all_urls>`** — so the extension works on any website you
  visit. It does not read page contents; it only runs when you explicitly
  activate it, and it only captures a screenshot of the visible tab at that
  moment.

## Third-party services

The extension bundles [Tesseract.js](https://github.com/naptha/tesseract.js)
(Apache 2.0 licensed) for OCR. Tesseract.js runs entirely in your browser as
WebAssembly; it is not a remote service. As noted above, Tesseract.js fetches
its language-model files from a public CDN on first use.

No analytics, advertising, tracking, or telemetry third parties are used.

## Children's privacy

The extension does not knowingly collect any personal information from anyone,
including children.

## Changes to this policy

If this policy changes in a way that affects how the extension handles
information, the "Last updated" date at the top of this document will change
and the updated policy will ship with the next release of the extension.

## Contact

If you have questions about this policy, contact the developer at:

**knyshbohdan44@gmail.com**
