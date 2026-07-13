# Settings

To open the control panel, right-click the WMM icon in the panel and select **WMM Settings**.

## Options

Here you will find WMM's general options. Change the wallpaper at startup, choose the aspect mode, image effects, background color and control the slideshow. Each change is reflected in real time on the virtual monitors in the **Displays** section.

### Restart Icon
Completely restarts the engine and the control panel. Useful if the engine becomes unresponsive.

### Log Viewer Icon
Opens the debug log viewer in a separate window. Shows all engine and control panel activity in real time.

### Change wallpaper at startup
If **enabled**, the engine selects new images and regenerates the background from scratch when the computer starts.
If **disabled**, the last saved composition is preserved (ideal if you like how you left it and don't want unexpected changes).

### Distribution
Enables or disables **Spanned Mode**. When enabled, a single panoramic image is used and spread across all monitors at once.
Only available if more than one monitor is active.

### Picture aspect
Controls how the image fits inside each monitor:

- **Scaled**: The image is reduced or enlarged to fill the monitor completely **without deforming it**. If the image does not fill the whole monitor, the remaining space is filled with the selected background color or effect.
- **Zoom**: The image is scaled to cover the entire monitor. If the image and monitor have different proportions, the overflowing parts are cropped.
- **Stretched**: The image is stretched to fit exactly the monitor size, even if it becomes distorted.

### Image effect
Applies a visual effect on the image of each monitor:

- **None**: No effect.
- **Sepia**: Applies an aged, brownish tone to the image.
- **Black and White**: Converts the image to grayscale, removing colors.

### Background effect
Fills the remaining space when the image does not completely cover the monitor (only visible in Scaled mode). You have two options:

- **Blur**: Takes the image itself, blurs it and uses it as a background, creating a continuity effect.
- **Color**: Uses the solid or gradient color you have selected in the "Background color" option.

### Background color
Defines the color of the remaining space when Scaled mode is used or when a monitor has no assigned image. You have three options:

- **Solid color**: A single flat color. You can choose it with the color picker.
- **Horizontal Gradient**: A two-color gradient from left to right.
- **Vertical Gradient**: A two-color gradient from top to bottom.

### Slideshow
Enables or disables automatic image changing. When enabled, the engine changes background images according to the frequency and mode settings.

### Maximum frequency
Sets the maximum limit (in minutes) for the rotation interval. The slider control in the applet menu adjusts to this value.

### Slideshow every
Defines how many minutes the engine will wait between background image changes.

### Slideshow mode
Controls how monitors change images during the slideshow:

- **Sync**: All monitors change at once, taking an image from the same *preset* or from the general library.
- **Async**: Each monitor changes independently, on its own.

**Behavior with Favorites enabled:**
- If **"Favorites Only"** is enabled in the applet menu or in the **Favorites** section, the slideshow will exclusively use images from your **Favorites**.
- If **Sync** mode is active, rotation will only use saved presets, ignoring the rest of the library.
- If **Async** mode is active, rotation will only use saved favorites, ignoring the rest of the library.

---

[Back to English Help](Home-en)