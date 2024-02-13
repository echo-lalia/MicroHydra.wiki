## Library overview

This program includes a few libraries that can help you quickly get a new app up and running. Your apps are free to import and utilize any libraries not listed here, but this is what comes with MicroHydra itself.

<br />

*For any developers using MicroPython but not MicroHydra, feel free to take the files from /lib/ and use them for your own purposes.*


***

<br /><br /><br />


### keyboard.py
This library makes it easy to get button inputs from the keyboard matrix on the Cardputer. To use it, you import it with:   
```from lib import keyboard```

Then, you can access the pressed keys like this:
```
kb = keyboard.KeyBoard() # init the object controlling our keyboard
pressed_keys = kb.get_pressed_keys() # return the currently pressed keys in a list
```   
And that's it! It even automatically applies the 'shift' and 'fn' keys for you, so it's very quick and easy to work with.   
Take a look at the keymaps at the top of lib/keyboard.py if you want to see all the possible key values. 

<br />

*One more note on the keyboard library; I named the key on the top of the device "GO" instead of "G0" because I thought it was cute. Now that people are actually using my library I'm feeling a little silly for this choice, as I worry it might confuse some developers. That said, I also don't want to change it because it would be a breaking change, and it doesn't really harm anyone otherwise. So, figure I'll just make a note here to help prevent confusion instead.*


***

<br /><br /><br />


### st7789py.py
This display driver comes from [here](https://github.com/russhughes/st7789py_mpy), and is the main LCD driver used by the launcher. The linked repository also has examples and utilities for converting images and fonts into python files, which can be read by the driver. 

<br />

**IMPORTANT NOTE:** The st7789py driver is not optimal for displaying moving graphics. It is written in MicroPython, for MicroPython, and has been chosen to make MicroHydra easy to use on any version on MicroPython. However, if you want to develop an app with high-quality moving graphics (for example, a game) you might be better off choosing a faster driver such as [s3lcd](https://github.com/russhughes/s3lcd), which is written in C specifically for the ESP32-S3, and is capable of much faster graphical updates. [Here](https://github.com/foopod/M5Stack-Cardputer---Display-Driver-Tests) is a comparison between the two for those who are curious.

<br />

In the context of MicroHydra on the Cardputer, you can use the driver like this:   
```
from lib import st7789py as st7789
from machine import Pin, SPI
```   

```
#define static vars for our display settings
display_width = const(240)
display_height = const(135)

#init driver for the graphics
spi = SPI(1, baudrate=40000000, sck=Pin(36), mosi=Pin(35), miso=None)

tft = st7789.ST7789(
spi,
display_height,
display_width,
reset=Pin(33, Pin.OUT),
cs=Pin(37, Pin.OUT),
dc=Pin(34, Pin.OUT),
backlight=Pin(38, Pin.OUT),
rotation=1,
color_order=st7789.BGR
)

#init display by blacking out the screen
tft.fill(st7789.color565(0,0,0))
```

And there are a bunch more methods in the ST7789 class that you can use for drawing text, images polygons, and for scrolling the display.   
Check out the st7789py.py for more details on all of its features.


***

<br /><br /><br />



### beeper.py
beeper.py is a work in progress module for playing simple UI beeps. 

I recently rewrote the entire thing to use square waves instead of sin waves for simplicity (not to mention a retro vibe that I'm personally a big fan of). The new version can play multiple tones together as a chord, and no longer experiences weird issues with static-y popping sounds. However, it does use a slightly different API, and will therefore **require any apps that used the old version to be updated for the new one.** (The old version will be placed in the misc folder for your reference and convenience).

The current version is causing some issues with memory-fragmentation, and it seems to be caused by the static dictionary used to translate notes to frequencies. Therefore, this module will probably need to undergo some further changes. I will be trying to avoid further changing the API when I make these changes. 



To use it: 

```
from lib import beeper
```   

```
#init the beeper!
beep = beeper.Beeper()

beep.play(
    notes=('C4',('D4','D4')), # a tuple of strings containing notes to play. a nested tuple can be used to play multiple notes together.
    time_ms=120, # how long to play each note
    volume=4) # an integer from 0-10 representing the volume of the playback. Default is 2, 0 is almost inaudible, 10 is loud.
```

<br /><br /><br />

