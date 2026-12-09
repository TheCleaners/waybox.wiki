<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

`rc.xml` uses Openbox’s format, and an Openbox `rc.xml` works as it is: Waybox applies the settings it supports and ignores the rest. Settings only Waybox has go in a `<waybox>` block, which Openbox ignores. The shipped `rc.xml` is commented throughout, and the [`waybox(5)`](waybox.5) manual page lists every setting and action.

To apply changes, run the `Reconfigure` action (`Super+C`) or send `SIGUSR2` to Waybox. You can also edit settings with `wbconf`, a graphical tool in the style of obconf.

If `rc.xml` has an XML error, such as a missing quote or an unescaped ‘`&`’ (write ‘`&amp;`’), Waybox doesn’t read any of it: it reports the line in a notification and keeps the settings it has, or starts with the default configuration. `xmllint --noout rc.xml` finds such errors before you reconfigure.

## Key bindings

A key binding runs one or more actions:

    <keyboard>
      <keybind key="W-Return">
        <action name="Execute"><execute>foot</execute></action>
      </keybind>
    </keyboard>

Modifiers are `A` (Alt), `C` (Ctrl), `S` (Shift), `W` (Super), joined to the key with ‘`-`’. A `<keybind>` inside another is a key chain: press the first key, then the second.

## Application rules

Rules set how particular programs open, matched by app ID (the `WM_CLASS` class for X11 programs) or title:

    <applications>
      <application class="firefox">
        <desktop>2</desktop>
        <maximized>yes</maximized>
      </application>
    </applications>

## Themes

Waybox uses Openbox themes, set with `<theme><name>` in `rc.xml`. Themes are looked up in `~/.local/share/themes`, `~/.themes` and the system theme directories.

---

← [The root menu](The-root-menu) · [Contents](Home) · [Companion programs](Companion-programs) →
