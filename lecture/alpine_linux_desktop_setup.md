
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

**enable light click commands**

grep -i -E "touchpad|synaptics|alps|elan|psmouse" /var/log/Xorg.0.log

apk add evtest

evtest

apk add libinput-tools xinput

xinput list

xinput list-props <ID>

*Install xinput and libinput-tools:*

apk add xinput libinput-tools

xinput list

*Enable Tap-to-Click (replace <ID> with your touchpad's number (for example id = 10)):*

xinput set-prop <ID> "libinput Tapping Enabled" 1

printf 'xinput set-prop <ID> "libinput Tapping Enabled" 1\nexec startlxqt\n' > /root/.xinitrc

*verification run:*

cat /root/.xinitrc

*the output needs to match the two last lines*

*installing azerty keyboard as the default keyboard is quarty*

apk add setxkbmap

setxkbmap fr

printf 'setxkbmap fr &\nxinput set-prop "SynPS/2 Synaptics TouchPad" "libinput Tapping Enabled" 1\nexec startlxqt\n' > /root/.xinitrc






