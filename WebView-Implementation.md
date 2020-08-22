### WebView

Using the WebView for Documentation is the goal in this application; it is nice that examples can be executed; it makes the documentation a little more interactive.

### Implementation notes.

Previous versions of this App used the embedded Internet Explorer web view.

This versions uses the Chromium based Edge WebView2.

The Documentation Pane; is based on the new Edge browser built into modern versions of Windows 10.

The WebView is still very new; it requires the beta of Edge to be installed.  Hopefully in the next couple of years; all Windows 10 users will use a version of Edge that works without installing anything additional, that being in my mind the entire point of using operating system features.

### Interface between the view and Scheme.

There is a communications channel between the app and the Web View

Messages are posted from the browser to the application; and from the application to the browser. 
The application enables JavaScript and Scheme to message each other.

Every time a new page is loaded some JavaScript is injected into the WebView by the app.

```JavaScript
 // injected when documents load; provide scheme execution of selected text.
function evaluate_selected_expression() {
	var text = window.getSelection().toString();
	text = text.replace(/[\u{0080}-\u{FFFF}]/gu, "");
	window.chrome.webview.postMessage('::eval:' + text);
}
window.addEventListener('keydown', function (event) {
	if(event.code == 'Enter' && (event.shiftKey)) {
	evaluate_selected_expression();
	}
});

window.chrome.webview.addEventListener('message', event => handle_events(event.data));
 function handle_events(data) {
	 console.log(data);
 }
 window.chrome.webview.postMessage('::api:1' + "Scheme<->Webview Script loaded\n");
 
```

The Application watches the communications channel; and will evaluate Scheme at the request of the browser side script.

Also the application will call an API function in scheme; with a text parameter.

From the Scheme side; we can post a message to a handler running in the browser, which can be programmed using the browser side script to perform any functions necessary. e.g. by adding logic in handleevents.

```Scheme
	  
(define web-message 
  (lambda (msg)
    ((foreign-procedure "post_message_to_webview" (string) ptr) msg )))
	
(define api-call-undefined
  (lambda (n s1 )
    (string-append
      "!ERR:api call #"
      (number->string n)
      " is undefined.")))

(define api-call-echo
  (lambda (n s1)
    (string-append (number->string n) ":" s1 )))

(define api-calls (make-vector 64))
(define api-call-limit (vector-length api-calls))
(vector-fill! api-calls api-call-undefined)

(define api-call-write-transcript
  (lambda (n s1 ) (transcript0 s1) "Ok"))
  
(vector-set! api-calls 1 api-call-write-transcript)

(define api-call
  (lambda (n s1 )
    (if (< n api-call-limit)
        (let ([f (vector-ref api-calls n)])
          (if (procedure? f) (apply f (list n s1 )))))))
```
This is a text interface; that can send text messages from scheme to the browser and from the browser to scheme.

It is enough to create apps where the user interface is browser based; but where the "server" is really a set of scheme functions responding to browser calls; no actual server is needed.

With sufficient effort the tiled workspace idea can be re-implemented entirely in the web view; using web based text editors and the browser canvas instead of the applications text views and direct 2D image pane.

I would just add that in experiments I have found early version of this communications channel to be slower than just running a small web service; which is of course possible; but it also becomes very ordinary; at that point you may as well just embed scheme into a small headless web server; which is quite straightforward to do and beyond the scope of this application.

This has not been extensively tested in this app; and may need tuning for reliability and performance.







