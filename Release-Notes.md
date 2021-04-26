
## Release Notes

April 2021

- Minor corrections on the C side
- Update to latest Chez.
- Added notes on building Chez.

September 2020 

- Added Edit menu since this is expected in Windows apps.
- Added Scheme Menu for executing and interrupting scheme from the menu bar.
- Added file load/save behaviour to reduce the need for a separate editor when editing small scripts.
- Added a minimal file menu; that can open a file from the scripts folder; create a new file; save a file and so on.
- Improved escape key handling; and adapted periodic gc.

August 2020 minimal Direct2D "Leading Edge" edition.

- Dumped the offline documentation; using this Wiki.
  - if the internet fails; our civilisation ended; good luck; read the source.
- [optionally] Improved safety of functions called by the timer.
- Added gradient fill functions for rectangles and ellipses.
- Changed syntax colouring scheme to be more restrained.
- Check for several common code fonts and use them if they are available.
- Improved keyboard handling and control over keyboard handling.
- Added a display list; and render mode 2; that uses the display list to batch graphics commands.
- Added new standard arrangements for the tile layouts.
- Added commands to draw into a sprite.
- Added draw-batch and batch versions of the drawing commands.
- Improved handling of escape key; putting safety above FPS.
- Added sound support.
- This version has been updated with the latest Win32++ library; and targets Windows 10 only.
- This version use the Windows 10 Edge/Chromium Web View 2
  - This does require you to have an very up to date version of Windows and Edge.
- This version uses Direct2D for hardware (GPU) accelerated graphics.
- Enhanced the graphics image pane.
- Added timers for animations.
- Tidied up a bit.
- Ripped out reams of library code; including a giant DLL glue library full of things only I am interested in.
- Redirected more functions that expect a terminal (tracing, timing, statistics.)
- Use one persistent scheme thread and a queue; instead of re-creating the thread.
- Added escape key termination DLL side.

Latest version of Cisco Chez Scheme is 9.5.3

- This app has been tested and built on Windows 10 versions *from the future*.
- Using computer languages from the past.


## Requirements

A 64 bit PC with a graphics card or reasonable integrated graphics.

Windows 10 latest version

The new Webview2 (evergreen installer is best.)
[get webview](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

Internet access (for documentation.)



