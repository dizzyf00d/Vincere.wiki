Right-click Counter-Strike: Global Offensive in your Steam Library and click Properties. In the window that appears, under Launch Options, remove anything that’s in there and paste:
```
-novid -nojoy -nosteamcontroller -forcenovsync -nohltv -windowed -noborder
``` 
into the box.  

### Why these Launch Options?
* **novid**: Disables Valve startup logo, saves time.
* **nojoy**: Stops Joystick system from starting up, faster startup and less memory usage.
* **nosteamcontroller**: Disables Steam controller system, faster startup, less memory usage and fewer input conflicts.
* **forcenovsync**: disables VSync which often causes more problems than it solves.
* **nohltv**: Disables SourceTV hosting, less resource usage.
* **windowed**: Helps with tabbing in and out of the game.
* **noborder**: Removes the border from the window.