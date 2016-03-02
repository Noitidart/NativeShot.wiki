## 1.6
* [ ] when save-browse and do replace, on `addEntryToLog` I should replace the entry IF a pervious entry exists for it
* [ ] detect errors and handle on api
  * [ ] especially dropbox upload getting 400 and data.object of failed to connect to db, retry on that without user inform
  * [ ] initial not-logged-in on imgur, navigate to imgur then let it load, then try again, if still, then prompt user
* [ ] trash icon for trashing, delete icon for deleting
* [ ] connect buttons up for user interaction/progress-updates
* [ ] While a oauth flow is pending, it should block all other requests to that same oauth flow (from other buttons). It should set those buttons to the same state.
* [ ] If uploaded to multiple accounts. and user is current session is acct A. and on options page they are delting an image uploaded to acct B. then tell them wrong account, and restart browser and pick other acct or something, i have no yet implemented the sliphover on top so i cant do user ineraction there. that sliphover on top is planed for 1.7
* [ ] work to get screenname and uid for all routes of oauth

## 1.7
* [ ] System global hotkey (with key listener during key selection)
* [ ] Share to facebook support
* [ ] Sliphover ontop of the option box when have a list of options to pick from or API calls to show status of operations
  * [ ] Options to pick which folder on imgur/dropbox/gdrive the file is uploaded into
  * [ ] Option to pick Tesseract language
* [ ] Async XHR in workers
* [ ] On main.xhtml when click delete it should show another sliphover on top of it to show the status

## 1.8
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

## Anytime
* [ ] On options.xhtml the text of quick save folder should be made to fit if too long, do not ellipses though so user can highlight and copy (it has the proper format from sup to span so user can highlight copy and paste to jump to that directory)
* [ ] Filter main.xhtml images by date