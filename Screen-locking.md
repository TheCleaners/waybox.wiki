<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

Lock the screen with swaylock or another locker that uses the ext-session-lock protocol. While the screen is locked, it is covered on every monitor, Waybox’s own bindings are off and only the locker gets input. If the locker crashes, the screen stays locked until a new locker unlocks it.

The lock screen is opaque. For a blurred-desktop look, give swaylock a blurred screenshot:

    grim - | magick - -blur 0x8 /tmp/lock.png && swaylock -i /tmp/lock.png

---

← [Companion programs](Companion-programs) · [Contents](Home) · [Sandboxed programs](Sandboxed-programs) →
