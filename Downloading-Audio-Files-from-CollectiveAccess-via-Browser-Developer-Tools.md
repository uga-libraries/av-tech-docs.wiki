### Overview
These instructions describe how to locate and download a direct audio file (such as an MP3) from a CollectiveAccess web interface using browser developer tools. This method works when the audio is delivered as a standard media file and is not restricted by DRM or access controls.

---

## General Method (All Browsers)
1. Open the page containing the audio player.
2. Open Developer Tools.
3. Search the page source for a media file (e.g., `.mp3`).
4. Locate the direct file URL.
5. Open that URL in a new tab.
6. Download the file using the browser’s built-in controls.

---

## Google Chrome
1. Right-click anywhere on the page and select **Inspect**.
2. In the Developer Tools panel, press:
   - Mac: `Command + F`  
   - Windows/Linux: `Ctrl + F`
3. Enter `mp3` in the search box.
4. Locate a highlighted URL ending in `.mp3` (often within a `src` attribute).
5. Right-click the URL and select **Open in new tab**.
6. In the new tab, click the three-dot menu in the player and select **Download**.

---

## Mozilla Firefox
1. Right-click on the page and select **Inspect**.
2. In the Inspector panel, press:
   - Mac: `Command + F`  
   - Windows/Linux: `Ctrl + F`
3. Search for `mp3`.
4. Find a full URL ending in `.mp3`.
5. Right-click the link and select **Open in New Tab**.
6. In the new tab, right-click the audio player and select **Save Audio As…**, or use the download button if available.

Alternative method:
1. Open Developer Tools and go to the **Network** tab.
2. Reload the page.
3. Filter by **Media**.
4. Locate the audio file, right-click it, and open it in a new tab.

---

## Microsoft Edge
1. Right-click and select **Inspect**.
2. Press:
   - Mac: `Command + F`  
   - Windows: `Ctrl + F`
3. Search for `mp3`.
4. Locate the direct file URL.
5. Right-click and select **Open in new tab**.
6. Use the player menu to download the file.

---

## Safari (macOS)
If the Develop menu is not enabled:
1. Go to **Safari → Settings → Advanced**.
2. Enable **Show Develop menu in menu bar**.

Steps:
1. Right-click and select **Inspect Element**.
2. In the Elements tab, press `Command + F`.
3. Search for `mp3`.
4. Locate the file URL.
5. Control-click and open it in a new tab.
6. Use the download button or **File → Save As…**.

Alternative method:
1. Open Developer Tools and go to the **Network** tab.
2. Reload the page.
3. Filter for media files.
4. Open the audio file in a new tab.

---

## Notes and Limitations
- If no `.mp3` file appears, try searching for other formats such as `.wav`, `.m4a`, or `.aac`.
- Some systems stream audio in segments (e.g., `.m3u8` playlists), which may not provide a single downloadable file.
- Access permissions or authentication may be required to retrieve the file.
- Custom audio players may obscure the file location; in these cases, the Network tab is often more reliable than searching the page source.

---

## Recommended Approach
Using the Network tab is generally the most consistent method:
1. Open Developer Tools.
2. Go to the **Network** tab.
3. Reload the page.
4. Filter by media.
5. Locate the audio file and open it in a new tab.
6. Download the file from the player.
