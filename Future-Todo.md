### 1.6
* [x] `nodata:` should become `nobtn:` and worker `getBtnStore` should work with it, but all this needs is the deferred stuff, no need for data or other stuff.
  * [ ] rename `nodata:` to `nobtn:` **_Decided not to land this in v1.6 will land later_**
* [ ] dont tie fhr to btn from start. fhr is ONLY needed for auth function, it should tie it in here, and destroy it here, and if not yet destroyed it should set up the btn close to handle this destroy (just push to its unloaders OR just test if it has a FHR then destroy it) **_Decided not to land this in v1.6 will land later_**
* [x] detect errors and handle on api
  * [x] especially dropbox upload getting 400 and data.object of failed to connect to db, retry on that without user inform
  * [x] initial not-logged-in on imgur, navigate to imgur then let it load, then try again, if still, then prompt user
* [x] trash icon for trashing, delete icon for deleting
* [x] connect buttons up for user interaction/progress-updates
* [ ] While a oauth flow is pending, it should block all other requests to that same oauth flow (from other buttons). It should set those buttons to the same state. **_Decided not to land this in v1.6 will land later_**
* [x] If uploaded to multi accounts. If on options.xhtml and hit delete, it should auth that acct. But NOT pick it. Picking should still be offered to user from a btn if they havent picked yet.
* [x] work to get screenname and uid for all routes of oauth

### 1.7
* [ ] System global hotkey (with key listener during key selection on options page)
* [ ] Share to facebook support
* [ ] Sliphover ontop of the option box when have a list of options to pick from or API calls to show status of operations
  * [ ] Options to pick which folder on imgur/dropbox/gdrive the file is uploaded into
  * [ ] Option to pick Tesseract language
* [ ] Async XHR in workers
* [ ] On main.xhtml when click delete it should show another sliphover on top of it to show the status

### 1.8
* [ ] Redo canvas editor per these tutorials:
  * http://simonsarris.com/blog/510-making-html5-canvas-useful
    * After mimicing that, see how he resized stuff here - http://simonsarris.com/blog/225-canvas-selecting-resizing-shape
* The editor should be a cross of LightShot, Nimbus, and Easy Screenshot editors
  * Each object drawn, should be re-selectable and modified by any new settings applied from the toolbar.
    * Clicking on an object brings it to the front most of any other objects.
* Tools
  * Marker
  * Color - eyedropper
  * Color Transparency
  * Line Thickness (affects marker and shape borders)
  * Shadow - size/distance/color/transparency
  * Line - arrow on start/arrow on end/arrow
  * Shape - square/rounded square/circle/fill color+transparency [the picker for fill color+transparency shoul be same as color from above, it should also offer eyedropper)
  * Blur - gausian/mosaic
  * Numbering Objects - Click an unnumbered object to give it a number; Click a numbered object to remove the number; The numbering is recounted on each change
  * Undo - all
  * Redo
  * Feature Size - enlarge/small (affects toolbar, and resize drop points, maybe not the selection stroke border but think about it)

### Anytime
* [ ] On options.xhtml the text of quick save folder should be made to fit if too long, do not ellipses though so user can highlight and copy (it has the proper format from sup to span so user can highlight copy and paste to jump to that directory)
* [ ] Filter main.xhtml images by date
* [ ] when save-browse and do replace, on `addEntryToLog` I should replace the entry IF a pervious entry exists for it
* [ ] if a window that has the FHR is closed, handle this
* [ ] if on autoretry, resume has to come into like meta. then handle this. right now i put this to low priority, because if it fails it will fail on img insert. and meta is called after img insert.
* [ ] Bring old twitter notification system to the new attn bar system
* [ ] If anything is bad in the bar, make the bar red, if not then make it gray. if anything pending, make it yellow.
* [ ] Complete the localzation, v1.6 had so much new stuff, I didn't keep up with the localization
* [ ] Twitter is currently listening on core.addon.id as well, when I hook it up to new attn bar module I should diffrentiate that
* [ ] Introduced with v1.6, if go save browse, the attn bar for "Saving" is shown, but if cancel its not undone

