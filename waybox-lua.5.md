<!-- Generated from doc/ in the Waybox repository by doc/wiki.py: edit the source there, not this page. -->

# NAME

waybox-lua - scripting Waybox with Lua

# DESCRIPTION

Waybox runs Lua scripts, when built with Lua (LuaJIT, Lua 5.5 or 5.4): *\$XDG_CONFIG_HOME/waybox/init.lua* if it exists, then each file listed in rc.xml:

    <waybox>
      <scripts budget="10">
        <script>tiling.lua</script>
        <script>~/code/waybox/rules.lua</script>
      </scripts>
    </waybox>

Relative paths are taken from *\$XDG_CONFIG_HOME/waybox*. Without any script, none of this costs anything. Reconfigure loads the scripts afresh.

Everything is in the global table **wb**. Output of **print** and **wb.log** goes to Waybox's log, prefixed *wb-script:*.

# WHAT A SCRIPT CAN DO

Scripts run as you, inside Waybox. Like your autostart script, they can do whatever your account can (**wb.action("Execute", ...)** runs any command). Only run scripts you would run as shell scripts.

Scripts have the whole standard library (**io**, **os**, **require**, **debug**).

Every call into a script has a time budget (**budget**, in milliseconds, default 10): a call that runs longer is stopped and logged, and a callback stopped three times in a row is turned off until the next Reconfigure. Errors are logged with their file and line, and skipped. The budget stops Lua code, not a call that waits: **os.execute**, **io.popen** reads, or reading a slow file hold Waybox up for as long as they take. To run a program, use **wb.spawn** (or **wb.action("Execute", {command = ...})**), which don't wait.

# EVENTS

**wb.on(***event***,** *function***)**

|  |  |
|:---|:---|
| **Event** | **Arguments** |
| *window.new*, *window.close*, *window.focus*, *window.title* | the window, and a table with its **id**, **app_id** and **title** (as they were: after *window.close* the window itself reads **nil**) |
| *desktop.switch* | the new desktop's number |
| *output.added*, *output.removed* | the output's name |
| *bell* | the window that rang (or **nil**), and a table with its **id**, **app_id** and **title** ("" when no window rang), and **skipped**: rings before it that came too soon to count; after Waybox has shown it (or not) |

Events are delivered just after the change that caused them is over, never in the middle of it.

# POLICIES

**wb.policy(***name***,** *function***)** lets a script decide, where Waybox would. It returns a decision, or **nil** to leave it to Waybox; on an error, or past the time budget, Waybox decides. A policy only decides: actions asked for during one are refused (**wb.action** returns **false**). Calling **wb.policy** again replaces the function; **nil** removes it.

**rules**: *function(w)*

> For each new window, before it is shown. *w* is a table: **app_id**, **title**, **tag**, **width**, **height**, **dialog**, **xwayland**. Return a table of rules, over rc.xml's **\<applications\>** key by key: **desktop** (a number, or "all"), **maximized**, **fullscreen**, **minimized**, **focus**, **decor**, **x**, **y** (relative to the usable area), **width**, **height**.

**place**: *function(w, area, proposed)*

> Where a new window goes, before its first frame, after rules and Waybox's placement (*proposed*). *area* is the usable area. Return **{x=, y=, width=, height=}** (any of them; absolute coordinates).

**layout**: *function(windows, area, output, desktop)*

> Lays out the windows on each output, for the desktop shown: those that float (not maximized, fullscreen, tiled to an edge, minimized, or dialogs), as window handles, top of the stack first. Return **{\[w.id\] = {x=, y=, width=, height=}}**; windows left out stay where they are. Called after windows open, close, are minimized or sent to a desktop, after a desktop switch and when the usable area changes, once for several changes in a row; **wb.relayout()** asks for it too.

**bell**: *function(w)*

> For each ring of the bell, before Waybox shows it. *w* is the window that rang (a window handle), or **nil**. Return **false** for nothing (no flash, no command); a table of settings over rc.xml's **\<bell\>**, key by key: **flash** ("window", "border", "screen", "osd", "no"), **color**, **duration**, **count**, **width**, **command** (**false** or "" for none); or **nil** to leave it to rc.xml. The same limits apply as in rc.xml: flashes never come more than 3 times a second. A ring too soon after the last that counted (or while it still shows) doesn't reach the policy at all, so a program ringing in a loop can't keep a script busy.

    wb.policy("bell", function(w)
      if w and w.app_id == "foot" then
        return {flash = "border", color = "#ff8800cc"}
      end
      if w and w.app_id == "firefox" then return false end
    end)

# WINDOWS

A window is a handle: it reads the window's state when asked, and once the window has closed its fields are **nil** and its methods do nothing (they return **false**).

Fields: **id** (the same as over IPC), **app_id**, **title**, **tag**, **x**, **y**, **width**, **height**, **desktop**, **omnipresent**, **minimized**, **maximized**, **fullscreen**, **focused**, **xwayland**.

