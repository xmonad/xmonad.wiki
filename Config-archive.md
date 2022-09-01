# _WARNING!_
_**This page is a big work in progress, and was so far just copied over from the wiki. Please view the page on the Haskell Wiki [here](https://wiki.haskell.org/Xmonad/Config_archive).**_

If you want the default XMonad config, it's over [here](https://github.com/xmonad/xmonad/blob/master/man/xmonad.hs).

***

## Quick Introductions to Haskell

For a brief overview of haskell syntax, see [Tour of the Haskell
Syntax](http://cs.anu.edu.au/student/comp1100.2007.s2/haskell/tourofsyntax.html).
For style suggestions and explanations of how to use layout aka
whitespace, see [Ian's Guide to Good Haskell
Style](http://urchin.earth.li/~ian/style/haskell.html) and this wikibook
regarding [indentation and
whitespace](http://en.wikibooks.org/wiki/Haskell/Indentation). For more
in-depth treatments of Haskell syntax and learning how to program in
Haskell, see the sidebar `Learning` links on
[haskell.org](http://haskell.org).

## XMonad Configuration Examples

For more screenshots see the
[Xmonad/Screenshots](Xmonad/Screenshots "wikilink") archive.

***EwmhDesktops users upgrading to xmonad-0.9.\**** *, please note
layoutHook, handleEventHook, startupHook change.* For more information
about how to update your Ewmh configuration, and other changes that may
require edits to `xmonad.hs`, see the [0.9 release
changelog](http://www.haskell.org/haskellwiki/Xmonad/Notable_changes_since_0.8).

### Template xmonad config files

[/Template xmonad.hs (0.9)](/Template_xmonad.hs_(0.9) "wikilink") -- (Or for darcs: [/Template xmonad.hs (darcs)](/Template_xmonad.hs_(darcs) "wikilink"))  

The template xmonad.hs file shows all the default xmonad settings; it is
merely a slightly modified reference copy of the XMonad source module
which sets up the configuration. Note that while this file is usable, it
contains lots of uneeded extra settings; these can and in the past have
caused problems when changes are made to handle e.g. upgrades to
utilities such as `dmenu`, so you should remove anything that you are
not specifically changing.

For a plain text version of the template see the `man/xmonad.hs` file
distributed with xmonad source, or you can [download the latest darcs
template xmonad.hs](http://code.haskell.org/xmonad/man/xmonad.hs) from
code.haskell.org.

### Minimal xmonad config files

The Arch Linux introduction to [configuring
XMonad](https://wiki.archlinux.org/index.php/Xmonad) is a good place to
start.

Also see the [John Goerzen
tutorial](/John_Goerzen%27s_Configuration "wikilink") for an example of
customizing a minimal xmonad.hs like the following:

``` haskell
import XMonad

main = xmonad defaultConfig
        { modMask = mod4Mask -- Use Super instead of Alt
        , terminal = "urxvt"
        -- more changes
        }
```

### Configs requiring the darcs (development) version of XMonad

[/adamvo's xmonad.hs](/adamvo's_xmonad.hs "wikilink") (darcs)  
XMobars for multiple screens (xmobar\>0.9.2), mediaKeys, SubLayouts,
TopicSpace, support for replacing and temporarily running other window
managers, extensive gridselect usage.

<img src="adamvo-single-screen.png" title="adamvo-single-screen.png"
width="200" alt="adamvo-single-screen.png" />
<img src="adamvo-gridselect.png" title="adamvo-gridselect.png"
width="200" alt="adamvo-gridselect.png" />

[/And1's xmonad.hs](/And1's_xmonad.hs "wikilink") (darcs)  
mirrored layout, manageHook, dynamicLog with dzen, conky piped into
dzen,

urgency hints, perWorkspace layouts, gimpLayout, PP for dzen and xmobar,

custom keys with application shortcuts and mpd controls, gridSelect.

<figure>
<img src="and1_xmonad.png" title="and1_xmonad.png" width="200"
alt="and1_xmonad.png" />
<figcaption aria-hidden="true">and1_xmonad.png</figcaption>
</figure>

[/Brent Yorgey's darcs xmonad.hs](/Brent_Yorgey's_darcs_xmonad.hs "wikilink") (darcs)  
Tons of cruft accumulated over many years of using xmonad; probably
everyone can find something in here that interests them! Features
annotations showing which contrib modules are being used where, to make
it easier to figure out how to use a given contrib module, or how to
pull out little pieces of functionality for use in your own config.

<figure>
<img src="byorgey-config.png" title="byorgey-config.png" width="200"
alt="byorgey-config.png" />
<figcaption aria-hidden="true">byorgey-config.png</figcaption>
</figure>

;[/hgabreu's xmonad.hs](/hgabreu's_xmonad.hs "wikilink") (darcs)  
One screen, SubLayouts, FadeInactive (with custom toggle fade), case
insensitive shell prompt, heavy manageHook and keybindings
customization.

<!-- -->

[/loupgaroublonds xmonad.hs](/loupgaroublonds_xmonad.hs "wikilink") (darcs)  
Gnome and kde compatible config with topicspaces and dynamic workspaces
set up for context oriented workspaces. Uses xmonad-extras package for
mpd.

<figure>
<img src="loupgaroublond-config.png" title="loupgaroublond-config.png"
width="200" alt="loupgaroublond-config.png" />
<figcaption aria-hidden="true">loupgaroublond-config.png</figcaption>
</figure>

[/Marcot's xmonad.hs](/Marcot's_xmonad.hs "wikilink") (darcs)  
With Gnome support and Multimedia Keyboard configuration  

<figure>
<img src="Captura_da_tela.png" title="Marcot" width="200"
alt="Marcot" />
<figcaption aria-hidden="true">Marcot</figcaption>
</figure>

[/Nnoell's xmonad.hs](/Nnoell's_xmonad.hs "wikilink") (0.11)  
Xmonad stand-alone setup with dzen clickable workspaces, custom layouts,
custom ppExtras, toggle tabbed layout, do not focus follow mouse on
float layout, scratchpad and some other cool things. Additional configs
[here](https://github.com/nnoell/dotfiles).

<figure>
<img src="Nnoells_full_desktop.png" title="Nnoells_full_desktop.png"
width="200" alt="Nnoells_full_desktop.png" />
<figcaption aria-hidden="true">Nnoells_full_desktop.png</figcaption>
</figure>

[/Regalia's xmonad.hs](/Regalia's_xmonad.hs "wikilink") (darcs)  
Moderately customized. Some useful bits acquired over some time.

<figure>
<img src="Regalia_xmonad2.png" title="Regalia_xmonad2.png" width="400"
alt="Regalia_xmonad2.png" />
<figcaption aria-hidden="true">Regalia_xmonad2.png</figcaption>
</figure>

[/Thayer Williams' xmonad.hs](/Thayer_Williams'_xmonad.hs "wikilink") (0.9)  
A simple, mouse-friendly xmonad config geared towards netbooks and other
low-resolution devices. Dzen is used for statusbar rendering, with
optional mouse integration provided by xdotool.

<figure>
<img src="Thayer-xmonad-20110511.png" title="Thayer-xmonad-20110511.png"
width="200" alt="Thayer-xmonad-20110511.png" />
<figcaption aria-hidden="true">Thayer-xmonad-20110511.png</figcaption>
</figure>

[/TTimo xmonad.hs](/TTimo_xmonad.hs "wikilink")(0.10)  
Basic config with xmobar, hopefully a good starting point for more
complex setups

<!-- -->

[/yiannist's xmonad.hs](/yiannist's_xmonad.hs "wikilink")  
A clean and well-documented xmonad configuration file (based on the
[/Template xmonad.hs (0.9)](/Template_xmonad.hs_(0.9) "wikilink")).
Uses: xmobar, scratchpad, double IM layout (for pidgin and skype), a
layout prompt.

### Configs for the current XMonad release (0.9.\*)

Many of these will also work with the darcs version of XMonad.

[/Linux and Life's tutorial](http://www.linuxandlife.com/2011/11/how-to-configure-xmonad-arch-linux.html)  
A tutorial to install and configure xmonad-0.9.2 with xmobar and trayer
in Arch Linux. It also shows how to use the french keyboard layout and
laptop function keys in xmonad.

<figure>
<img src="My-Xmonad-desktop.png" title="My-Xmonad-desktop.png"
width="300" alt="My-Xmonad-desktop.png" />
<figcaption aria-hidden="true">My-Xmonad-desktop.png</figcaption>
</figure>

<figure>
<img src="Xmonad-desktop-busy.png" title="Xmonad-desktop-busy.png"
width="300" alt="Xmonad-desktop-busy.png" />
<figcaption aria-hidden="true">Xmonad-desktop-busy.png</figcaption>
</figure>

[/31d1's xmonad.hs](/31d1's_xmonad.hs "wikilink") (0.9/gnome)  

<!-- -->

[/Andrea Rossato's xmonad.hs](/Andrea_Rossato's_xmonad.hs "wikilink") (0.8 +)  
Tabbed, Xmobar with DynamicLog, (Shell\|Ssh\|Man)Prompt.

<figure>
<img src="Arossato-config.png" title="Arossato-config.png" width="200"
alt="Arossato-config.png" />
<figcaption aria-hidden="true">Arossato-config.png</figcaption>
</figure>

[/Andrea Spada xmonad.hs](/Andrea_Spada_xmonad.hs "wikilink") (0.8 +)  
Tall, Resizable Mosaic and Combo, EvmhDesktops, additional keybindings -
Work In Progress...

<!-- -->

[/andrewsw's xmonad.hs](/andrewsw's_xmonad.hs "wikilink") (0.8 +)  
[/andrewsw's .Xdefault](/andrewsw's_.Xdefault "wikilink")  
These screenshots show some compositing and nice transparent urxvt's
with a circle layout and a magnified grid layout.

Image:Xmonad-circle-comp.jpg Image:Xmonad-mag-grid.jpg

[/avendael's xmonad.hs](/avendael's_xmonad.hs "wikilink") (0.9)  
[/avendael's .conky_bar](/avendael's_.conky_bar "wikilink")  
A very simple xmonad configuration that has conky piped into dzen with
icons.

Workspace names are also changed into icons just for fun ;)

<figure>
<img src="avendael_xmonad.png" title="avendael_xmonad.png" width="200"
alt="avendael_xmonad.png" />
<figcaption aria-hidden="true">avendael_xmonad.png</figcaption>
</figure>

[/brad's xmonad.hs](/brad's_xmonad.hs "wikilink") (0.8 +)  
very basic, just some cosmetic and key-shortcut changes

<figure>
<img src="brad.png" title="brad.png" width="200" alt="brad.png" />
<figcaption aria-hidden="true">brad.png</figcaption>
</figure>

[/David Beckingsale's xmonad.hs](/David_Beckingsale's_xmonad.hs "wikilink") (0.9)  
Xmonad config using the zenburn colour scheme. Uses custom keybindings
for frequent tasks. Status bar is conky powered dzen2

<!-- -->

[/David Roundy's xmonad.hs](/David_Roundy's_xmonad.hs "wikilink") (0.8 +)  
Combo config for small screen + xclock. This config also keeps mod=mod1,
and therefore moves a number of key bindings to non-standard locations
(my laptop has no spare modifier keys).

<figure>
<img src="droundy-config.png" title="droundy-config.png" width="200"
alt="droundy-config.png" />
<figcaption aria-hidden="true">droundy-config.png</figcaption>
</figure>

[/dmwit's xmonad.hs](/dmwit's_xmonad.hs "wikilink") (0.9 + darcs from about March 2010. Works with 0.9)  
[/dmwit's .xmobarrc](/dmwit's_.xmobarrc "wikilink")  
A somewhat screen-count-agnostic config, as I use this same file on
:machines with several different physical setups. Auxiliary apps:
:trayer, xmobar, dzen, yeganesh; layouts: fullscreen and Grid, with

independent workspaces on each screen. Uses some unapplied patches to

xmobar.

<figure>
<img src="dmwit-config.png" title="dmwit-config.png" width="200"
alt="dmwit-config.png" />
<figcaption aria-hidden="true">dmwit-config.png</figcaption>
</figure>

[/doitan's xmonad.hs](/doitan's_xmonad.hs "wikilink") (0.8 +)  
libnotify UrgencyHook, many features from tips and tricks page
integrated, many custom prompts including workspace and layout
switching. [dotfiles](http://snipt.net/doitian)

<!-- -->

[/Don's xmonad.hs](/Don's_xmonad.hs "wikilink") (0.9)  
colours, use custom terminal, dynamicLogDzen

<figure>
<img src="Xmonad-screen-dons-code.png"
title="Xmonad-screen-dons-code.png" width="200"
alt="Xmonad-screen-dons-code.png" />
<figcaption aria-hidden="true">Xmonad-screen-dons-code.png</figcaption>
</figure>

[/enko's xmonad.hs](/enko's_xmonad.hs "wikilink") (0.8 +)  
I'm using xmobar and mostly tall layout (but in really it is just
fullscreenlayout since there aren't any other windows). The config is
accumulated stuff and could be cleaned of cruft, but since I don't know
ATM what is cruft and what not, it is not an option, but it works for
me™. I'm using urxvt as a terminal and the mailer you can see there is
[wanderlust](http://www.gohome.org/wl/) for emacs. You can also see my
[screen setup](http://github.com/enko/dotfiles/tree/master) at the
bottom.

<figure>
<img src="2008-10-20-205748_1680x1050_scrot.png"
title="2008-10-20-205748_1680x1050_scrot.png" width="200"
alt="2008-10-20-205748_1680x1050_scrot.png" />
<figcaption
aria-hidden="true">2008-10-20-205748_1680x1050_scrot.png</figcaption>
</figure>

[/eschulte xmonad.hs](/eschulte_xmonad.hs "wikilink") (0.9)  
Basic config for running overtop of the XFCE (in this case Xubuntu)
desktop, with the XFCE panel shown.

<figure>
<img src="eschulte.png" title="eschulte.png" width="200"
alt="eschulte.png" />
<figcaption aria-hidden="true">eschulte.png</figcaption>
</figure>

[/Gwern's xmonad.hs](/Gwern's_xmonad.hs "wikilink") (0.10)  
Ratpoison-y keybindings; example usage of XSelection with searches.

<!-- -->

[/Herzen's xmonad.hs](/Herzen's_xmonad.hs "wikilink") (0.9)  
Integrates with the Gnome Panel. This config uses the Gnome Panel both

to display xmonad's status (using the Gnome Workspace Switcher applet,

based on John Yates' config) and to display the current window's title

(using awick's xmonad log applet and DBus module from hackage).

<!-- -->

[/Ivy Foster's xmonad.hs](/ivy-foster-xmonad.hs "wikilink") (0.9.2)  
One screen; xmobar; customized ManageHooks; NamedScratchPads

<figure>
<img src="ivy-foster-xmonad-screenshot.png"
title="ivy-foster-xmonad-screenshot.png" width="200"
alt="ivy-foster-xmonad-screenshot.png" />
<figcaption
aria-hidden="true">ivy-foster-xmonad-screenshot.png</figcaption>
</figure>

[/jelly(12gen)'s xmonad.hs](/jelly(12gen)'s_xmonad.hs "wikilink") (0.9)  
[/jelly(12gen)'s xmobarrc](/jelly(12gen)'s_xmobarrc "wikilink")  
Standard setup using ShellPrompt, Actions.Search, xmobar, urgencyhook, custsom keybindings and scratchpad.  

<figure>
<img src="Screenshot_090711.png" title="Screenshot_090711.png"
width="200" alt="Screenshot_090711.png" />
<figcaption aria-hidden="true">Screenshot_090711.png</figcaption>
</figure>

[/John Goerzen's Configuration and Tutorial](/John_Goerzen's_Configuration "wikilink") (0.8)  
A step-by-step guide to customizing Xmonad, starting from where the
tutorial leaves off, getting to a configuration with xmobar and simple
but intentionally minimal customizations in xmonad.hs

<figure>
<img src="john-goerzen-xmonad-screenshot.png"
title="john-goerzen-xmonad-screenshot.png" width="200"
alt="john-goerzen-xmonad-screenshot.png" />
<figcaption
aria-hidden="true">john-goerzen-xmonad-screenshot.png</figcaption>
</figure>

[/John Yates' polished Gnome bar](john-yates-xmonad.hs "wikilink") (0.8 +)  
This is an attempt to provide an easy path into the world of tiling
window managers for colleagues using recent Ubuntu and RedHat
distributions. Emphasis is on visual integration with familar UI
elements while conforming to widespread tiling WM idioms: (1) a single
bar, (2) no window decoration, (3) current window's title display in the
bar. Starting from a vanilla Ubuntu Gnome setup I eliminated the lower
Gnome panel and its applets. On the remaining upper panel I included
left to right: (1) a standard Gnome separator applet, (2) the Gnome
Window Selector applet, (3) dzen2 built with Xft support displaying the
current window's title, (4) the Gnome Workspace Switcher applet:

<figure>
<img src="john-yates-gnome-bar.png" title="john-yates-gnome-bar.png"
width="600" alt="john-yates-gnome-bar.png" />
<figcaption aria-hidden="true">john-yates-gnome-bar.png</figcaption>
</figure>

  
The Window Selector icon tracks the displayed window title. Clicking on
that icon activates the selector, displaying window titles grouped by
workspace:

<figure>
<img src="john-yates-gnome-window-selector.png"
title="john-yates-gnome-window-selector.png" width="600"
alt="john-yates-gnome-window-selector.png" />
<figcaption
aria-hidden="true">john-yates-gnome-window-selector.png</figcaption>
</figure>

  
Mod-p preserves Xmonad's default dmenu binding. Keeping with the
emphasis on font consistency I created a version of dmenu that supports
Xft fonts and a bar height option (currently available as a
[patch](dmenu-4.0-xft.diff "wikilink") against dmenu 4.0):

<figure>
<img src="john-yates-gnome-dmenu.png" title="john-yates-gnome-dmenu.png"
width="600" alt="john-yates-gnome-dmenu.png" />
<figcaption aria-hidden="true">john-yates-gnome-dmenu.png</figcaption>
</figure>

  
At present my [xmonad.hs](john-yates-xmonad.hs "wikilink") is utterly
sparse, attempting only to simplify the process of accommodating
additional themes.

<!-- -->

[/Josh Rickmar's xmonad.hs](/Josh_Rickmar's_xmonad.hs "wikilink") (0.8 +)  
[/Josh Rickmar's dzenscript](/Josh_Rickmar's_dzenscript "wikilink")  
This config uses keybindings optimized for the [Colemak keyboard
layout](http://colemak.com), alternate swapUp/Down methods which won't
cycle windows if moving the last to first or vice-versa, a nice dzen2
status bar, and dwm-like tagging with CopyWindow. Workspaces which
contain copies of windows are displayed with a different XPM in dzen
(dwm-style). Xinerama keybindings are also removed, simply because I
don't use them.

<figure>
<img src="Jrick-xmonad.png" title="Jrick-xmonad.png" width="200"
alt="Jrick-xmonad.png" />
<figcaption aria-hidden="true">Jrick-xmonad.png</figcaption>
</figure>

[/Kapil gnomemenuadd.hs](/Kapil_gnomemenuadd.hs "wikilink") (0.10)  
A hack to make the Gnome Menu popup just like the Gnome Run dialog pops
up. This is a minimal addition to XMonad.Config.Gnome so that "dmenu"
type programs are not \_required\_. This tries to solve [Issue 451 in
Xmonad](https://code.google.com/p/xmonad/issues/detail?id=451).

<!-- -->

[/Kapil's networkmanagerprompt.hs](/Kapil's_networkmanagerprompt.hs "wikilink") (0.10)  
Use XMonad.Prompt.Input to prompt the user to bring up and take down
network connections using "nmcli". This xmonad.hs is a snippet that can
be used to add this functionality to other configs. In principle, it
should be possible to avoid "nmcli" altogether using the dbus interface
to haskell.

<!-- -->

[/k6b (kyle's) xmonad.hs](/k6b_(kyle's)_xmonad.hs "wikilink") (0.9.2)  
[/k6b (kyle's) xmobarrc](/k6b_(kyle's)_xmobarrc "wikilink") (0.11.1)  
Two xmobar's, startup script, dmenu, some custom keybindings, work in
progress!

Dirty

<figure>
<img src="k6b-xmonad.png" title="k6b-xmonad.png" width="200"
alt="k6b-xmonad.png" />
<figcaption aria-hidden="true">k6b-xmonad.png</figcaption>
</figure>

  
Clean

<figure>
<img src="k6b-xmonad-clean.png" title="k6b-xmonad-clean.png" width="200"
alt="k6b-xmonad-clean.png" />
<figcaption aria-hidden="true">k6b-xmonad-clean.png</figcaption>
</figure>

[/L29Ah's xmonad configuration](https://github.com/l29ah/xmonad-config/) (ongoing git repository, 0.15+)  
Plenty of features, like 24 workspaces, per-window keyboard layout,
browser SIGSTOP, multi-line tabs for IM, vi-like keyboard bindings,
disabling X's autorepeat for WM key bindings, forbidding browsers from
grabbing focus on their own, incremental window search with fuzzy
matching, per-window color inversion, spawning terminals inheriting CWD
from the focused window, etc...

<!-- -->

[/lars' xmonad.hs](/lars'_xmonad.hs "wikilink") (0.8 +)  
Move/Resize windows using keyboard easily:

1\. move window around using M-Arrows.

2\. resize windows using C-Arrows.

3\. Holding <Shift> to move/resize 2 pixels per step instead of 20
pixels.

Please find the lines below comment "-- moving floating window with key"
to see details.

<!-- -->

[Loki's config using easyxmotion (0.10)](http://blog.gravityfour.com/2012/01/easyxmotion-switch-between-any-window.html)  

This config uses [easyxmotion](https://github.com/loki42/easyxmotion) to
switch between any window in 2 keypresses. Inspired by the easy motion
vim plugin. The
[xmonad.hs](https://github.com/loki42/dotfiles/blob/master/_xmonad/xmonad.hs)
is very simple and also uses WindowGo and ewmh desktops. The letters
appear when I click the menu key, next to right alt. Then type the
letter to focus that window.
<img src="Easyxmotion.png" title="Easyxmotion.png" width="400"
alt="Easyxmotion.png" />

[/Mntnoe's xmonad.hs](/Mntnoe's_xmonad.hs "wikilink") (0.9)  
Heavily modified modular xmonad config. (I.e. use \~/.xmonad/lib/\* .)
Highlights: Pager with icons. Per application configuration. Minimize
windows.

<figure>
<img src="Mntnoe-xmonad-2010-04-25.png"
title="Mntnoe-xmonad-2010-04-25.png" width="200"
alt="Mntnoe-xmonad-2010-04-25.png" />
<figcaption aria-hidden="true">Mntnoe-xmonad-2010-04-25.png</figcaption>
</figure>

[/lithis's xmonad.hs](/lithis's_xmonad.hs "wikilink") (0.9)  
[/lithis's xmobarrc](/lithis's_xmobarrc "wikilink") (newer than xmobar-0.9)  
The screenshot shows xmobar, two screens, a spiral layout, a tabbed
layout, XFT fonts, and ShellPrompt with tab completion. The config also
has pointer follows focus.

<figure>
<img src="lithis-xmonad.png" title="lithis-xmonad.png" width="200"
alt="lithis-xmonad.png" />
<figcaption aria-hidden="true">lithis-xmonad.png</figcaption>
</figure>

[/lorincs xmonad.hs](/lorincs_xmonad.hs "wikilink") (0.9)  
Config for using xcompmgr with kde4. [See blog for more
details](http://blog.cpst.hu/tiki-read_article.php?articleId=21).

<!-- -->

[/nattfodd's xmonad.hs](/nattfodd's_xmonad.hs "wikilink") (0.8 +)  
DynamicLog, smartBorders, French keyboard, defaultGap, urgencyHook in
workspace toolbar and some prompts.

<figure>
<img src="Nattfodd-xmonad-0.7.png" title="Nattfodd-xmonad-0.7.png"
width="200" alt="Nattfodd-xmonad-0.7.png" />
<figcaption aria-hidden="true">Nattfodd-xmonad-0.7.png</figcaption>
</figure>

[/Octoploid's xmonad.hs](/Octoploid's_xmonad.hs "wikilink") (0.9)  
Xmobar with customized DynamicLog, CycleWS with custom keys, colors,
terminal, golden ratio

<figure>
<img src="Octoploid_conf.png" title="Octoploid_conf.png" width="200"
alt="Octoploid_conf.png" />
<figcaption aria-hidden="true">Octoploid_conf.png</figcaption>
</figure>

[/oxymor00n's xmonad.hs](/oxymor00n's_xmonad.hs "wikilink") (darcs ?)  
[/oxymor00n's xmobarrc](/oxymor00n's_xmobarrc "wikilink")

Tabbed layout, Floating Layout, xmobar, EZConfig for Emacs-like
keybinding-definition, added some bindings for the mouse wheel (cycle
focus and cycle workspaces), cycleWS-stuff that might be interesting for
Xinerama-users,...

<figure>
<img src="oxymor00n-xmonad.png" title="oxymor00n-xmonad.png" width="200"
alt="oxymor00n-xmonad.png" />
<figcaption aria-hidden="true">oxymor00n-xmonad.png</figcaption>
</figure>

[/Robert Massaioli's xmonad.hs](/Robert_Massaioli's_xmonad.hs "wikilink")  
This XMonad is based on Thomas ten Cate's xmonad.hs and it is designed
for Dvorak. For more information please see my blog post:
[1](http://massaioli.homelinux.com/wordpress/2010/04/15/extending-xmonad-for-dvorak/)

<figure>
<img src="RobertMassaiolisXmonadDesktop.png"
title="RobertMassaiolisXmonadDesktop.png" width="400"
alt="RobertMassaiolisXmonadDesktop.png" />
<figcaption
aria-hidden="true">RobertMassaiolisXmonadDesktop.png</figcaption>
</figure>

[/sereven xmonad.hs](/sereven_xmonad.hs "wikilink") (0.9.2 - 0.10)  
Reduced to minimum that sees daily use. Arrow + vi window navigation.
Lots of left hand only keys, for full function with both hands on
keyboard, or with one on mouse. While no longer use them old dzen grid
icons are
[here](http://code.haskell.org/~wwolff/_xmonad/icons/grid_icons.tar.bz2).
Latest xmonad.hs [here](http://github.com/wwolff/configs).

<figure>
<img src="2011.03-srvn_2560x960.png" title="2011.03-srvn_2560x960.png"
width="400" alt="2011.03-srvn_2560x960.png" />
<figcaption aria-hidden="true">2011.03-srvn_2560x960.png</figcaption>
</figure>

[/sykopomp's xmonad.hs](/sykopomp's_xmonad.hs "wikilink") (0.9)  
[/sykopomp's xmonad.dv-vi.hs](/sykopomp's_xmonad.dv-vi.hs "wikilink")  
This screenshot shows xfce-panel with pager + xmonad in a ResizableTall layout. Also using compositing and transparent urxvt's (thanks andrewsw) with bindings for changing transparency on focused window. Keybindings have been completely redone to be more similar to emacs-bindings (M-p and M-n for previous and next windows). The other config is an older config that uses the standard vi-like bindings, but translated by location to a dvorak layout.  

<figure>
<img src="xmonad-screen-xinerama-composite-xfce.jpg"
title="xmonad-screen-xinerama-composite-xfce.jpg" width="200"
alt="xmonad-screen-xinerama-composite-xfce.jpg" />
<figcaption
aria-hidden="true">xmonad-screen-xinerama-composite-xfce.jpg</figcaption>
</figure>

[/TeXitoi's xmonad.hs](/TeXitoi's_xmonad.hs "wikilink") (0.11)  
bepo typematrix keyboard, xfceConfig, fadeInactive. Minimal
configuration file with defaults not overwritten.

<figure>
<img src="Xmonad-xfce-panel.png" title="TeXitoi" width="200"
alt="TeXitoi" />
<figcaption aria-hidden="true">TeXitoi</figcaption>
</figure>

[/Thomas ten Cate's xmonad.hs](/Thomas_ten_Cate's_xmonad.hs "wikilink") (0.8 +)  
Designed for Ubuntu (Gnome), the Windows key, and a dvorak keyboard.
Workspaces accessible through Alt+F1..F10 so they don't interfere with
Alt+1..9 used by irssi/Firefox/etc.

Instant messaging (Skype and Pidgin) buddy lists are automatically
placed on the side of the IM workspace, with chat windows being placed
in the rest of this area. This uses some code modified from
[XMonad.Layout.IM](http://hackage.haskell.org/packages/archive/xmonad-contrib/0.8/doc/html/XMonad-Layout-IM.html).

Extensive comments at the top of the file explain the keybindings and
usage.

<!-- -->

[/thoughtpolice's xmonad.hs](/thoughtpolice's_xmonad.hs "wikilink") (0.9)  
[/thoughtpolice's xmobarrc](/thoughtpolice's_xmobarrc "wikilink") (0.9)  
Emacs-esque keyboard bindings via EZConfig, dynamicLog with dzen, Submap google/hoogle/amazon/imdb/youtube/wikipedia searching, Shell & Ssh modules, slightly custom XPConfig and avoidStruts (ManageDocks.)  

<!-- -->

[Vic Fryzel's xmonad configuration](https://github.com/vicfryzel/xmonad-config) (0.9)  
Multiple named workspaces and layouts. Comes with themed colors, xmobar
configuration, scripts for things like dmenu and screenshots, standard
and custom key bindings, etc. Check out the
[screenshot](https://github.com/vicfryzel/xmonad-config/raw/master/screenshot.png).

<!-- -->

[/void's xmonad.hs](/void's_xmonad.hs "wikilink") (0.8 +)  
dzen2 DynamicLog (in robert's style) and UrgencyHook, LayoutCombinators,
IM workspace for Pidgin (on the right) with 2 layouts a dwmStyle
decorated ResizableTall and a tabbed one, use of PerWorkspace and Named
layouts, Scratchpad, custom theme, EZConfig for keybindings, NoBorders
(and smarts too)

<!-- -->

[/vvv's xmonad.hs](/vvv's_xmonad.hs "wikilink") (0.9)  
EZConfig, CycleWS, {Man,Shell,Ssh}Prompt, Submap, DynamicWorkspaces,
NoBorders, and ion-like status bar (written in nonkosher Perl).

<figure>
<img src="vvv-config.png" title="vvv-config.png" width="200"
alt="vvv-config.png" />
<figcaption aria-hidden="true">vvv-config.png</figcaption>
</figure>

[/webframp's xmonad.hs](/webframp's_xmonad.hs "wikilink") (darcs)  
Basic Mirror tiled and ResizableTall layout, EZConfig keybindings,

dynamicLogWithPP + dzen, CycleWS, Prompt, promptSearch, Scratchpad,
updatePointer, perWorkspace, compositing.

<figure>
<img src="Webframp-xmonad-ss-invaders.png"
title="Webframp-xmonad-ss-invaders.png" width="200"
alt="Webframp-xmonad-ss-invaders.png" />
<figcaption
aria-hidden="true">Webframp-xmonad-ss-invaders.png</figcaption>
</figure>

[/Wraithan's xmonad.hs](/Wraithan's_xmonad.hs "wikilink") (0.9)  
Pretty standard setup using ShellPrompt, ResizableTile (with hinting),
and xmobar for a little bit of the info I want.

<figure>
<img src="Wraithan-Desktop-2009-12-15.png"
title="Wraithan-Desktop-2009-12-15.png" width="200"
alt="Wraithan-Desktop-2009-12-15.png" />
<figcaption
aria-hidden="true">Wraithan-Desktop-2009-12-15.png</figcaption>
</figure>

#### Broken 0.9 configs

[/gray_hemp's xmonad.hs](/gray_hemp's_xmonad.hs "wikilink") (0.9)  
[/gray_hemp's .conky_cpu](/gray_hemp's_.conky_cpu "wikilink")  
[/gray_hemp's .conky_battery](/gray_hemp's_.conky_battery "wikilink")  
[/gray_hemp's .conky_time](/gray_hemp's_.conky_time "wikilink")  
[/gray_hemp's .xxkbrc](/gray_hemp's_.xxkbrc "wikilink")  
dzen plus conky config using dzen icons, resizable tall, xmonad shell
prompt, urgency popup, status bar formatting, xxkb keyboard indicator.

<figure>
<img src="gray_hemp.png" title="gray_hemp.png" width="200"
alt="gray_hemp.png" />
<figcaption aria-hidden="true">gray_hemp.png</figcaption>
</figure>

### Old configs

This section is for configurations which do not work with the the latest
release version of xmonad.

Note that the configuration file is 'Config.hs' for xmonad \< 0.5, but
'xmonad.hs' for xmonad \>= 0.5.

Many config files marked as 0.5 probably work in 0.6 as well; give it a
try and ask on the #xmonad IRC channel on freenode.org if you have
problems.

[/Template xmonad.hs (0.8)](/Template_xmonad.hs_(0.8) "wikilink")  
[/Template xmonad.hs (0.7)](/Template_xmonad.hs_(0.7) "wikilink")  
[/Template xmonad.hs (0.6)](/Template_xmonad.hs_(0.6) "wikilink")  
Previous versions of the default configuration.

<!-- -->

[/andrewsw's xmonad.hs](/andrewsw's_xmonad.hs "wikilink") (0.6)  

<!-- -->

[/arossato's Config.hs](/arossato's_Config.hs "wikilink") (0.4)  

<!-- -->

[/Brent Yorgey's xmonad.hs](/Brent_Yorgey's_xmonad.hs "wikilink") (0.6)  

<!-- -->

[/cce xmonad.hs](/cce_xmonad.hs "wikilink") (0.5)  
alt+enter full screen, alt+hjkl to navigate, many remapped keys

<!-- -->

[/deifl's xmonad.hs](/deifl's_xmonad.hs "wikilink") (0.5)  
DynamicLog, WindowBringer, CopyWindow, ResizableTile, Tabbed layout. not
default terminal, changed colors and some instances of dzen.

Image:D_xmonad_clear.jpg\|Clean Image:D_xmonad_full.jpg\|Populated

[/Don's Config.hs](/Don's_Config.hs "wikilink") (0.4)  

<!-- -->

[/entropies xmonad.hs](/entropies_xmonad.hs "wikilink") (0.5)  
windows as meta key, fullscreen & noborders on keypress for client.
custom keybindings. magnifier.

<figure>
<img src="entropie-config.png" title="entropie-config.png" width="200"
alt="entropie-config.png" />
<figcaption aria-hidden="true">entropie-config.png</figcaption>
</figure>

[/Eric Mertens' xmonad.hs](/Eric_Mertens'_xmonad.hs "wikilink") (0.5)  
[/Eric Mertens's Config.hs](/Eric_Mertens's_Config.hs "wikilink") (0.4)

Customized DynamicLog, ShellPrompt, TilePrime, Dual-head and an effort
to make the statusbar similar to DWM.

<figure>
<img src="glguy-config.jpg" title="glguy-config.jpg" width="400"
alt="glguy-config.jpg" />
<figcaption aria-hidden="true">glguy-config.jpg</figcaption>
</figure>

[/Erthad's xmonad.hs](/Erthad's_xmonad.hs "wikilink") (darcs 25 Aug 2008/0.7)  
mixed hotkeys config (standard+EZConfig), wmii-like keyboard behavior,

EWMH desktops, dzen integration (dzen configs see at
<http://fly.osdn.org.ua/~erthad/>)

<!-- -->

[/Gwern's Config.hs (0.4)](/Gwern's_Config.hs_(0.4) "wikilink") (old)  

[/iderrick xmonad.hs](/iderrick_xmonad.hs "wikilink") (0.8)

  
Maximize, Dynamiclog with xmobar, Custom layout (with Combo) for latex
writing (xpdf + editor + little terminal), French keyboard, Windows key
for shortcuts

<figure>
<img src="iderrick.png" title="iderrick.png" width="200"
alt="iderrick.png" />
<figcaption aria-hidden="true">iderrick.png</figcaption>
</figure>

[/lazor's xmonad.hs](/lazor's_xmonad.hs "wikilink") (0.8)  
working xmonad.hs for KDE 4.2

<figure>
<img src="screenshot-xmonad-lazor.jpg"
title="screenshot-xmonad-lazor.jpg" width="200"
alt="screenshot-xmonad-lazor.jpg" />
<figcaption aria-hidden="true">screenshot-xmonad-lazor.jpg</figcaption>
</figure>

[/leedo's xmonad.hs](/leedo's_xmonad.hs "wikilink") (0.5)  
Resizable Tall, NoBorders, dzen DynamicLog, rhythmbox control shortcuts,
windows key

<figure>
<img src="leeaylward.png" title="leeaylward.png" width="400"
alt="leeaylward.png" />
<figcaption aria-hidden="true">leeaylward.png</figcaption>
</figure>

[/Mr.Elendig's xmonad.hs](/Mr.Elendig's_xmonad.hs "wikilink") (0.7)  
Somewhat simple, but verbose config, with ResizableTall, xmobar and mpd controlls.  

<figure>
<img src="mre-ss1.png" title="mre-ss1.png" width="200"
alt="mre-ss1.png" />
<figcaption aria-hidden="true">mre-ss1.png</figcaption>
</figure>

[/nomeatas Config.hs](/nomeatas_Config.hs "wikilink") (0.4)  
modMask = mod4Mask; gnome-stuff

<!-- -->

[/nomeata’s xmonad.hs](/nomeata’s_xmonad.hs "wikilink") (xmonad 0.7)  
CycleWS to avoid changing visible workspaces on other screens, EWMH,
UpdatePointer, avoidStruts, IM for piding (on the right side),
fullscreen via toggleLayouts, no boarders,

<!-- -->

[/Ray's xmonad.hs](/Ray's_xmonad.hs "wikilink") (0.5)  
DynamicLog, custom manageHook, changed from default terminal, border
colors, prompts, and layouts. Pseudo-Haskell dzen statusbar with Greek
letters for workspace names.

<figure>
<img src="Ray-config.png" title="Ray-config.png" width="200"
alt="Ray-config.png" />
<figcaption aria-hidden="true">Ray-config.png</figcaption>
</figure>

[/Robert Manea's Config.hs and support scripts](/Robert_Manea's_Config.hs_and_support_scripts "wikilink") (0.4)  

0.4 screenshot:
<img src="rob-config.png" title="rob-config.png" width="400"
alt="rob-config.png" />

[/Robert Manea's xmonad.hs](/Robert_Manea's_xmonad.hs "wikilink") (0.8)  
Customized DynamicLog and ShellPrompt, ManageDock, some efforts to make
the colors of all components go together well

0.5 screenshot: <img src="Xmonad_shellprompt_newconf.png"
title="Xmonad_shellprompt_newconf.png" width="400"
alt="Xmonad_shellprompt_newconf.png" />

[/Remi's xmonad.hs](/Remi's_xmonad.hs "wikilink") (0.7)  
[/Remi's .xmobarrc](/Remi's_.xmobarrc "wikilink") (0.8)  
[/Remi's .xinitrc](/Remi's_.xinitrc "wikilink")  
Lots of key bindings for destkop-navigation/moving, xmonad.hs-editing,
music, next-N-windows-float-hack. xmobar integration and PerWorkspace
Layouts. And a yet-to-be-published libmpd xmobar plugin.

<figure>
<img src="Remi-xmonad-screenshot.png" title="Remi-xmonad-screenshot.png"
width="200" alt="Remi-xmonad-screenshot.png" />
<figcaption aria-hidden="true">Remi-xmonad-screenshot.png</figcaption>
</figure>

[/rtalreja's xmonad.hs](/rtalreja's_xmonad.hs "wikilink") (0.8.1)  
[/rtalreja's .conkyrcdzen](/rtalreja's_.conkyrcdzen "wikilink")  
dynamicLogWithPP with dzen, conky piped into dzen, urgency hints,
compositing, shortcuts for mpd controls.

<figure>
<img src="rtalreja-screenshot.png" title="rtalreja-screenshot.png"
width="200" alt="rtalreja-screenshot.png" />
<figcaption aria-hidden="true">rtalreja-screenshot.png</figcaption>
</figure>

[/skorpan's xmonad.hs](/skorpan's_xmonad.hs "wikilink") (0.8)  
[/skorpan's xmobarrc](/skorpan's_xmobarrc "wikilink") (0.9)  
Red/gray borders + NoBorders, EZConfig, xmobar 0.9 with workspaces,
layout, title, battery, CPU usage, memory usage, date and time.

<figure>
<img src="2009-01-25-183906_1280x800_scrot.png"
title="2009-01-25-183906_1280x800_scrot.png" width="200"
alt="2009-01-25-183906_1280x800_scrot.png" />
<figcaption
aria-hidden="true">2009-01-25-183906_1280x800_scrot.png</figcaption>
</figure>

[/sphynx's xmonad.hs](/sphynx's_xmonad.hs "wikilink") (0.7)  
Emacs-style keybindings, xmobar integration, XFT-fonts, ManageDocks,
Tabbed layout, IM layout for Pidgin and Skype configured through
PerWorkspace, Search extension for Wikipedia, translation and Google,
usage of CopyWindow to 'make window always visible', Urgency hook,
PerWorkspace usage, Scratchpad terminal, custom styles for prompt and
borders.

<!-- -->

[/twifkak's Config.hs](/twifkak's_Config.hs "wikilink") (0.4)  
[/twifkak's xmonad.hs](/twifkak's_xmonad.hs "wikilink") (0.8)  
modMask = mod4Mask; noBorders tabbed layout; keybindings for dzen,
rotview, swapworkspaces, windowbringer, and windownavigation;
urgencyhook.

<!-- -->

[/Wfarr's xmonad.hs](/Wfarr's_xmonad.hs "wikilink") (0.6)  
ResizableTall Layout using EZConfig, cycleWS, CopyWindows, and DZen to
get some cool stuff happening.

<figure>
<img src="Wfarrscreen1.png" title="Wfarrscreen1.png" width="200"
alt="Wfarrscreen1.png" />
<figcaption aria-hidden="true">Wfarrscreen1.png</figcaption>
</figure>

[/Xilon's xmonad.hs](/Xilon's_xmonad.hs "wikilink") (0.5)  
Simple and clean setup with dzen and a tray. Dzen with workspaces uses
UrgencyHook for Urgent windows.

<figure>
<img src="xilon-config.png" title="xilon-config.png" width="200"
alt="xilon-config.png" />
<figcaption aria-hidden="true">xilon-config.png</figcaption>
</figure>

## Note on uploading

[Request a haskell wiki
account](http://haskell.org/haskellwiki/HaskellWiki:New_accounts) if
needed.

To upload your config file, create some text on this page of the form:

`; [[/you xmonad.hs]](0.9)`  
`: description of your setup`

and save the page. *Note that the configs are in alphabetical order and
specify what xmonad version is required.* (It's helpful to also include
the version info somewhere in your comments.) This will create a new
page under /you into which you can paste your xmonad.hs text.

Wrap the haskell in \<haskell\> and \</haskell\> tags (the tags should
go on their own lines), to enable nice markup; add a nice category like
\[\[Category:XMonad configuration\]\], and upload.

Images can be uploaded by clicking on the 'Upload file' link, and then
referring to the uploaded image as, e.g.

`[[Image:you-config.png|center|200px]]`

which will scale the image correctly for a thumbnail.

### Modular configs

Now that xmonad supports importing local module definitions into
xmonad.hs from `~/.xmonad/lib/Path/To/Foo.hs` with `import Path.To.Foo`,
the download script below limits the usability of your uploaded config.
Till it's made smarter, if you want your modular config to be easily
downloadable, convert it into a single chunk of valid haskell between
the first pair of \<haskell\> and \</haskell\> tags (each tag on its own
line) i.e. comment the "module Foo where"s and their imports, merging
them into a single import list, (qualifying as necessary).

If this is too painful, please consider other solutions, such as
including commented links to downloadable lib module files or a
browseable vcs, or help revise the downloader script to be smart enough
to deal with a sensible method of posting such configs here.

A converter script might be useful as well.

## Downloading all configs

Sometimes one wants to download all the xmonad.hs files linked from this
page. Perhaps one simply wants to look at many versions, or perhaps one
is interested in commonalities. Regardless, here's a small script
(written by
[gwern](http://www.haskell.org/pipermail/xmonad/2009-January/007106.html)
and modified by sereven) which uses [Tagsoup](Tagsoup "wikilink") to
download the files into the current directory:

    import Control.Monad (liftM,liftM2, zipWithM_)
    import Data.List (isInfixOf, isPrefixOf)
    import Network.HTTP(getResponseBody, simpleHTTP, getRequest)
    import Text.HTML.TagSoup (parseTags, Tag(TagOpen))

    main :: IO ()
    main = do urls <- liftM extractURLs $ openURL "http://www.haskell.org/haskellwiki/Xmonad/Config_archive"
              -- urls are prefixed "/haskellwiki/", so in raws, drop 13:
              let raws = map (\x -> "http://www.haskell.org/haskellwiki/index.php?title=" ++ drop 13 x ++ "&action=raw") $ filter (isInfixOf "xmonad.hs") urls
              let hs = map (liftM2 fmap filterHaskell openURL) raws
              zipWithM_ (\x y -> writeFile x =<< y) (map ((++ ".hs") . show) [(1::Int)..]) hs

    filterHaskell :: String -> String -> String
    filterHaskell url = addLink . unlines . takeWhile (not . isPrefixOf "</haskell>") . drop 1 . dropWhile (not . isPrefixOf "<haskell>") . lines
        where addLink = (("-- " ++ (reverse . drop 11 . reverse) url ++ "\n") ++) -- add commented url less "&action=raw"


    openURL :: String -> IO String
    openURL u = getResponseBody =<< simpleHTTP (getRequest u)

    extractURLs :: String -> [String]
    extractURLs arg = [x | TagOpen "a" atts <- (parseTags arg), (_,x) <- atts, "/haskellwiki/Xmonad/Config_archive/" `isPrefixOf` x]

Make sure you have the tagsoup package installed from hackage or your
package manager, then paste the script into a file, e.g.
`get-xmconfigs.hs`, then, to download the configs into the current
directory:

`   % runhaskell get-xmconfigs`

Note that this script will *only* work on those configs which strictly
followed the above uploading guidelines, since the script makes a number
of simplifying assumptions. (Specifically: title includes the string
"xmonad.hs", it was uploaded to a subpage of this page, the `<haskell>`
tags are on their own lines, and the first pair encloses the xmonad.hs.
See gwern's [original
email](http://www.haskell.org/pipermail/xmonad/2009-January/007106.html)
for more details.)

## Module Import Popularity

Here is a script that summarizes the imports for given files saved in
your filesystem (such as copied from this wiki page using the above
script).

``` haskell
#!/usr/bin/runghc

import Data.Char ( isSpace )
import Data.List ( foldl', sortBy, stripPrefix )
import Data.Maybe ( mapMaybe )
import Data.Monoid ( mconcat )
import Data.Ord ( comparing )
import System.Environment ( getArgs )
import qualified Data.Map as M

main = do
    fs <- getArgs
    let getModName :: String -> [String]
        getModName = map (takeWhile (\x -> not $ isSpace x || x == '('))
                    . mapMaybe (mconcat $ map stripPrefix ["import qualified ","import "])
                    . lines
    xs <- mapM (fmap getModName . readFile) fs
    putStr . unlines . map show . sortBy (comparing snd) . M.toList
    		. foldl' (\m k -> M.insertWith (+) k 1 m) M.empty
    		. concat $ xs
```

Running

``` haskell
$ runghc TheAboveFile.hs path/to/config/archive/files/*.hs
```

Lists popularities like:

``` haskell
("XMonad.Layout.NoBorders",40)
("XMonad.Hooks.DynamicLog",43)
("XMonad.Util.Run",44)
("XMonad.Hooks.ManageDocks",45)
("Data.Map",53)
("XMonad.StackSet",53)
("XMonad",63)
```