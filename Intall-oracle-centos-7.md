yum install xorg-x11-xauth
yum install xorg-x11-apps
yum install xdpyinfo.
  
vim /etc/ssh/sshd_config as root.
The following lines need to be uncommented:
X11Forwarding yes
X11DisplayOffset 10 
X11UseLocalhost yes