 
# Images and Textures 

These Sprites are tied to the hardware; ensure the image pane has been created; e.g. you can see it; when using these commands.

Sprites are the classic name of small images that can be moved around a screen.

A sprite is loaded from a file into a "memory bank" and later displayed at a position on the screen.

Transparency is critical to sprites; in this case the alpha channel is used; where 0.0 is transparent.

### Load a Sprite

The image file formats understood by the loader are JPEG and PNG files.

Loading a sprite from a file is straightforward.

```Scheme
(image-size 800 600) 
(load-sprites "images/A1.png" 10)	
(draw-sprite 10 100.0 100.0)
(show 1)	
```

Will load a sprite into sprite bank #10 and display the whole thing.

Using sprites to display small images is the normal way to work.

### Make a sprite

You can also make a sprite by drawing into one.

This allows you to create sprites from drawings or from other sprites loaded earlier.

```Scheme
(make-sprite 50 80 80 
	(lambda ()
		(pen-width 2.0)
		(fill-colour 
			(random 1.0)(random 1.0)(random 1.0) 0.8)
		(line-colour 
			(random 1.0)(random 1.0)(random 1.0) 0.4)
		(batch-fill-ellipse 40.0 40.0 38.0 38.0)
		(batch-draw-ellipse 40.0 40.0 38.0 38.0)))
```

Makes a sprite (#50 in the sprite bank) and uses "batch" commands to draw an ellipse into the sprite.

The lambda runs inside a single direct 2D draw operation; and the commands are redirected to draw onto the sprite.

### Draw Sprites

A sprite can be drawn by displaying it on the screen with draw-sprite.

Display the sprite we drew the ellipse onto

```Scheme
(image-size 800 600) 
(clear-image 0.0 0.0 0.0 1.0)
(draw-sprite 50 200.0 200.0)
(show 1)
```
Displaying the sprite; is now much more efficient than drawing the original ellipse was; meaning that it uses significantly less CPU time.

You can compare the appearance and performance of circles and circles-sprites in the scripts folder.

As mentioned sprites are linked to the graphics hardware and are transient.

They can only be created after an image pane has been created.

They are tied to that image pane; if the image pane (render target) is released these also become invalid; and need to be recreated/reloaded.

This is not typically a problem; but be aware of the behaviour if you close a graphics pane; and re-open it; these are gone.



### Drawing Sprites

Sprites may be drawn entirely (or partially drawn from a part of a "sprite sheet".)

```Scheme
 (image-size 800 600) 
 (draw-sprite 10 100.0 100.0)
 (show 1)
```

Will draw the full sprite in bank 10 on the screen at position 100.0,100.0

Direct2D can also rotate and scale a sprite for us.

```Scheme
(image-size 800 600) 
(draw-scaled-rotated-sprite 10 200.0 200.0 45.0 1.5)  
(show 1)
```

### Drawing from a sprite sheet

The render-sprite function displays a sprite "picked out" from a sprite sheet.

You do this by choosing which part of the sheet to draw; and where to draw it.

For this you need to provide the destination and the source rectangles.

```Scheme

(image-size 800 600) 
(clear-image 0.0 0.0 0.0 1.0)

(load-sprites "images/explosion.png" 12)
(show 1)


(define render-explosion
 (lambda (x y f)
	(render-sprite 
 	  12
 	  x y 100.0 100.0 
          (+ 0.0 (* 100.0 (mod f 10)))
	  (+ 0.0 (* (- f (mod f 10)) 10.0)) 
	  100.0 100.0 1.0)))

(for f from 0 to 80
	(render-explosion 100.0 100.0 f)
	(show 1))


```

A sprite sheet is a larger image; that contains many smaller images; typically but not required to be; in an consistent orderly arrangement.

Imagine that you have an explosion to animate; and each frame is a 100 by 100 image. 

You can place them in single explosions.png file; on grid of rows and columns.

Give a frame number; you calculate the source in the sprite sheet.

Typically you would not draw all frames as fast as possible as done here; the frame for each active explosion needs to be incremented in your step function it would take 80 steps to display this one.

If the destination size is different to the source size; the image is scaled up or down.

### Free Sprites

Sprites take up memory in their respective data banks.

You can let them all go with 

```Scheme
(free-sprites)
```

Or let one go; with 

```Scheme
(free-sprite 10)
```


### Keyboard 

You can read the keypresses made by "the player" in the image pane. 

Useful if you are writing a game.

The command is :-

```Scheme
(graphics-keys)
=> ((recent . 2703) (key . 0) (space . #f) (ctrl . #f) (down . #f) (up . #f) (right . #f) (left . #f))

```

Which returns an association list; the recent field is how long ago the key was pressed.

The other items are fairly self evident.

This can be used inside a step function; to control a game with the keyboard.


**Stand alone player**

Actually using a game in the image pane; is not an ideal user experience; although it is nice for writing a game.

Note that if you do find yourself writing an interesting animation or game; there is a single window 'player' app that runs most of these same commands and also includes sound playback.

https://github.com/alban-read/Scheme-Direct

So once completed; you could package and run your final script in a single player window; instead of this entire workspace.

 