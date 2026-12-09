<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

Input methods, such as fcitx5 and ibus, let you type languages like Chinese, Japanese and Korean. Start one from your autostart file; for fcitx5:

    fcitx5 -d &

For ibus, start the daemon and its panel, which connects to Waybox:

    ibus-daemon -d --panel=disable
    /usr/libexec/ibus-ui-gtk3 --enable-wayland-im &

When a text field has focus, the input method gets the keyboard after Waybox’s own key bindings, so those keep working. Its candidate window appears just below the text cursor (or above it, near the bottom of the screen). Only one input method runs at a time.

Programs that don’t use the text-input protocol, such as X11 programs, need the input method’s own setup; see its documentation.

---

← [Sandboxed programs](Sandboxed-programs) · [Contents](Home) · [X11 programs](X11-programs) →
