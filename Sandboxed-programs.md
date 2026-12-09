<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

Flatpak, and other sandboxes that use the security-context protocol, tell Waybox which programs they run. Those programs get what they need for their own windows, but not the protocols that would let them watch or control the rest of the session: capturing the screen or other windows, reading the clipboard in the background, typing or moving the pointer as you, listing or controlling other windows, drawing panels or lock screens, and changing monitors. Sandboxed programs share the screen and the clipboard through the desktop portals instead, which ask you first.

Panels, lockers, screenshot tools and the like therefore need to be installed outside the sandbox.

---

← [Screen locking](Screen-locking) · [Contents](Home) · [Input methods](Input-methods) →
