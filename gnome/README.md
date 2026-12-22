### Terminator config

* terminator config path: ~/.config/terminator/config

### GNOME-Commander config backup and recovery

Backup GNOME Commander config

* dconf dump /org/gnome/gnome-commander/ > gcmd-settings.ini

Reovery GNOME Commander config

* dconf load /org/gnome/gnome-commander/ < gcmd-settings.ini