### Old Todo
This was my initial brainstorming. It's now here just for my reference, as it MAY be useful. A big MAY, it probably is useless.
> ### Planned Features
> * Multiple Monitor Support
>   * When create drawing editor canvas, create a single canvas from the top-left most coord to the bottom-right most coord
> * Native Hotkey Support
>   * Even if user focus is not in Firefox, and the user presses like F10, then it should trigger "Left Click" on toolbar button
> * Toolbar Button
>   * Left Click
>     * Immediately freeze and pull up editor
>   * Middle Click
>     * Allow custom time entry delayed freeze/editor
>   * Right Click
>     * Use default time delayed freeze/editor
>   * Multiple Middle/Right Clicks
>     * Should queue/stack time delayed's
>     * When the editor is showing
>       *  *NEEDS FURTHER THOUGHT*
>          * All timers in queue should be paused
>          * Screenshot should continue to be taken in background and then shown in queue in Editor
> * Editor
>   * Edit Toolbar
>     * Load Previous
>       * Option asking how many previous screenshots to keep in memory, so user can re-visit
>       * If queued screenshots are taken they should be added, but should not push out older ones from memory until user actually "visits" the taken screenshot
>       * Remove from memory the older previous ones on exit of editor, meaning if queued shots taken and cut off was 10 images, but now its at 20 images because 10 queued ones got added while editor was open, and the user viewed all new 10, dont push out the old 10 until editor close
>     * Portion Selection
>       * Should offer shape selection (rectangular) and lasso selection
>       * Smart Window Selection
>         * After screen is frozen and edit environment is entered, the js-ctypes should have taken coords of all windows, so users can easily select a window rather then have to try to perfectly crop the window
>       * Drawing
> 
>         > Each drawing should get it's own layer so it can be moved around, sized, color changed, opacity, thickness/weight changed, or resized. Holding alt/ctrl/shift during resize should do symtery etc. Arrow keys should move, holding alt/ctrl/shift should do like 1px move, 10px, 40px move. Holding alt/ctrl/shift should do straight lines. Basically mimic photoshop/gimp/mspaint as much as possible, while maintaining extreme simplicity.
>         * Line
>           * Allow control over head angle
>         * Text
>         * Shapes
>         * Blur
>         * Color
>         * Pencil/Free Draw
>         * Shape/Lasso Selection
>           * Selection should then be fillable/blurrable on single click
>   * Action Toolbar
> 
>     > If use right clicks, then don't exit editor but allow multiple actions, if user left clicks, exit editor and execute action
>     * Share
>     * Print
>     * Similar Image Search
>     * Copy to Clipboard
>     * Print
>     * Refresh
>     * Cancel & Exit Editor (Hotkey: Esc)
>     * Upload
>       * Copy to clipboard the uploaded url
>     * Save to Disk
>       * Copy to clipboard the file uri of where it was saved to
> 
> ### Features in Brainstorming Stages
> * Pick area functionality
>   * Allow freeze then pick area __*[decided to go with this]*__
>   * <strike>Allow keeping things live while picking area</strike>
> 
> ### Import from my old addon ideas wiki
> This is my old writeup and I need to format and move things to above sections from here
> > #### Screenshot Tool
> * Allow keypress to take shot
> * Allow countdown to take shot (THIS IS IMPORTANT, it allows interaction and then when mouse is hovering or alt+tab menu is showing or something that shows after interaction THEN it will take the shot) (show countdown)
> * Allow click to take shot (like all other add-ons)
>  * Allow full webpage screenshot
>  * Allow full monitor screenshot
>  * Allow setting window take shot of (unlike others they make you resize a square, resizing perfectly on a window is hard) (maybe not offer this, see the editor smart window selection tool) (maybe offer both)
> * After shot open editor from where they can
>  * Save to disk
>  * Copy to clipboard (so can paste into their email (ie: gmail) or software)
>  * Upload (imgur, photobucket, some other pouplar ones) (default should be anonymous upload) (option for "to account" upload, should be done without having to tap into api, just if logged in with browser it should do the trick)
>  * Print
>  * Share without needing api login in the addon, as long as they are logged in on the browser it will work
>    * Twitter, FB, Pintrest, BK etc
>  * Edit
>    * Crop
>     * Select tool (lasso, rectangular, circular, maybe magic wand [sounds hard]) (allow filling, blurring, deleting [delteing makes it transparent] of selection)
>     * Actually instead of window selection before hand. Get all windows visible with js-ctypes and get their coordinates on the monitor. Then offer in the editor smart window selecting.
>     * Draw arrow (control on weight, allow arrow end/start options, even disabling both so its just a line, end arrow point style)
>     * Text blocks (roate, font, sizing)
>     * Blur tool (brush, and rectangular select, circular select, lasso select)
>     * Regular keyboard shortcuts like ctrl+z for undo should work
> * A button that links to other API of "Search similar images"
>  * Bing, Tineye, Google
> * Universal hotkey so works from not just firefox (maybe allow replacing print screen button with this or like ctrl + print screen)
> * Also after drawing and stuff done, ulnike lightshot, if the click "upload" or "copy" or etc why close the whole thing, maybe people want to do multiple actions. so maybe make an option to close right away after upload/copy etc or just keep open (maybe long click to keep open but i dont like this long click idea too much)
