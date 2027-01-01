# KaruPhoto User Guide

English | [日本語](UserGuide_ja.md)

KaruPhoto is a Windows app that resizes and compresses many photos at once.
It turns photos from your camera or smartphone into sizes that fit blogs and social media, or into lighter files for keeping.
Photos are saved in the correct orientation, and you can remove location data. Your original photos are never changed.

The app can be shown in English or Japanese ([Display language](#display-language)).

- [1. Getting started](#1-getting-started)
- [2. Screen and operations](#2-screen-and-operations)
- [3. Free version and Pro](#3-free-version-and-pro)
- [4. Troubleshooting](#4-troubleshooting)
- [5. Uninstalling](#5-uninstalling)
- [Contact](#contact)

## 1. Getting started

### Requirements

- Windows 10 (version 1809 or later) or Windows 11 (64-bit)
- To open HEIC photos (such as iPhone photos): "HEIF Image Extension" and "HEVC Video Extensions" from the Microsoft Store ([HEIC photos can't be opened](#heic-photos-cant-be-opened))

### Get the app

KaruPhoto is available for free from the Microsoft Store. Open the [KaruPhoto page in the Microsoft Store](https://apps.microsoft.com/detail/9P17HTRC7V4L) (or search for "KaruPhoto" in the Microsoft Store app) and install it.
Features such as compressing to a target file size are available in Pro (lifetime or 1-month pass) ([3. Free version and Pro](#3-free-version-and-pro)).

### Start the app

Select "KaruPhoto" on the Start menu.

When the app starts, "Drop photos or folders here" and the **Add photos** and **Add folder** buttons appear in the middle.

### Export photos

1. Add photos in any of these ways:
   - Drop photo files or folders from File Explorer onto the window
   - Click **Add photos** and choose photos (you can choose more than one)
   - Click **Add folder** and choose a folder (all photos in it are added)
2. At the top of the settings panel on the right, choose a preset (such as "For blogs" or "For social media"). You can change the size and format after choosing a preset.
3. In the preview at the bottom right, check how the photo will look and its estimated file size.
4. Click **Start export**.
5. When the export finishes, a list of results appears. **Open output folder** opens the folder with the exported photos.

By default, photos are exported to a "KaruPhoto Output" folder inside the folder of the original photos ([File name and location](#file-name-and-location)).

## 2. Screen and operations

### Screen layout

| Area | Contents |
|---|---|
| Bar at the top left | **Add photos**, **Add folder**, **Clear** (empties the list), and **Include subfolders** |
| List on the left | Thumbnails, file names, and file sizes of the added photos |
| Settings panel on the right | Presets and export settings (Size, Format and quality, Photo info, Watermark, File name and location, Other) |
| Preview at the bottom right | The photo selected in the list (or the first photo) processed with the current settings, and its estimated file size |
| Bar at the bottom | Number of photos and total size, export progress, and **Start export** |
| Gear on the title bar | Settings page (Theme, Display language, KaruPhoto Pro, App information) |

Click the ⓘ next to an item in the settings panel, or point to it, to see a description of the item.

### Add photos

- JPEG, PNG, WebP, and HEIC are supported. Other files are not added, even when you add a folder.
- When you add a folder with **Include subfolders** on, photos in the folders inside it are added too.
- If you add the same photo twice, it appears in the list only once.
- While the app looks for photos to add, "Looking for photos…" appears in the bottom bar. Click **Cancel** to stop (no photos are added).
- You can't add other photos while the app is looking for photos or an export is running.

### Presets

Save frequently used settings with a name, and apply them just by choosing them. These four presets are included (marked "Built-in"):

| Preset | Settings |
|---|---|
| For blogs | Long edge 1200 px, JPEG, quality 82, remove location only |
| For social media | Long edge 2048 px, JPEG, quality 85, remove location only |
| Compact archive | Original size, JPEG, quality 80, keep all photo info |
| For blogs, WebP | Long edge 1200 px, WebP, target file size 200 KB, remove location only (Pro) |

- To save the current settings, click the save button next to the preset and enter a name. If the name already exists, you're asked whether to replace it. The free version can save one custom preset.
- The delete button deletes the selected preset. If you delete a built-in preset, you can bring it back with **Restore built-in presets** in the **…** menu.
- Built-in presets set only the size, format, quality, target file size, and photo info. The output location, watermark, and other settings stay as they are. Custom presets set all settings.
- Presets that use Pro features have a lock icon. In the free version, choosing one shows the purchase options.

### Size

- In **Resize by**, choose Don't resize, Long edge, Short edge, Width, Height, or Percentage (%), and enter px (1 to 30000) or % (1 to 1000) in **Value**. The aspect ratio is kept.
- With **Don't enlarge smaller images** on (the default), photos smaller than the value are exported at their original size.

### Format and quality

- In **Output format**, choose Same as original, JPEG, PNG, or WebP (Pro). With Same as original, HEIC photos are exported as JPEG. In the free version, WebP photos are also exported as JPEG.
- **Quality** ranges from 1 to 100 (JPEG and WebP; the default is 85). Lower values make smaller files that look rougher.
- When you enter a value in KB in **Target file size** (Pro), the app finds the highest quality (30–95) that fits that size. The quality value isn't used in this case. This isn't available for PNG. If a value remains after Pro expires, clear it with **Don't use a target file size** below the box.
- **If the target size can't be reached** (Pro) sets what happens when a photo is still too large at quality 30:
  - Save at the lowest quality (with a warning)
  - Reduce the resolution by 10% and retry (up to 5 times)
- **Background color for JPEG** is the color used to fill transparent areas when an image with transparency (such as PNG) is saved as JPEG (white by default). It doesn't appear when you export to PNG or WebP.
- Colors are exported in sRGB. In photos with a wide color range (Display P3), such as iPhone photos, very vivid colors may become slightly less vivid.

### Photo info (Exif)

Choose how to handle the information in photos, such as the date taken and the camera model.

| Option | Description |
|---|---|
| Keep all | Keeps all Exif info in the photo |
| Remove location only (default) | Removes only the location (GPS) data and keeps the rest |
| Remove all | Doesn't save any photo info |

- Whichever you choose, photos are rotated to the correct orientation when exported.
- Photo info can be kept only when the original photo is JPEG or HEIC and you export to JPEG. When the original is PNG or WebP, or when exporting to PNG or WebP, no photo info is saved, including the date taken, whichever you choose (the same as Remove all).
- Only Exif info is kept. Descriptions, ratings, and other info stored in other forms (XMP or IPTC) aren't kept.

### Watermark (Pro)

Turn on **Add a watermark** to add text (for example, © 2026 Your Name) to photos.

- Choose one of nine positions (Top left, Top center, Top right, …, Bottom right).
- The size and margin are set as a percentage of the photo's long edge, so the watermark looks the same on portrait and landscape photos.
- You can also choose the opacity, text color, shadow, and font. Characters missing from the chosen font (such as Japanese) are drawn with a font that has them.

### File name and location

- Photos are saved to a "KaruPhoto Output" folder inside the original folder, or to a folder you choose with **Choose folder...**. In the Japanese UI, the folder name is "かるフォト出力".
- With **Add "_small" to file names** on, photos are saved with names such as "IMG_0001_small.jpg".
- **When a file with the same name exists**: choose Add a number, Overwrite, or Skip. A photo is never exported if it would overwrite the original file, whichever you choose.
- An example of the output name of the first photo appears at the bottom.

Pro also offers the following:

- **Name files with a pattern**: Name files by combining tokens, such as `{date:yyyyMMdd}_{seq:000}`.

  | Token | Meaning |
  |---|---|
  | `{name}` | Original file name (without the extension) |
  | `{date:yyyyMMdd}` | Date taken |
  | `{time:HHmmss}` | Time taken |
  | `{seq:000}` | Sequence number (the number of zeros sets the digits) |
  | `{camera}` | Camera model |
  | `{w}` / `{h}` | Width / height after export |

- **Sort into folders by date taken**: Creates folders named after the date taken (for example, 2026-12-10 with `yyyy-MM-dd`) in the output location.
- **Set the file's modified date to the date taken**: Sets the modified date of each exported file to the date the photo was taken, so sorting by date in File Explorer lists photos in the order they were taken.

For photos without a date taken, the file's modified date is used.

### Other

**Photos processed at once** sets how many photos are processed at the same time. Automatic uses half of the CPU cores. More may be faster but uses more memory.

### Preview

- The preview appears below the settings panel when you add photos. It shows the photo selected in the list (or the first photo) processed with the current settings, its estimated file size and how much smaller it is, and the size, format, and quality after export. The estimated size is the same as the size of the file exported with the same settings.
- Click the image to view it at actual size (one image pixel per screen pixel), because differences in quality are hard to see in a reduced view.
- Click the heading to collapse the preview and get more room for the settings.
- In the free version, you can choose WebP (Pro) in **Output format** and check its look and size in the preview (the purchase options appear when you export). Other Pro features, such as the target file size and the text watermark, can't be tried in the preview in the free version.

### Export and results

- When you click **Start export**, the app first reads the photo information and then exports the photos. The progress appears in the bottom bar. **Cancel** stops the export (photos already exported are kept).
- If you close the window during an export, the app asks whether to stop exporting and close.
- When the export finishes, each photo is listed with its original size → exported size (how much smaller) and its status: Done, Warning, Failed, or Skipped. Failures and warnings include the reason and are listed first.
- The total reduction and the number of photos in each status are also shown.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `Ctrl+O` | Add photos |
| `Ctrl+Shift+O` | Add folder |
| `Ctrl+Enter` | Start export |
| `Esc` | Cancel looking for photos or the export |

You can move to every button and setting with the `Tab` key.

### Theme

In **Theme** on the settings page, choose Light, Dark, or Use Windows setting.

### Display language

At first, the app is shown in Japanese if the Windows display language is Japanese, and in English otherwise.
In **Display language** on the settings page, you can choose 日本語 (Japanese), English, or Use Windows setting. The change takes effect when you restart the app.

### App information

These buttons are at the bottom of the settings page:

- **About this app**: The app version and other information
- **License information**: The licenses of the software KaruPhoto uses
- **User guide**: This user guide
- **Release notes**: What changed in each version (opens in your web browser)
- **More apps**: Other apps by the developer of KaruPhoto (opens in your web browser)
- **Rate this app**: The ratings and reviews page in the Microsoft Store

**Release notes**, **More apps**, and **Rate this app** are available in KaruPhoto 1.2.0 and later.

## 3. Free version and Pro

The free version has no limit on the number of photos, and no logo is added to exported photos.
Removing location data is also available in the free version.

| Feature | Free | Pro |
|---|:---:|:---:|
| Open JPEG, PNG, WebP, and HEIC | ✓ | ✓ |
| Automatic orientation correction | ✓ | ✓ |
| Resize by long edge, short edge, width, height, or percentage | ✓ | ✓ |
| Export to JPEG (with quality) and PNG | ✓ | ✓ |
| Remove location data | ✓ | ✓ |
| Preview and estimated file size before export | ✓ | ✓ |
| Custom presets | 1 | Unlimited |
| Compress to a target file size | — | ✓ |
| Export to WebP | — | ✓ |
| Watermark | — | ✓ |
| File name patterns, folders by date taken, and setting file times to the date taken | — | ✓ |

Pro is available in two types:

| Type | Description |
|---|---|
| Lifetime | Buy once and use it forever |
| 1-month pass | Use it for 30 days from purchase. It doesn't renew automatically, so there's nothing to cancel. You can buy it again after it expires |

To buy Pro, use either of these. The price is shown on the purchase screen.

- When you try to use a Pro feature (an item with a lock icon), click **Buy lifetime** or **Buy 1-month pass** in the dialog that appears
- Click **Purchase** in KaruPhoto Pro on the settings page

KaruPhoto Pro on the settings page shows the current status: Free version, Pro (lifetime), or Pro (1-month pass) with its expiration date and time. You can buy the lifetime version while using a 1-month pass.

Purchases are tied to your Microsoft account, so you can use Pro on other PCs where you sign in with the same account.

## 4. Troubleshooting

### HEIC photos can't be opened

To open HEIC photos, you need "HEIF Image Extension" and "HEVC Video Extensions" from the Microsoft Store.
If they aren't installed, a message appears at the top of the window when you add HEIC photos. Use the links in the message to open the Store pages of the two extensions and install them.
After installing them, return to the KaruPhoto window. The message disappears and HEIC photos can be opened. If the message stays, restart KaruPhoto. If the thumbnails in the list stay empty, add the photos again.

### "Not exported because it would overwrite the original file" appears

The output location and name are the same as those of the original photo. Choose a different output folder, or turn on **Add "_small" to file names**.

### The target size isn't reached (a warning appears)

The photo was still larger than the target file size at quality 30. Make the size (such as the long edge) smaller, or set **If the target size can't be reached** to "Reduce the resolution by 10% and retry".

### I bought Pro, but the app shows the free version

- Check that you're signed in to the Microsoft Store with the Microsoft account you used for the purchase.
- Opening the settings page again reloads the status. If it doesn't change, restart KaruPhoto.
- A 1-month pass expires 30 days after purchase. You can check the expiration in KaruPhoto Pro on the settings page.

### "Purchase not completed" appears

Check that you're connected to the internet and signed in to your Microsoft account in the Microsoft Store app, and then try again.

### "Couldn't check your Pro status with the Microsoft Store" appears

This appears when the app can't connect to the Microsoft Store and can't tell whether you have Pro. Check your internet connection, and try again later.
If you change the settings so they don't use Pro features, you can export right away.

### "Couldn't read your previous settings" appears

The app started with the default settings, for example because another app was using the settings file. To protect your original settings and presets, changes you make during this time aren't saved.
Restarting KaruPhoto may bring your settings back.

### "Couldn't save your settings" appears

Your changes to settings and presets haven't been saved, for example because there isn't enough disk space. They will be lost if you close the app now.
Check the disk space, and then change any setting. The app tries to save again.

### I can't find the exported photos

Click **Open output folder** on the results screen. With the default settings, they're in a "KaruPhoto Output" folder inside the folder of the original photos.

### The colors look slightly different from the original

Photos from devices such as iPhones use a color range wider than sRGB (Display P3). KaruPhoto exports in sRGB so that photos look right on blogs and social media. Very vivid colors may become slightly less vivid.

### The app is shown in a language I can't read

Click the gear (Settings) on the title bar, choose "English" in the second item (Display language), and click the restart button that appears.

### I want to reset the settings

In Windows **Settings** → **Apps** → **Installed apps**, click **…** next to "KaruPhoto", choose **Advanced options**, and click **Reset**. Your custom presets are also deleted.

### I want to see the details of an error

When a result says "unexpected error", the details are written to a log file:

`LocalState\logs\app.log` in the folder whose name contains `KaruPhoto` in `%LOCALAPPDATA%\Packages\`

When you contact us, including the contents of this file helps us find the cause. The log contains the locations of photos, which may include your Windows user name. Remove any parts you don't want to share before sending it.

## 5. Uninstalling

In Windows **Settings** → **Apps** → **Installed apps**, click **…** next to "KaruPhoto" and choose **Uninstall**.

The settings and logs are deleted. Exported photos are not deleted.

## Contact

To report a bug or make a request, please use [Issues](https://github.com/SystemAzmax/AppDocs/issues).
The page is shared by several apps, so choose **KaruPhoto** as the app.
Anyone can see that page, so don't attach files or images that show personal information.
