# Server side (PizDaint)
* start the server on daint:
    * myusername@daint103:~ $ /usr/bin/vncserver
```
You will require a password to access your desktops.
Password: xxxxx
Verify: xxxxx
Would you like to enter a view-only password (y/n)? n

Warning: daint103:1 is taken because of /tmp/.X11-unix/X1
Warning: daint103:2 is taken because of /tmp/.X11-unix/X2

New 'X' desktop is daint103:3
Starting applications specified in /users/piccinal/.vnc/xstartup
Log file is /users/piccinal/.vnc/daint103:3.log
```

* => your vnc session is **daint103:3**  (:1 and :2 were already taken by other users), 
* => change the default window manager:
    * vim .vnc/xstartup
```
#!/bin/sh
icewm-session &
xterm -r -fs 16 -fa "Monospace" -fg black -bg white &
```
* and try to connect with the client now...




# Client side (you !)
## mac
* TightVNC Viewer => port install **tightvnc**
    * i am using version 1.3.10_1



## windows
* http://www.tightvnc.com/download.php



## linux
* debian/ubuntu: 
    * sudo apt-get install **xtightvncviewer**   # for instance...