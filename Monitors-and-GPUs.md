<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

Waybox uses every monitor. Without settings, each gets its preferred resolution at the highest refresh rate it offers there, a scale for its pixel density, and a place to the right of the others. Set modes, scales and positions in `rc.xml`:

    <waybox>
      <outputs>
        <output name="HDMI-A-1" mode="3840x2160@60" scale="1.5"/>
        <output name="DP-1" position="2560,0" transform="90"/>
        <output name="DP-2" enabled="no"/>
      </outputs>
    </waybox>

Monitor names are those `wlr-randr` shows; `make`, `model` and `serial` attributes match a particular monitor whichever connector it is on. See [Configuration](Configuration), and [waybox(5)](waybox.5) for every setting. A mode the monitor refuses falls back to its preferred mode, so a mistake can’t leave it dark. `wbconf`’s Monitors tab edits these settings for the connected monitors.

wlr-randr changes settings for the session, and kanshi switches between profiles as monitors come and go. A monitor either of them changed keeps those changes when Waybox reconfigures.

With several graphics cards, Waybox drives monitors on all of them and draws the desktop on the first one it opens. To choose the cards, or their order, set `WLR_DRM_DEVICES` in your environment file, for example:

    export WLR_DRM_DEVICES=/dev/dri/card0:/dev/dri/card1

## Color management and HDR

Programs that describe their colors, such as video players and image editors, are shown correctly on each monitor. This needs the Vulkan renderer, which Waybox uses by default; if a graphics driver has trouble with it, add `export WLR_RENDERER=gles2` to your environment file to go back to OpenGL, without color management.

A monitor that supports HDR10 can be driven in HDR: list it in `rc.xml`,

    <waybox><hdr outputs="HDMI-A-1"/></waybox>

and restart Waybox. If the monitor refuses HDR, it stays in SDR and the log says why. Monitor names are those `wlr-randr` shows.

---

← [X11 programs](X11-programs) · [Contents](Home)
