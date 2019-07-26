## NSLog
`NSLog( mesg )`

Logs to console.

* `mesg`: String with the message to log.

## SysRefresh

## Exit
`Exit`

Quits the app.

## MsgInfo
`MsgInfo( cMesg, [cTitle] )`

Shows an Alert View with a button.

* `cMesg`: String with the content of the message.
* `cTitle`: String with the content of the title (optional).

## MsgYesNo
`MsgYesNo( cMesg, [cTitle] )`

**Returns BOOL** yes has been pressed.

Shows an Alert View with yes and no actions. 

* `cMesg`: String with the content of the message.
* `cTitle`: String with the content of the title (optional).

## SetBkColor
`SetBkColor( red, green, blue, alpha )`

Changes the background color of the view.

* `red`: Value of red up to 255.
* `green`: Value of green up to 255.
* `blue`: Value of blue up to 255.
* `alpha`: Value of opacity up to 100.

## SetStatusBar
`SetStatusBar( style )`

Changes the status bar to light or default.

* `style`: If 1, sets status bar to light.

## CreateButton
`CreateButton( title, x, y, width, height )`

Shows a button on the view.

* `title`: String with title of the button.
* `x`: x position on the view.
* `y`: y position on the view.
* `width`: Width of the button.
* `height`: Height of the button.