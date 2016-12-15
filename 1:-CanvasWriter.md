# Properties
##### canvas
The Canvas that the CanvasWriter is using.

##### ctx
The CanvasRenderingContext2D of the Canvas.

##### line
The current y-coord to write text on.

##### texts
An array of lines, containing the text and the options used for each line.

##### lastWrite
The last line on this CanvasWriter.

##### lineCount
Amount of lines on this CanvasWriter.

# Methods
##### writeText(text, options, strokeOptions) 
`text` Text to write.  
`options` Options for drawing.  
`strokeOptions` Options for adding a stroke onto the text.  
Writes a line of text. Each call of writeText() is another line.  
Returns this CanvasWriter.

##### writeLines(lines, options, strokeOptions)
`lines` Multiple lines to write, either in an array or separated with newlines.  
`options` Options for drawing.  
`strokeOptions` Options for adding a stroke onto the text.  
Calls writeText() multiple times.  
Returns this CanvasWriter.

##### writeWrapped(text, maxWidth, options, strokeOptions)
`text` Text to write.  
`maxWidth`  Maximum width of the line.  
`options` Options for drawing.  
`strokeOptions` Options for adding a stroke onto the text.  
Writes a line of text. If the line is longer than maxWidth, it will wrap to the next line by cutting off by character.  
Returns this CanvasWriter.

##### writeWrappedLines(lines, maxWidth, options, strokeOptions)
`lines` Multiple lines to write, either in an array or separated with newlines.  
`maxWidth`  Maximum width of the line.  
`options` Options for drawing.  
`strokeOptions` Options for adding a stroke onto the text.  
Calls writeWrapped() multiple times.  
Returns this CanvasWriter.

##### writeWordWrapped(text, maxWidth, options, strokeOptions)
`text` Text to write.  
`maxWidth`  Maximum width of the line.  
`options` Options for drawing.  
`strokeOptions` Options for adding a stroke onto the text.  
Similar to writeWrapped(), but it wraps by whitespace instead of by character.  
Returns this CanvasWriter.

##### writeWordWrappedLines(lines, maxWidth, options, strokeOptions)
`lines` Multiple lines to write, either in an array or separated with newlines.  
`maxWidth`  Maximum width of the line.  
`options` Options for drawing.  
`strokeOptions` Options for adding a stroke onto the text.  
Calls writeWordWrapped() multiple times.  
Returns this CanvasWriter.

##### write()
`lines` Multiple lines to write, either in an array or separated with newlines.  
`maxWidth`  Maximum width of the line.  
`options` Options for drawing.  
`strokeOptions` Options for adding a stroke onto the text.  
Shortcut to writeWordWrappedLines().  
Returns this CanvasWriter.

##### cloneFrom(canvasWriter, limit)
`canvasWriter` A canvasWriter object.  
`limit` How much to clone.  
Copies the text from the given CanvasWriter to this one.  
Returns this CanvasWriter.

##### drawBackground(style)
`style` Fill style to use.  
Returns this CanvasWriter.

##### drawBackgroundImage(buffer)
`buffer' An image buffer.    
Returns this CanvasWriter.

##### isFitting()
Returns whether or not the current text is fitting on the canvas. Not 100% accurate due to fonts.

##### dataURL(type, options)
`type` Type of image for node-canvas.  
`options` Options for node-canvas  
Returns a Promise containing the Data URL.

##### buffer()
Returns a Promise with the buffer.

##### saveFile(path, options)
`path` Path to save to.  
`options` Options for fs.  
Returns a Promise.

##### toString()
Returns the text written on this CanvasWriter.