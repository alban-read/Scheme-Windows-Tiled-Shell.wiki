 [Index](welcome.html)  

# Browser pane

This pane is used for documentation and help files.

Do not ever use the documentation view as a browser.

This pane can contain code snippets like this

```Scheme

(define factorial
  (lambda (n)
 	(cond ((< n 0) #f)
          ((<= n 1) 1)
          (else (* n (factorial (- n 1)))))))

(factorial 10)

```

You can select and evaluate code using shift-return from inside the applications documentation pane.

This pane can be useful for many things; such as displaying a help file; interacting with the programming scheme online book; or displaying some reports.  

This view is intended for documentation; although it could also be adapted into an entire user interface.

The modern WebView2 is used; which is wonderful; except you currently need the very latest software to run it.

**Just for information:**

There is a communications channel between the web view and this application.
The script startup.js is loaded into every document that loads.

This script provides the shift return execution function; which sends an ::eval:: message to Scheme; allowing examples from the documentation to be run interactively.

The key point is that this application 

*trusts the embedded web-view to send it messages from this wiki that can ask it to evaluate anything*

It is not wise to use the documentation view as a browser; without doing something more sophisticated with allow lists.

You do need to be on the Edge Beta channel for this app; for the time being; I assume that when the webview is mature; this will not be necessary; note that the edge beta channel is the safer of the early release channels.


