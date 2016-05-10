```
git clone https://github.com/mithro/HDMI2USB-mode-switch.git
cd HDMI2USB-mode-switch
git checkout opsis-prod
./opsis-setup.sh
./opsis-update.sh 


wget -O- https://raw.githubusercontent.com/timvideos/HDMI2USB-misoc-firmware/master/scripts/bootstrap.sh | bash
cd ~/HDMI2USB-misoc-firmware
source scripts/setup-env.sh
export BOARD=opsis
make flash
```
