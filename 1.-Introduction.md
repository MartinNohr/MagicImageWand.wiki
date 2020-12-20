# History
This design was inspired but not copied from the PixelStick commercial product. I have not owned, used or even touched an official PixelStick, I haven’t even read their manual. I did briefly look at the marketing material on their website to get an idea of how it worked. I was also inspired by the light wand developed by photographer Michael Ross. I started out building one of these. It used the Mega2560 Arduino and a 2-line display with some buttons. I started adding features and quickly ran out of memory. I also wanted to support a second 1-meter LED strip. At this point I decided to do a total rewrite and use the newer much faster esp32 modules. This let the feature list grow and the additionally the strip display speed was increased dramatically.

# Using with Your Camera
Put your camera on a tripod and set it for a long enough time exposure so the shutter is open for the time it takes to display the image. Stand at your chosen starting position and open the camera shutter. Press the Magic Image Wand start button and walk from left to right (or right to left if if you prefer, it is adjustable from the menus). Walk smoothly or erratically and hold the wand in the same position or wave it around. Use your creativity and see what kinds of images you can create.

# Description
The Magic Image Wand consists of the following major parts. The parts are all connected together into a single unit. The optional second LED strip is easily removed so the system fits into a smaller space.
1. LED strip. This is an aluminum extrusion with 144 LEDs and a diffuser cover. The LEDs are available with an adhesive backing that is used to stick the strip inside the extrusion.
1. Fixed Handle. The rotary control button is on the handle which is used to hold the Image Painter. The button is under your thumb and can be pushed and rotated.
1. Rotating Handle. This is useful when two LED strips are attached. It allows the user to spin the light stick.
1. Control Unit. This box holds the ESP32 computer that runs the LED strips and reads the rotary button switch.
1. TFT Display. The ESP32 module used includes a small TFT display that is used to show the file selections. It is also used to show menus so that the various settings can be changed.
1. USB Battery. This is the rechargeable battery that runs the control unit and the LED strips.
1. Roller Encoder Wheel. This wheel is used to control the display speed while rolling on the ground. It will allow for very exact image timing. The good news is the software supports it, the bad news is that the hardware mount for the wheel has not been designed yet.

# 144 or 288 pixels
The Magic Image Wand uses one or two WS3812B pixel strips that have 144 pixels per meter. In actuality each meter strip is made from two 72 pixel strips. This results in a slight gap in the middle that can be seen in some images. When the second strip is installed the power wires make it difficult to get the pixels really close. This also results in a dark gap in the middle of the two strips that can be seen with some images.

# Limitations
At full brightness each strip uses 43 Watts when all the LEDs are lit. Since the USB battery can only supply 35 Watts it is obvious that the display cannot be used at full brightness. However, some images do not have all of the LEDs lit at the same time so the brightness can sometimes be set to full power. For example, if the strip never has more than half of the LEDs on then the power consumption is only 21 Watts. This will work. In practice however I have found that due to the long night exposures it is seldom necessary to go brighter than about ¼ power.

# Examples
Here are a few example photos created with the Magic Image Wand. People more creative than me will create much more interesting images. I’m including these just to illustrate a few simple examples. You can also go search the web for PixelStick images to get more inspiration.

[insert images]
