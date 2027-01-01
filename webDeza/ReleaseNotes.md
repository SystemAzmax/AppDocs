# webDeza Release Notes

English | [日本語](ReleaseNotes_ja.md)

## 1.2.0

```text
New features

- Added "Release notes", "More apps", and "Rate this app" to the Help menu.
- You can now choose "Use Windows Setting" as the display language.

Improvements

- Fixed an issue where edits could be lost if you clicked the image or closed the window before an edit finished.
- Fixed an issue where presets and other settings could be lost when more than one webDeza window was running.
- If the settings file can't be read, webDeza now keeps a copy of it so that your settings and presets are not lost.
- The app no longer stops responding while it looks for images in a folder for batch processing, or while Magic Wand works on a large image.
- webDeza no longer keeps using more Windows resources when it processes a very large number of images.
- webDeza now explains why when an image is too large for WebP, or when a lossless WebP file doesn't fit the size limit.
- Importing settings no longer uses network folders written in the file. To use one, choose it again when you select a folder.
- When you use webDeza from AI apps (the MCP server), open images can now use up to 4 GB in total, including their edit history.
```

## 1.1.0

```text
Improvements

- Improved the safety of using webDeza from AI apps (the MCP server). When opening or saving images, paths must now start with a drive letter, such as "C:". Network share paths (paths that start with a server name) can no longer be used. To work with images in a shared folder, map it to a drive letter or copy the images to your PC first.
```

## 1.0.0

```text
Initial release.
```
