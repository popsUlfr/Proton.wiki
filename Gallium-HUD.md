![](https://user-images.githubusercontent.com/1030423/50558762-16c26100-0cf1-11e9-9bfa-67eee9c7eacc.gif)

_(Source: https://manerosss.wordpress.com/2017/07/13/howto-gallium-hud/)_


***

Gallium exposes a Heads-Up Display that you can use to monitor cpu and gpu load.

For instance launching a game with
```
GALLIUM_HUD="GPU-load,cpu,fps" PROTON_USE_GALLIUM_NINE=1 %command%
```

would give the following overlay : 

![](https://user-images.githubusercontent.com/1030423/50558897-f5ae4000-0cf1-11e9-9e53-f8f2ea3cbbbf.jpeg)

Check out the references for more information.

## References

- https://wiki.ixit.cz/d3d9
- https://wiki.archlinux.org/index.php/ATI#Gallium_Heads-Up_Display
- https://lists.freedesktop.org/archives/mesa-dev/2013-March/036586.html
- https://kparal.wordpress.com/2014/03/03/fraps-like-fps-overlay-for-linux/
- https://manerosss.wordpress.com/2017/07/13/howto-gallium-hud/