#### Adding Anime Interface to startup can be little bit tricky because of unusual implementation of storing telegram API auth key.

To make add Anime Interface run as startup
Here i'm using lubuntu and lxterminal as example

* Make `aiface.desktop` in `/etc/xdg/autostart`
```
[Desktop Entry]

Type=Application

Exec=lxterminal -e /bin/bash -c "cd /your/path/to/AnimeInterface/build && ./moduleTele"
```
* Then reboot your system
* You'll be asked for phone number for telegram authentication and authentication key
* Then exit lxterminal and change `/etc/xdg/autostart/aiface.desktop` to
```
[Desktop Entry]

Type=Application

Exec=/bin/bash -c "cd /your/path/to/AnimeInterface/build && ./moduleLauncher"
```

#### Or simply just disable `moduleTele` in source code!