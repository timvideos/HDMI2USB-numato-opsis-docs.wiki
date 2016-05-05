```
git clone https://github.com/mithro/HDMI2USB-mode-switch.git
cd HDMI2USB-mode-switch
git checkout opsis-prod
./opsis-setup.sh
./opsis-update.sh 


wget https://raw.githubusercontent.com/timvideos/HDMI2USB-misoc-firmware/master/scripts/bootstrap.sh
chmod u+x bootstrap.sh    
LINX_PASSPHRASE=saferxilinxpassword ./bootstrap.sh
source HDMI2USB-misoc-firmware/scripts/setup-env.sh
cd ~/HDMI2USB-misoc-firmware
source scripts/setup-env.sh
export BOARD=opsis
make flash
```
