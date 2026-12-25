
rc-service lightdm stop 2>/dev/null

rc-update del lightdm default 2>/dev/null

rc-service sddm stop 2>/dev/null

rc-update del sddm default 2>/dev/null

setup-apkrepos -c -1

apk update

setup-xorg-base

apk add eudev dbus elogind polkit-elogind

setup-udev

rc-service dbus start

rc-update add dbus default

rc-service elogind start

rc-update add elogind default

apk add mesa-dri-gallium

apk add lxqt-desktop qterminal font-dejavu xinit

echo "exec startlxqt" > ~/.xinitrc

startx





