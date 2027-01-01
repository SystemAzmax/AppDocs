# StepsMaker User Guide

English | [日本語](UserGuide_ja.md)

StepsMaker creates a step-by-step guide with screenshots and descriptions. Just start recording and work as usual.
You can export your guide to HTML and images for free, and to Excel, Word, and PDF with StepsMaker Pro.

- [1. Getting started](#1-getting-started)
- [2. Screens and controls](#2-screens-and-controls)
- [3. Before you share a guide](#3-before-you-share-a-guide)
- [4. Troubleshooting](#4-troubleshooting)
- [5. Uninstalling](#5-uninstalling)
- [Contact](#contact)

## 1. Getting started

### Start the app

Start **StepsMaker** from the Start menu.
The first time you start it, **What StepsMaker records** appears. Read it, and then select **OK**.

### Create a guide

1. Select **Start recording**. The StepsMaker window is minimized, and a small recording toolbar appears instead.
2. Do what you want to show in the guide, just as you normally would. A step is added each time you click or press a key.
3. When you finish, select **Stop** on the recording toolbar. The StepsMaker window comes back with the recorded steps on the left.
4. Select a step in the list and edit its **Description** on the right. Use **Delete** to remove steps you don't need.
5. Enter a **Guide title**, and then select **Save**. You can open the guide later and keep editing.
6. Select **Export**, choose a format, and then select **Export**.

- The recording toolbar doesn't appear in screenshots (it might on older versions of Windows 10).
- If a guide is open when you start recording, the new steps are added to the end of it. To start a separate guide, select **New** first.

## 2. Screens and controls

### Recording toolbar

| Item | Description |
| --- | --- |
| **Pause** / **Resume** | Stops recording for a while. Nothing you do while recording is paused is recorded |
| **Capture now** | Takes a screenshot and adds it as a step. You can use it while recording is paused. The description is empty, so write one later |
| **Add a note** | Adds text to the **Note** of the last step. Recording is paused while you type. Press Ctrl+Enter to add it, or Esc to cancel |
| **Stop** | Ends the recording and returns to the StepsMaker window |

A keyboard icon appears when **Include what you type in descriptions** is turned on in Settings (version 1.1.0 and later).

Drag the left edge to move the toolbar out of the way.

While you use other apps, you can also use hotkeys. You can change them in Settings.

| Hotkey (default) | Action |
| --- | --- |
| Ctrl+Shift+F9 | Start or pause recording |
| Ctrl+Shift+F10 | Capture manually |
| Ctrl+Shift+F11 | Stop recording |

### What becomes a step

| Action | What is recorded |
| --- | --- |
| Click, right-click, double-click | The screen at the moment you click. The control you clicked is marked with a red box |
| Typing | Text you type in one go becomes one step, with a screenshot taken after you finish. What you typed is not included in the description. In version 1.1.0 and later, you can turn on a setting to include it |
| Shortcut keys, Enter, Tab, and so on | The screen when you press the key, and the name of the key |

By default, scrolling is not recorded. To include the screen after scrolling, use **Capture now**.
In version 1.1.0 and later, if you turn on **Record scrolling** in Settings, the screen after you scroll with the mouse wheel becomes one step. Scrolling with a touchpad might not be recorded.

#### Include what you type in descriptions (version 1.1.0 and later)

If you turn on **Include what you type in descriptions** in Settings, the contents of the box you type in are added to the description, such as *Enter "Yamada" in the "Name" box.* This includes any text that was already in the box.

- In the following cases, the contents are not included, and the description looks like *Type text in the "Name" box.*
  - Password boxes and read-only boxes
  - Boxes whose names contain words such as "password" or "PIN" (version 1.2.0 and later)
  - Places that aren't single-line text boxes, such as the body of a Word document or an Excel cell
  - Contents with line breaks, or longer than 100 characters
  - Apps that don't tell Windows what is in the box
  - When you press Enter right after typing, for example in an address bar (it is included in some cases)
- **Regenerate description** brings back the description without what you typed.
- Credit card numbers can't be told apart from ordinary text. PINs, and passwords that you made visible, for example with a "Show password" button, might not be recognized either. Turn this off or pause recording before you type them.

### Capture area

Choose the **Capture area** at the upper right before you start recording.

| Item | Description |
| --- | --- |
| **Window you use** | Captures only the window you click or type in (default) |
| **Entire monitor** | Captures the whole monitor you are working on |
| **All monitors** | Captures all connected monitors |

### Editing steps

| Action | Description |
| --- | --- |
| **Add a step** | Adds a step after the selected one, using **Add image file...** or **Add image from clipboard** |
| **Move up** / **Move down** | Changes the order. You can also drag steps, or press Alt+Up and Alt+Down |
| **Duplicate** | Makes a copy of the step |
| **Merge with previous step** | Combines the step with the one before it. The descriptions and notes are joined, and the image of the later step is kept |
| **Delete** | Removes the step. You can also press Delete |
| **Undo** / **Redo** | You can also press Ctrl+Z and Ctrl+Y. You can undo a whole recording at once |
| **Regenerate description** | Replaces the description you edited with an automatic one |
| **Highlight** | Shows or hides the red box. You can also move or resize the box on the image |
| **Guide title**, **Overview** | Appear at the beginning of the exported guide |
| **Revision history** | List the version, date, author, and changes, oldest first. It becomes a table when you export to Excel, Word, or PDF with a template |

### Drawing on images

Choose a tool above the image, and then drag on the image (for **Text** and **Number**, click where you want to put it).
You can select what you added to move it, change its size or color, or remove it with **Delete annotation**.

| Tool | Description |
| --- | --- |
| **Select** | Selects and moves what you added |
| **Arrow**, **Rectangle**, **Text**, **Number** | Add annotations. The number goes up by one each time you click (Pro) |
| **Blur**, **Mosaic** | Hide something you don't want to show. The free version allows one blur or mosaic per step |
| **Crop** | Drag to choose the part to keep. Use **Remove crop** to bring back the whole image (Pro) |

You can also use the keyboard. Press Tab to move to the image, and then use these keys.

| Key | Action |
| --- | --- |
| Page Down / Page Up | Selects annotations, automatic blurs, and the highlight one by one |
| Arrow keys | Move the selected item. Hold Shift to move it 10 pixels at a time |
| Ctrl+arrow keys | Resize the selected item |
| Delete | Removes the selected item |
| Enter | Adds an annotation at the center of the image with the current tool |
| Esc | Clears the selection |

### Exporting

| Format | Description |
| --- | --- |
| HTML | One file with the images inside. Opens in a browser |
| Images | A PNG for each step, plus `steps.txt` with the descriptions, in a new folder |
| Excel, Word, PDF | A4 pages, portrait or landscape. Templates can add a cover page, revision history, header, and footer (Pro) |

| Item | Description |
| --- | --- |
| **Orientation (A4)** | Choose **Portrait** or **Landscape** (Excel, Word, and PDF) |
| **Put each step on its own sheet** | Makes one sheet for each step (Excel) |
| **Template** | Select **New…** to create one and **Edit…** to change it. A template keeps your company name, logo, cover page, and text such as "Confidential" (Excel, Word, and PDF) |
| **Author (optional)** | Appears in the guide if you enter it |
| **Shrink large images** | Shrinks images wider than **Maximum width (px)** |
| **Use JPEG images to make the file smaller** | Makes the file smaller, but the edges of text might look slightly blurry |

### Settings

Select the gear button or press Ctrl+, to open Settings. You can't open it while recording or exporting.

| Item | Description |
| --- | --- |
| **Theme** | Choose **Use Windows setting** (default), **Light**, or **Dark** |
| **Display language** | Choose **Use Windows setting** (default), 日本語, or English. The language changes after you restart the app |
| **Record scrolling** | When this is on, the screen after you scroll becomes a step. Off by default (version 1.1.0 and later) |
| **Include what you type in descriptions** | When this is on, the contents of the boxes you type in are added to the descriptions. Off by default, and the app asks you to confirm when you turn it on (version 1.1.0 and later) |
| **Hotkeys** | Select a box and press the keys you want. **Restore defaults** brings back the original keys |
| **What StepsMaker records** | Shows the explanation from the first start again |

When the app is shown in Japanese, you can also choose the writing style of the descriptions.

### App information

This section is at the end of Settings.

| Item | Description |
| --- | --- |
| **About this app** | Shows the app version and other details |
| **License information** | Shows the licenses of the software this app uses |
| **User guide** | Opens this page in your web browser |
| **Release notes** | Shows what changed in each version in your web browser (version 1.2.0 and later) |
| **More apps** | Shows other apps by this app's developer in your web browser (version 1.2.0 and later) |
| **Rate this app** | Opens the ratings and reviews page in the Microsoft Store (version 1.2.0 and later) |

### StepsMaker Pro

Features marked with a lock are available when you buy StepsMaker Pro. Buy it once and keep it.
To buy it, select a feature marked with a lock, or select **StepsMaker Pro** from the **…** menu at the top. The Microsoft Store shows the price.

| Feature | Free | Pro |
| --- | --- | --- |
| Recording, editing, and saving (no limit on the number of steps) | Yes | Yes |
| Export to HTML and images | Yes | Yes |
| Blurs and mosaics | One per step | As many as you need |
| Export to Excel, Word, and PDF, and templates | | Yes |
| Arrow, rectangle, text, and number annotations, and cropping | | Yes |

## 3. Before you share a guide

Screenshots show everything that was on the screen. Check the image of every step before you export.

- **Text you type** is not included in the descriptions by default, but it does appear in screenshots. If you recorded with **Include what you type in descriptions** turned on, check the descriptions too. Also look out for names, email addresses, and notifications.
- **Password boxes** are blurred automatically, but they can't be found in some apps. Passwords that you made visible, for example with a "Show password" button, might also be missed. Use **Blur** or **Mosaic** to hide any that were missed. Automatic blurs don't count toward the one blur per step in the free version.
- **The guide file (.stepsmk) still contains the original images.** Anyone who opens it can see what is under a blur or mosaic, and what you cropped out. Share an exported file instead. Exported files don't contain the hidden parts.
- **The guide file (.stepsmk) also keeps the names of the buttons and windows you used,** even if you edit the descriptions. A window name can include things like the name of the file you had open.

## 4. Troubleshooting

### No steps are added

- If the recording toolbar says **Paused**, select **Resume**.
- Because of how Windows works, StepsMaker can't record what you do in apps that run as administrator. Use **Capture now** to take a screenshot, and write the description yourself.

### "Some keyboard shortcuts are unavailable" appears

Another app or another StepsMaker window is using the same keys. Choose different keys under **Hotkeys** in Settings, or use the buttons on the recording toolbar.

### The description doesn't include the name of the button

Some apps don't tell Windows the names of their buttons. Edit the **Description** yourself.

In version 1.1.0 and later, if you select a step where the name of the control you clicked is unknown, **Suggest a name** appears under **Control** on the right. It reads the text near where you clicked from the image and shows suggestions. Choose the right one to add it to the description. Text can be misread, so check the result. The image is never sent outside your PC.

If "No language for reading text is installed on this PC" appears, open Windows Settings, go to **Time & language** > **Language & region**, and add the language you want to read.

### A blur appears where it isn't needed

Right after a screen with a password box changes, a blur might appear where the box used to be. Select the blur, and then select **Delete annotation**.

### "Some password boxes might not have been checked" appears

When many windows are visible or an app responds slowly, StepsMaker might not be able to check every password box. Review the images in your steps. If a password is visible, hide it with **Blur** or **Mosaic**.

### I closed the app without saving

The next time you start the app, **You have an unsaved guide** appears. Select **Open** to continue editing, or **Delete** if you don't need it.

### "The image in step N can't be read" appears when I export

The image in that step is damaged or too large. Delete the step, or replace it by adding a step with another image, and then export again.

### I can't open a guide file

If the message says "It was created with a newer version of StepsMaker.", update the app from the Microsoft Store.
If it says "The file isn't a StepsMaker guide, or it's damaged.", copy the original file again.
If it says "The guide is open in another window", edit it in the window that comes to the front, or close that window and open the file again. A guide can't be open in two windows.

### I bought Pro but can't use its features

- Make sure you are signed in to the Microsoft Store with the Microsoft account you used to buy it.
- Connect to the internet and restart the app.

### I want to continue editing on another PC

Copy the file you made with **Save** (.stepsmk) to the other PC and open it. If StepsMaker is installed there, you can also double-click the file.

## 5. Uninstalling

Right-click **StepsMaker** in the Start menu, and then select **Uninstall**.

- Unsaved guides, templates, and settings are deleted. If you want to keep a guide, use **Save** to save it as a file first.
- Files you saved (.stepsmk) and exported files are not deleted.

## Contact

Report problems or send requests on [GitHub Issues](https://github.com/SystemAzmax/AppDocs/issues).
The page is shared by several apps, so choose **StepsMaker** as the app.
Anyone can see that page, so don't attach guide files or images that show personal information.
For privacy, see the [Privacy Policy](PrivacyPolicy.md).
