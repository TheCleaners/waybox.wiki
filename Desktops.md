<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

Waybox has four virtual desktops unless you set another number. Each window lives on one desktop, or on all of them.

`Ctrl+Alt+Left, Ctrl+Alt+Right`  
Go to the previous or next desktop.

`Shift+Alt+Left, Shift+Alt+Right`  
Take the active window to the previous or next desktop.

`Super+F1 … Super+F4`  
Go to a desktop directly.

Scrolling on the empty desktop also switches desktops.

`Alt+Tab` only switches between windows on the current desktop. Activating a window from a taskbar goes to its desktop. Panels that support the ext-workspace protocol, such as Waybar’s `ext/workspaces` module, show the desktops and switch on click.

After switching, the desktop’s name shows in the middle of the monitor for a moment. To name desktops, change their number, or change or turn off that popup (`<popupTime>`, in milliseconds; `0` turns it off), use `<desktops>` in `rc.xml`; an application rule can open a program on a given desktop.

---

← [Windows](Windows) · [Contents](Home) · [The root menu](The-root-menu) →
