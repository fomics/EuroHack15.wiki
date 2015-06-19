# Server side (ela)
* start the server on ela:
    * myusername@ela2:~ $ /usr/bin/vncserver
```
You will require a password to access your desktops.
Password: xxxxx
Verify: xxxxx
Would you like to enter a view-only password (y/n)? n

Warning: ela2:1 is taken because of /tmp/.X11-unix/X1
Remove this file if there is no X server ela2:1

New 'X' desktop is ela2:2
Creating default startup script /users/piccinal/.vnc/xstartup
Starting applications specified in /users/piccinal/.vnc/xstartup
Log file is /users/piccinal/.vnc/ela2:2.log
```

* => your vnc session is **ela2.login.cscs.ch:2**  (ela2:1 was already taken by another user), let's connect with the client now...


# Client side (you !)
## windows
* http://www.tightvnc.com/download.php

## mac
* TightVNC Viewer => port install **tightvnc**
    * i am using version 1.3.10_1

## linux
* debian/ubuntu: 
    * sudo apt-get install **xtightvncviewer**   # for instance...
