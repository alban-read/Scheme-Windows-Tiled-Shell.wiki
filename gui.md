# Workspace - tiles

### <a name="the-gui">The workspace</a>

- Provides a tiled workspace with up to five panes. 
  - based on three text panes
    - evaluator to edit and run scheme.
    - response, displays the value returned.
    - transcript, displays any print/output statements.
  - one graphics pane
    - for generating 2D graphics/animations.
  - one documentation pane (HTML view) pane.
    - that allows interactive documentation.

The tiled panes can be rearranged into a few common arrangements using the Arrange menu.

Assuming the default layouts; you enter an expression in the top evaluator pane.

When you execute the expression the results are displayed in the lower pane; any output is printed on the transcript to the right.

The script, its response and its output are separate. 

These are all scrolling text views.

You can select any expression you want to run; and press **shift+return** to run it.

Or you can run the entire script in a focused pane; using **control+return**.

The text panes support drag and drop; you can drag a scheme script file into the evaluator pane.  
You can also drag in selected text from another pane or app.

The file menu allows scripts to be loaded and saved to and from the evaluator pane; suitable for small scripts.

Scheme scripts are syntax highlighted and brackets are matched.

[Keys](https://github.com/alban-read/Scheme-Windows-Tiled-Shell/wiki/Keys)

**Not a file editor**

- The evaluator pane can be used when working on functions, small scripts and for interacting with Scheme.
- When working I typically test functions in the evaluator pane; while adding them to a file open in an editor. 

#### Programming fonts

If you install one of the following coding fonts; the text panes will attempt to use them; in this order

Hack, Deja Vu Sans Mono, Droid Sans Mono, ibm3270 otherwise Consolas.

There is a font selection menu.


### <a name="browser-pane">The Documentation (browser based) pane</a>

This pane exists for application documentation and reference manuals.

Selecting some text in a document and pressing **shift-return** in the browser pane evaluates the selection.

This browser view is potentially fully programmable; but is used here for online documentation. 

------

#### <a name="image-pane">The image pane</a>

This displays an image; created typically by scripts using the Direct 2D based drawing functions.

This pane exists as way to interactively test scripts that draw 2D images.

Can also be used to create simple 2D games and animations; these can also be played back with a compatible player application.


There are examples (fern, tree) in the scripts folder.

If you drag and drop a script onto the evaluator view; then evaluate it; these will draw a sample image.

#### <a name="graphics-functions">Graphics functions</a>

Use the Direct2D library; a hardware accelerated; alpha blending graphics library.

- Use Image Layout to display the graphics pane; your graphics commands will be displayed there.

---

#### <a name="text-panes">Text editor panes</a>

These are the main point of the app.

Using the Scintilla text editing component with some custom logic. 

- Brackets are matched in scheme code as you move the cursor.

- Results from functions are displayed in the response pane.

- Values that are printed are displayed in the transcript.


##### The focused pane

The title is dark for the focused pane.

Click in a pane to focus on it.

- Text is evaluated from the focused plane.
- Key strokes are aimed at the focused pane.


##### Commands in the editor pane

Arrow keys move in the pane.

You can clear a pane with **control-l** (L) as you may expect.

If you type **control-return** the whole focused pane will be evaluated.

If you type **shift-return** the selected text in the focused pane will be evaluated.

This editor has the sort of commands you might expect from a 1990s windows application.
- It does not have the sort of commands you may recall from a 1970s vintage teletype. 
- Lets not judge one other.

##### Zoomable

- The text view zooms in and out; use control and mouse wheel.
- The html view does the same.

---

## <a name="the-escape-key">Escape key handler </a>

*Be mindful; that some code can run away; and never stop; which may require you to kill the app.*

*Attempts to trap the windows escape key do not always succeed*

*Try hard to avoid evaluating infinite loops*

##### Short Escape key press

- The app now checks for the escape key in every frame of animations running in the "every timer". 
- Checks the script queue for pending work; and clears it.
- Opens a message box allowing a user to simulate typing control-c into a terminal when the escape key is pressed and held down.
- The Scheme menu can interrupt scheme; this is exactly the same as pressing escape briefly.

The app checks for escape in a fairly convoluted way; that required an extra function to be added to the scheme source code and use of the scheme timer.

As Scheme runs; at safe points; it checks to see if there are any error conditions; the in-scheme escape key handler works by politely creating a keyboard interrupt. 

That interrupt sets a timer that later raises an escape key pressed error; it does this safely in a few cycles time.  This is how it is polite.

In this way we avoid intervening in normal code execution in a way that usually causes a crash.

In addition other escape key watchers exist in the application.

When the application sees escape it will cancel any animations; drain the script queue of any pending requests; stop running things; and unlock any mutexes; often this is enough.

The combined effect is to :-

- Stop any animations and clear the image viewer.
- Cancel any pending work in the queue.
- Get ready to run new commands.


##### Press and hold the Escape Key.

If Scheme is in an infinite loop that never ends; the user can press and hold down escape.
- A long escape key press will raise a message box.
  - The user can choose then to simulate control-c to scheme.


**Checking the escape key status in your own functions**

You can also if you wish add your own checks for the escape key in your scripts; although it is not likely to be necessary any longer.

For example this is an infinite loop; that will start to count up to infinity; not a good thing to tell a computer to do.

```scheme
; Never ending code
(let loop ((i 1))
  (display (number->string i)) 
  (newline)
  (loop (+ 1 i)))
```

You could add an escape key check

```scheme
(when (escape-pressed?) (raise "Escape Key!"))
```

So we have :-

```scheme
(let loop ((i 1))
  (when (escape-pressed?) (raise "Escape Key!"))
  (display (number->string i)) 
  (newline)
  (loop (+ 1 i)))
```

This user side check is still useful if you decide to use the unmodified Chez Scheme DLLS.

 

 