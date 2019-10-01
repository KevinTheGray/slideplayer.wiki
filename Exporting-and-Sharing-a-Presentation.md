This page contains information on exporting a build from xcode, sharing a presentation and instructions on using a shared presentation.
## Exporting a build
Currently, you will need XCode to export the app.  With the method of exporting described below, users of the app are likely hit this issue: [https://support.apple.com/kb/PH25088.](https://support.apple.com/kb/PH25088) It is simple to work around as described in the link.

1. In XCode, `options + click` on the play button on the top left of the screen.
2. On the panel that appears, select Archive.
3. Ensure the Build Configuration is set to Release, then click the Archive button on the bottom right of the panel.
4. Once that completes, select Distribute App in the window that appears.
5. Select the Copy App method and select Next.
6. Choose a location to export to and Export.

You have now exported the app, and the app will be located in the location you selected in step 6.

## Sharing a presentation
To share a presentation, you will need an [exported build](#Exporting-a-build), a slide presentation JSON file, and optionally the dynamic files folder and the replace file as well.  Zip all of these entities into a single directory and share.  

## Using a shared presentation
1. Unzip the .zip
2. Open `FlutterSlides` (if Mac OS will not let you open it because it is an untrusted developer, follow instructions here: https://support.apple.com/kb/PH25088)
3. Go to File -> Open (or tap the Open button)
4. Open the presentation JSON file that was shared with the presentation, and be sure that the dynamic files folder that was shared with it is in the same directory as the presentation file.

**To advance:**
- right arrow
- or, spacebar

**To go back:**
- left arrow

**To toggle slide selector sidebar:**
- `]` to show
- `[` to hide

**To change to a new slide in sidebar:**
- `z + click` on the slide
   
**To present fullscreen**
- `cmd + ctl + F`
- or, select the green "full screen" button in the upper left of the window
   
**To leave fullscreen**
- `cmd + ctl + F`
- or, move your cursor to the top of the screen and tap the green button in upper left