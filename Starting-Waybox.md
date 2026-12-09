<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

Run `waybox` from a virtual terminal, or choose Waybox in a display manager. `waybox` is a session script: it reads your environment file, finds the configuration files, and starts the compositor, which then runs your autostart script.

Your files go in `~/.config/waybox/` (or `$XDG_CONFIG_HOME/waybox/`):

`rc.xml`  
Settings, key and mouse bindings, and rules for applications. See [Configuration](Configuration).

`menu.xml`  
The root menu. See [The root menu](The-root-menu).

`environment`  
A shell script sourced when the session starts. Export variables here so they reach Waybox and every program it starts.

`autostart`  
A shell script run when the session starts, for panels, wallpapers and other programs. It must be executable.

For each file you don’t have, Waybox uses the system default (usually in `/etc/xdg/waybox/`). To customize one, copy it to `~/.config/waybox/` and edit the copy.

The default `autostart` starts a dock, a panel, a notification daemon, a wallpaper and a polkit agent, the program that asks for your password when an application needs more privileges. Programs that install XDG autostart entries are started too, unless the entry is limited to another desktop.

To leave Waybox, press `Ctrl+Escape` (the `Exit` action).

---

[Contents](Home) · [Windows](Windows) →
