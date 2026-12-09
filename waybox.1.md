<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

# NAME

waybox - an Openbox-style Wayland compositor

# SYNOPSIS

**waybox** \[*options*...\]

# DESCRIPTION

Waybox is a Wayland compositor modelled on Openbox. It reads Openbox's configuration formats (**rc.xml**, **menu.xml** and themes) and leaves panels, wallpapers, launchers and other desktop functions to separate programs.

The **waybox** command is the session script: it loads the session environment, picks the configuration files, and starts the compositor with the autostart scripts as its startup command (see **SESSION**). Start it from a virtual terminal, or choose Waybox in a display manager.

# OPTIONS

**-h**, **--help**

> Show a summary of the options and exit.

**-V**, **--version**

> Show the version and exit.

**-v**, **--debug**

> Log informational messages to standard error, not only errors.

**-s**, **--startup** *command*

> Run *command* with *sh -c* once the compositor is running. The session script uses this to run the autostart scripts.

**--config-file** *file*

> Read *file* instead of the usual **rc.xml**.

**--sm-disable**

> Accepted for compatibility with Openbox; has no effect.

# SESSION

The session script does the following, in order:

1.  Sources the first **environment** file found, so the variables it exports reach Waybox and every program it starts.

2.  Picks the first **rc.xml** and **menu.xml** found and exports their paths as **WB_RC_XML** and **WB_MENU_XML**.

3.  Starts a D-Bus session bus with **dbus-launch** if none is running.

4.  Starts the compositor, which runs the first **autostart** script found and then the XDG autostart entries.

Each file is looked up in *\$XDG_CONFIG_HOME/waybox/* (normally *~/.config/waybox/*), then in the system configuration directory (usually */etc/xdg/waybox/*). If neither has one, Openbox's files are used, with a warning.

The default **autostart** starts a dock, a panel, a notification daemon, a wallpaper, a polkit authentication agent and, where GeoClue is installed, **waybox-location-agent** (it asks before an app learns where you are), and passes **WAYLAND_DISPLAY**, **DISPLAY**, **XDG_CURRENT_DESKTOP** and **XDG_SESSION_TYPE** to the D-Bus activation environment. XDG autostart entries are started for the **Waybox** desktop only; entries limited to other desktops (*OnlyShowIn*) are skipped. An entry's *Exec* line is run by *sh -c* (its field codes, such as *%u*, removed), as many entries expect: quotes, variables and *;* in it are the shell's, so an entry in *~/.config/autostart* runs what it says, as you.

# SIGNALS

**SIGINT**, **SIGTERM**

> Exit.

**SIGUSR1**, **SIGUSR2**

> Reload **rc.xml**, **menu.xml** and the theme, and restyle open windows. The **Reconfigure** action does the same.

# ENVIRONMENT

**WB_RC_XML**, **WB_MENU_XML**

> The configuration and menu files to read. **--config-file** takes precedence over **WB_RC_XML**.

**WB_ICON_THEME**

> The icon theme for menus, titlebars and the window switcher, over rc.xml's **\<theme\>\<icons\>**; mostly for tests.

**XCURSOR_THEME**, **XCURSOR_SIZE**

> The cursor theme and size.

**XDG_CONFIG_HOME**, **XDG_DATA_HOME**, **XDG_DATA_DIRS**

> Where configuration files, themes and icons are looked up.

**WAYBOX_STALL_MS**, **WAYBOX_STALL_WATCH**

> For finding what makes Waybox stutter. Timed pieces of work (frames, Reconfigure, theme and icon loading, menus, the window switcher) that take at least **WAYBOX_STALL_MS** milliseconds (default 8) are logged as *wb-stall NAME MS*. With **WAYBOX_STALL_WATCH=1**, Waybox also notices whenever its event loop was blocked, whatever blocked it, at the cost of waking 20 times a second. **waybox-msg get_stalls** shows counts and times per name.

**WLR_RENDERER**

> The renderer: **vulkan**, **gles2** or **pixman**. On real displays Waybox uses **vulkan**, falling back to **gles2** when Vulkan is unavailable; nested and headless sessions use wlroots' usual choice. Color management (programs describing their color spaces, such as video players and image editors) and HDR need **vulkan**.

**WLR_DRM_DEVICES**

> Which GPUs to use, colon-separated (e.g. */dev/dri/card0:/dev/dri/card1*). The desktop is drawn on the first. Waybox is built on wlroots, and wlroots' other variables apply as well.

Waybox sets **WAYLAND_DISPLAY** for the programs it starts, and **DISPLAY** when Xwayland is enabled (see [**waybox**(5)](waybox.5)).

# FILES

*~/.config/waybox/rc.xml*

> Configuration; see [**waybox**(5)](waybox.5).

*~/.config/waybox/menu.xml*

> The root menu; see [**waybox**(5)](waybox.5).

*~/.config/waybox/environment*

> A shell script sourced at session start.

*~/.config/waybox/autostart*

> A shell script run when the session starts (it must be executable).

*/etc/xdg/waybox/*

> The system defaults for all of the above (under the installation's configuration directory).

# SEE ALSO

[**waybox**(5)](waybox.5), **openbox**(1), **swaylock**(1), **kanshi**(1)
