<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

Right-click the empty desktop to open the root menu, defined in `menu.xml`. It can have submenus, separators and icons, and you can navigate it with the keyboard.

The default menu starts with the installed programs, by category, read from their `.desktop` files:

    <menu id="applications" label="Applications" type="applications"/>

A pipe menu is a submenu whose contents a program writes when you open it, in Openbox’s `<openbox_pipe_menu>` format. For example:

    <menu id="places" label="Places" execute="~/.config/waybox/places.sh"/>

To use a launcher such as rofi instead of the built-in menu, set `<waybox><menu source="rofi -show drun"/></waybox>` in `rc.xml`.

---

← [Desktops](Desktops) · [Contents](Home) · [Configuration](Configuration) →
