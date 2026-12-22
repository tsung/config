備份 GNOME Commander 設定

* dconf dump /org/gnome/gnome-commander/ > gcmd-settings.ini

從備份檔還原

* dconf load /org/gnome/gnome-commander/ < gcmd-settings.ini

* View: gedit → gvim
* Diff: meld → gvimdiff
