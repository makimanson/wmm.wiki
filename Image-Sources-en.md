# Image Sources

From here you can add, remove and manage the folders that WMM uses to search for images. Each folder is displayed with its subfolders (if recursion is enabled) and you can control which ones are active.
In the processes and functionalities of this section **original folders or images are never deleted from disk.** Only their references in the library and their **thumbnails** are removed from the cache.

### "Add Source" Button
Opens a dialog to select a system folder. Upon selecting it:

- **Folder with subfolders**: check the *"Include subfolders (Recursive)"* box if you want WMM to also search for images inside all subfolders.
- **Folder without subfolders**: leave the box unchecked to index only the images in the root folder.
- Upon clicking **"Add"**, the folder is registered in the source list, but it is **not scanned immediately**. It is prepared to be processed.
- Thumbnails will be generated and the folder will be indexed during the **next synchronization**, which can be:
  - When you click the **"Resync"** button.
  - When you open the control panel in a new session.
  - When you force a **"Sync Library"** from the applet menu.
  - When the engine starts.
- Until one of these actions occurs, the folder will appear in the list but you will not see its images in the gallery.

### "Remove Source" Button
Removes the selected folder **from the image library.** A confirmation dialog is shown before removal. If you accept:

- The folder disappears from the source list.
- **Thumbnails are not deleted immediately.** They remain in the cache until a cleanup is performed. You can delete them in three ways:
  - Manually: by right-clicking on the folder (or subfolder) and selecting **"Delete cache"**.
  - Automatically: by clicking the **"Resync"** button (the engine detects that the source no longer exists and cleans its cache).
  - Automatically: during a maintenance cycle (library synchronization from the applet or at engine startup).

### "Resync" Button
Scans all image sources again and updates the library. You should use this button when:

- You **add or remove images** manually inside WMM's folders.
- You **change the name or structure** of subfolders.
- You want to **regenerate thumbnails** after moving or modifying images.

During synchronization, WMM traverses all active folders, detects new images, **removes thumbnails** of those that no longer exist, and updates the thumbnail gallery. Upon completion, you will receive a notification with a summary of the changes.

### Folder tree navigation

#### Double-click on a folder
Opens the folder with the system file manager so you can view its contents directly.

#### Right-click on a parent folder
Shows a context menu with these options:

- **Activate/Deactivate folder**: if deactivated, the folder and all its subfolders will stop appearing in the thumbnail gallery. Images will not be included in the slideshow. Useful for temporarily hiding a folder without deleting it.
- **Activate/Deactivate all subfolders**: applies the same state (active or inactive) to all subfolders of the selected folder. Ideal for managing folders with many subfolders at once.
- **Delete folder cache**: this option **only appears if the folder has been previously deactivated**. Deletes associated **thumbnails** to free up space.

#### Right-click on a subfolder
Shows a context menu with these options:

- **Activate/Deactivate subfolder**: controls whether images from this specific subfolder are shown in the gallery and included in the slideshow.
- **Delete subfolder cache**: deletes the **thumbnails** of this specific subfolder.

### Enable/Disable recursion
The *"Recursive"* column in the folder tree shows a switch for each parent folder. When **enabled**, WMM indexes all subfolders inside this source. When **disabled**, it only indexes the images in the root folder, ignoring subfolders.

If you enable recursion, the folder tree automatically expands to show active subfolders. If you disable it, subfolders will not disappear immediately. The change will take effect on the next synchronization (by clicking "Resync", reopening the panel, forcing a library synchronization, or at the next engine start). Until then, subfolders will remain in the gallery and slideshow.

---

[Back to English Help](Home-en)