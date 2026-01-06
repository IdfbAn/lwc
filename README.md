# LWC Wayland Compositor

LWC Wayland Compositor (LWC) is a Wayland compositor that is a fork of
[TinyWL](https://gitlab.freedesktop.org/wlroots/wlroots/-/tree/master/tinywl). It will address the limitations listed
[here](https://gitlab.freedesktop.org/wlroots/wlroots/-/tree/master/tinywl#limitations) and will also
have some other changes, the main user-facing one being a simple menu.

## Building

Simply install the dependencies:
* wlroots 0.19
* wayland-protocols

And run `make`.

## Running

In an existing Wayland or X11 session, LWC will open a Wayland or X11 window respectively to act as a virtual display.
You can then open Wayland windows by setting `WAYLAND_DISPLAY` to the
value shown in the logs. You can also run LWC from a TTY.

In either case, you will likely want to specify `-s [cmd]` to run a command at
startup, such as a terminal emulator. For now, this is necessary to start any new
programs from within the compositor, as LWC currently does not support any custom
keybindings, nor a menu. LWC currently supports the following keybindings:

* `Alt+Escape`: Terminate the compositor
* `Alt+F1`: Cycle between windows

## Directory structure
* `core`: The original features of TinyWL. Originally meant to be split into multiple files but I kept getting stupid issues
* `extra`: The features added by this fork that address TinyWL's limitations (future)
* `menu`: The menu of LWC (future)
