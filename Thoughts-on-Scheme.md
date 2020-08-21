### Thoughts on Scheme on Windows

Scheme is based on some profoundly simple truths; and it is completely true to itself.

Loops are implemented using recursion; and tail recursion becomes a jump instruction; optimising the overhead away.

Chez Scheme by itself is a language and runtime; an interpreter a compiler and a memory manager; with a lot of terminal like i/o features.
 
I prefer a workspace like tiled user interface to a terminal; I am a minimalist I do not want a giant IDE that takes minutes to start up; I like immediate interactivity.  

So this project implements a minimal tiled workspace that provides text; html and image panes; that Scheme can use for its human interface.

### Graphics

The image pane can be used for many purposes; a great way to test it; is to write some small games and animations; which are also of course fun to write.

In practical terms then; is Scheme suitable for say; writing a game of moon-bugs.

First you need to consider that you will be using operating system functions; the foreign function interface in Chez Scheme is good and efficient at doing that.

To get at the 2D acceleration in Windows 10; you need to access some functions in libraries that are written in C and that may even be those strange COM objects.

You could argue that the game is at least half written in C and directed only by Scheme.
That is true of all user space applications that make proper use of an operating system and its libraries; or as is often the case now; make use of an entire web browser you download to run them.

Letting the C compiler take care of the library interfaces and exporting simple C functions to Scheme seems to work just fine.

## Is Scheme a good language choice for writing a 2D game?

I think it is; consider that many 2D games just naturally use lists; lists are a natural way to present objects in a game that need to be animated. Scheme is all about lists; the lists in Scheme are fast and powerful.

People are often disparaging about lists; really these are a way to store data in a freely structured way; lists allow the manipulation of data without using lots and lots of trivial names for every single part of every variable in a game; as you get with object oriented design.

By freely structured I mean the user can choose how to arrange data; and how to structure it; a list is not constrained to only store one kind of variable for example and it can be arranged in a huge variety of ways.

There are no higher level types - other than in the programmers mind.

You could say that types are defined informally by the functions that are applied to them.

A list of aliens is only a list of aliens; because aliens (also a list) are what are being added to it; aliens are what are displayed when traversing the list with the draw-aliens function; and so on.

The efficiency of lists can be questioned; do they cache well and so on; at a low level lists are just about the navigation of structures by pointers; structures in a list can be nested so that searches are efficient.

If you are going to display all the missiles in a game; traversing the entire missile list to do so; is sensible, since all missiles need to be displayed anyway. 

Scheme is entirely constructed from functions; yet it is neither a functional language nor in this context a safe language.

Even though there are no pointers; when a program is using a list it must follow the specific structure of the list; or errors will occur.

Values absolutely can be null; indeed that is normal; a list after all can be empty; it is not a strange concept.

Values are not immutable; values that have been defined may be changed using set! and even the structure of lists can be modified destructively.

Yet it is quite normal not to do that; and to create new instances of a list rather than mutating it.

Normally errors are caught quite well; and trapped by the language safely.

However in the environment of a game; without all the safety handlers and debugger present; an error can be very fatal to the application; so it is not as safe as it normally would be. 

This is because we do not want to set up all the error handling mechanisms 60 times a second; we just call a bare function in a timer thread as fast as we can.

This is very apparent; in that single stepping the game loop; is almost always safe; you will see the error messages and can fix them.

If you run the same error prone function in the timer; the application will typically crash; mainly because it tries to report an error to no-where.

There may be room to improve this behaviour.


































