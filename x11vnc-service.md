http://www.lueckdatasystems.com/Successfully_running_x11vnc_as_a_Systemd_Service_in_Xubuntu_16.04_Xenial-Xerus

Setup service for Kali:

[Unit]
Description=VNC Server for X11
Requires=display-manager.service
After=display-manager.service
BindsTo=display-manager.service
PartOf=display-manager.service

[Service]
Type=simple
ExecStart=/usr/bin/x11vnc -xkb -reopen -auth /run/user/131/gdm/Xauthority -rfbauth /etc/x11vnc.pass -rfbport 5900 -forever -scale 1920x1080

[Install]
WantedBy=multi-user.target

#Note: must run "ps -aux | grep gdm" to determine -auth run location.  Will be different for each flavor of linux(gdm, kdm, etc).