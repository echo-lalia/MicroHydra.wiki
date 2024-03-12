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
``` Python
kb = keyboard.KeyBoard() # init the object controlling our keyboard

# return a list of keys that are newly pressed (not keys that were already pressed)
keys = kb.get_new_keys()

# if you would also like to check for a specific key being held (for example, checking for key combinations), 
# you can do something like this:
if "CTL" in kb.key_state:
    print("Control!")
```   

If you'd like to process key presses manually, you can also just use something like this:
``` Python
# get a list of keys that are currently pressed down
pressed_keys = kb.get_pressed_keys()
```

And that's it! It even automatically applies the 'shift' and 'fn' keys for you, so it's very quick and easy to work with.   
Take a look at the keymaps at the top of lib/keyboard.py if you want to see all the possible key values. 

<br />

<br />

*One more note on the keyboard library; I named the key on the top of the device "GO" instead of "G0" because I thought it was cute. Now that people are actually using my library I'm feeling a little silly for this choice, as I worry it might confuse some developers. That said, I also don't want to change it because it would be a breaking change, and it doesn't really harm anyone otherwise. So, figure I'll just make a note here to help prevent confusion instead.*


***

<br /><br /><br />


### st7789fbuf.py
This is a fork of st7789py.py *(more on that below)*, which was made to speed up graphics, and make updates to the display looks smoother. 

This driver works by utilizing the inbuilt MicroPython FrameBuffer class. The framebuffer library is very fast, and this driver is capable of much faster, smoother graphics than the other version. However, it also uses more memory, because a framebuffer for the entire display must be allocated to use it. 

This module is working well as far as I can tell, but it's still a work-in-progress, and likely has some issues that will pop up. Documentation for this module is also incomplete at the moment, however, for the most part it works the same as st7789py. Feel free to browse through the .py file itself and take a look at what the driver can do.

Here's a quick example of it's usage:

``` Python
from lib import st7789fbuf
from machine import Pin, SPI
from font import vga2_16x32 as font

tft = st7789fbuf.ST7789(
    SPI(1, baudrate=40000000, sck=Pin(36), mosi=Pin(35), miso=None),
    135,
    240,
    reset=Pin(33, Pin.OUT),
    cs=Pin(37, Pin.OUT),
    dc=Pin(34, Pin.OUT),
    backlight=Pin(38, Pin.OUT),
    rotation=1,
    color_order=st7789fbuf.BGR
    )

# blackout display
tft.fill(0)

# text method now uses built-in font. It's very fast but also small. 
tft.text('Hello world!', 72,40,65535)

# bitmap fonts can still  be used like this:
tft.bitmap_text(font, "Hello WORLD!", 24,80, 65535)

# show method writes the framebuffer to the display.
tft.show()
```



***

<br /><br /><br />


### st7789py.py
This display driver comes from [here](https://github.com/russhughes/st7789py_mpy), and is the main LCD driver used by the launcher. The linked repository also has examples and utilities for converting images and fonts into python files, which can be read by the driver. 

<br />

The st7789py driver is easy to use and contains some useful tools such as hardware scrolling. This driver does not use a framebuffer, and instead writes all changes directly to the display. It is fairly slow, but it uses relatively low memory, and has some handy tricks that can be used for smooth looking graphics. This is the driver used by the main launcher. 

<br />

In the context of MicroHydra on the Cardputer, you can use the driver like this:   
``` Python
from lib import st7789py as st7789
from machine import Pin, SPI
```   

``` Python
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

I recently rewrote the entire thing to use square waves instead of sin waves for simplicity (not to mention a retro vibe that I'm personally a big fan of). The new version can play multiple tones together as a chord, and no longer experiences weird issues with static-y popping sounds. However, it does use a slightly different API, and will therefore **require any apps that used the old version to be updated for the new one.** (The old version is in the misc folder for your reference and convenience).

The current version is causing some issues with memory-fragmentation, and it seems to be caused by the static dictionary used to translate notes to frequencies. And while it does seem to be fairly fast, this version is "blocking", and so it's not perfectly suitable for every situation. Therefore, this module will probably need to undergo some further changes. I will be trying to avoid further changing the API when I make these changes. 



To use it: 

``` Python
from lib import beeper
```   

``` Python
#init the beeper!
beep = beeper.Beeper()

beep.play(
    notes=('C4',('D4','D4')), # a tuple of strings containing notes to play. a nested tuple can be used to play multiple notes together.
    time_ms=120, # how long to play each note
    volume=4) # an integer from 0-10 representing the volume of the playback. Default is 2, 0 is almost inaudible, 10 is loud.
```

<br /><br /><br />

