# Methods

Setup the Enlight connection

`setupEnlight(String IPaddress, int port);`

Choose a lamp

`getPB(int lampID);`

`getHue(int lampID);`

`getCove(int lampID);`


Methods available per lamp (e.g. `getPB(0).setOn(boolean state);`)

Turn the lamp on or off (true - false): `setOn(boolean state);`

Set the brightness (0-255): `setBrightness(int brightness);`

Set the brightness (0-255) and fadetime (0-10000 ms):`setBrightness(int brightness, int fadeTime);`

Set the dimlevel (0-65525): `setDimLevel(int dimLevel);` Basically this is the same as setBrightness(), but with more detailed control.

Set the dimlevel (0-65535) and fadetime (0-10000 ms):`setDimLevel(int dimLevel, int fadeTime);`

Set the color temperature (2000-8000): `setCT(int ct);`

Set the color temperature (2000-8000) and color fadetime (0-10000 ms):`setCT(int ct, int fadeTime);`

Set the color (0-255, 0-255, 0-255):`setRGB(int red, int green, int blue);` **RGB color are not calibrated in PB, so expect weird colours from the lamps!**

Set the color (0-255, 0-255, 0-255) and color fadetime (0-10000 ms):`setRGB(int red, int green, int blue, int fadeTime);`