Methods: **w:focus()** (which also brings back a minimized window), **w:close()**, **w:raise()**, **w:lower()**, **w:minimize()**, **w:toggle_maximize()**, **w:toggle_fullscreen()**, **w:toggle_decorations()**, **w:toggle_omnipresent()**, **w:shade()**, **w:unshade()**, **w:move_to_desktop(***n***)**, **w:set_geometry{***x***,** *y***,** *width***,** *height***}** (any of them; sizes are of the window's contents, and the window leaves maximized or tiled first), and **w:action(***name***,** *params***)** for any action.

# FUNCTIONS

**wb.windows()**

> The shown windows, most recently used first.

**wb.focused()**

> The focused window, or **nil**.

**wb.desktop()**

> A table: **current** (the desktop of the focused window's monitor, else the pointer's: with shared desktops, the one shown), **count**, and **monitors**, each monitor's name and the desktop it shows.

**wb.outputs()**

> A list of tables: **name**, **x**, **y**, **width**, **height**, **scale**.

**wb.action(***name***,** *params***,** *window***)**

> Runs an action by its rc.xml name (see [**waybox**(5)](waybox.5)) on *window*, or the focused window. *params* is an optional table: **command**, **to**, **direction**, **wrap**, **follow**. Returns whether it ran. Nothing runs while the screen is locked.

**wb.bind(***key***,** *function***)**

> Binds a key, in rc.xml's syntax (*W-Return*, *C-A-t*). The function gets the focused window (or **nil**). Script bindings come before rc.xml's.

**wb.relayout()**

> Asks for the **layout** policy to run (see POLICIES).

**wb.go_to_desktop(***n***)**

> Shows desktop *n*.

**wb.spawn(***command***,** *function***)**

> Runs a program without waiting for it: *command* is a string (run by *sh*) or a list (the program and its arguments). When it ends, the function (optional) gets its output (up to 1 MiB), its exit code (negative: the signal that ended it) and whether the output was cut. At most 16 run at once (then it returns **nil** and a reason); otherwise it returns the program's process id. A reload (a Reconfigure, a wbconf save) doesn't stop them; they still count until they exit, and its function isn't called (what they print is read and dropped, so they can go on printing). They end when Waybox does.

**wb.show_menu(***items***,** *options***)**

> Opens a menu, in the theme's menu style, at the pointer (or at *options*' **x** and **y**). With *options*' **window**, rc.xml actions in it act on that window, as in the window menu. Returns whether it opened (an empty menu doesn't, and none opens while the screen is locked). See MENUS.

**wb.menu_provider(***id***,** *function***,** *label***)**

> Makes *id* a menu the function builds each time it opens (it returns its items, see MENUS): menu.xml can include it (**\<menu id="***id***"/\>**, shown as *label*), **ShowMenu** can open it and a script menu's **submenu** can name it. **nil** removes it. The function runs as a policy (no actions); if it fails, the menu shows a note instead.

**wb.osd(***text***,** *ms***)**

> Shows *text* on the monitor under the pointer for *ms* milliseconds (default 1500), as the desktop name shows (where rc.xml's **\<osd\>** puts it, in its look); showing again replaces it, and **""** hides it.

**wb.timer(***ms***,** *function***)**, **wb.every(***ms***,** *function***)**

> Runs the function once after *ms* milliseconds, or every *ms* (at least 10). Returns an id for **wb.cancel(***id***)**.

**wb.log(...)**

> Writes to Waybox's log.

**wb.api_version**

> 1\. Additions keep it; changes or removals raise it, with the old behavior kept for one release.

# MENUS

A menu is a list of items, each a table:

**{ label = "...", action = ... }**

> An entry. *action* is a function (it gets the focused window, or **nil**), an rc.xml action name (**"Close"**), or a table with the name first and its options: **{ "Execute", command = "foot" }**. **icon** is an icon name or path.

**{ label = "...", submenu = { ... } }**

> A submenu, its items in the table; or **submenu = "***id***"** for a menu by id (menu.xml's or a provider's).

**{ separator = true, label = "..." }**

> A separator, labeled if there's a label.

Entry functions run once the menu has closed.

# SAMPLE SCRIPTS

Waybox ships some in */usr/share/waybox/scripts* (under its install prefix); each is used only when listed in **\<scripts\>**:

**scratchpad.lua**

> Super+grave shows or hides a drop-down terminal.

**tiling.lua**

> Super+Alt+T tiles the desktop shown (one main window, the others stacked), or lets it float again.

**pip.lua**

> Picture-in-picture windows on every desktop: those their program tags **pip** or **picture-in-picture** (xdg-toplevel-tag), and any whose titles you list in a copy of it.

**windows-menu.lua**

> Super+W shows a menu of the open windows, by desktop; menu.xml can include it as **\<menu id="lua-windows"/\>**.

**app-desktops.lua**

> Programs open on the desktop of your choice (copy it and edit its table).

# EXAMPLE

    -- Picture-in-picture windows on every desktop.
    wb.on("window.new", function(w)
      if w.title:match("Picture%-in%-Picture") and not w.omnipresent then
        w:toggle_omnipresent()
      end
    end)

    -- Super+M: maximize the focused window, or restore it.
    wb.bind("W-m", function(w)
      if w then w:toggle_maximize() end
    end)

# SEE ALSO

[**waybox**(1)](waybox.1), [**waybox**(5)](waybox.5)
