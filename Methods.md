# Setup 
Setup the Enlight connection

`setupEnlight(String IPaddress, int port);`

Lightlab: IP=*"192.168.1.63"* and PORT=*11000*

Mujiplayer space: IP=*"192.168.1.102"* and PORT=*12000*

# Lamp selection
Choose a lamp

`getPB(int lampID);`

`getHue(int lampID);`

`getCove(int lampID);`


# Lamp methods
*Methods available per lamp (e.g. `getPB(0).setOn(boolean state);`)*

## On/off
Turn the lamp on or off (true - false)

`setOn(boolean state);`

## Brightness
Set the brightness (0-255)

`setBrightness(int brightness);`

Set the brightness (0-255) and fadetime (0-10000 ms)

`setBrightness(int brightness, int fadeTime);`


## Dimlevel
*dimlevel is basically this is the same as brightness, but with more detailed control (0-65535 instead of 0-255).*

Set the dimlevel (0-65525)

`setDimLevel(int dimLevel);` 

Set the dimlevel (0-65535) and fadetime (0-10000 ms)

`setDimLevel(int dimLevel, int fadeTime);`

## Color temperature
*Set the color temperature of the luminaires in Kelvin. The range differs per lamp type:*
* PB:	1000 – 10000 K
* mPB:	2700 – 10000 K
* Hue:	2200 –  6500 K

Set the color temperature (2000K-8000K)

`setCT(int ct);`

Set the color temperature (2000K-8000K) and color fadetime (0-10000 ms)

`setCT(int ct, int fadeTime);`

## RGB color
*RGB color are not calibrated in PB, so expect weird colours from the lamps!*

Set the color (0-255, 0-255, 0-255)

`setRGB(int red, int green, int blue);`

Set the color (0-255, 0-255, 0-255) and color fadetime (0-10000 ms)

`setRGB(int red, int green, int blue, int fadeTime);`