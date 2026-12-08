## Arch Install Scripts Changelog
- Created: 4/14/26
- Last updated: 12/8/26 ~~5/31/26~~

### Dec 2026
- Added Eye of GNOME (eog) to Cinnamon install

### May 2026
- Added Gnome Screenshot (gnome-screenshot) to Cinnamon install
- Added script to install Arc GTK Theme, Mint Themes, and LightDM Display Manager at the same time
- Added File Roller extension (nemo-fileroller) to Cinnamon install

### Apr 2026
- Added onscreen keyboard (onboard) to Cinnamon install
- Added Bluetooth install (bluez, bluez-utils, bluez-deprecated-tools)
- Added LightDM Settings Manager install script
- Now you don't have edit etc/lightdm.lightdm.conf to use Slick Greeter


### Mar 2026
- Now asks if you want to mount other partitions before generating fstab
- Added scripts to optionally install Arc GTK Theme, Mint Themes, and Samba after install 
- There is now a reminder to give sudo privileges after user creation
- Bluetooth (blueman), touch gestures (touchegg), and xdg-user-dirs have now been added to the Cinnamon install
- Added os-prober to GRUB install
- Fixed bug in which "Would you like to install other apps?" read multiple arguments as only one

### Feb 2026
- Now, you can choose to install either linux or linux-lts kernels
- Desktop environment install is more readable and user friendly
- Improved GRUB install: now asks if you want to edit /etc/default/grub directly after install and opens the file
- Replaced neofetch with fastfetch, as neofetch is no longer in the Arch repos
- Locale generation, hostname creation, and root password creation are now in the same script as user creation