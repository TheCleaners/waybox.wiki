<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

Programs that only speak X11, such as Steam, Wine and older toolkits, run through Xwayland. Xwayland starts the first time such a program runs; Waybox sets `DISPLAY` for the programs it starts. X11 windows get the same frames, placement, desktops and bindings as other windows.

Games that cover the whole monitor with an undecorated window are treated as fullscreen. Games can also lock the pointer for mouse-look; the lock only holds while the game has keyboard focus, so `Alt+Tab` always releases it.

To turn Xwayland off, set `<waybox><xwayland enabled="no"/></waybox>`.

---

← [Input methods](Input-methods) · [Contents](Home) · [Monitors and GPUs](Monitors-and-GPUs) →
