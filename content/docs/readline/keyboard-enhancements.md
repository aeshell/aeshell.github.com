---
date: '2026-11-28T12:00:00+01:00'
draft: false
title: 'Keyboard Enhancements'
weight: 23
---

Ask the terminal for disambiguated key reports so Ctrl+I stops looking like Tab and Shift+Enter stops looking like Enter. The terminal then reports ambiguous keys as `CSI u` sequences instead of legacy bytes, which unlocks bindings that are impossible in the legacy encoding.

## Usage

```java
TerminalFeatures features = connection.terminal();
if (features.supportsProgressiveKeyboard()
        && features.enableProgressiveKeyboard()) {
    // ... session runs with disambiguated keys ...
    features.disableProgressiveKeyboard();
}
```

Closing the connection pops the enhancement again, so an explicit disable is only needed when you want to restore the legacy encoding mid-session.

## How It Works

The feature uses the [kitty progressive keyboard protocol](https://sw.kovidgoyal.net/kitty/keyboard-protocol/):

- Enabling pushes an enhancement entry with `CSI = 1 ; 2 u` — disambiguate-only, so flags another application may have pushed survive.
- Disabling pops one entry with `CSI < u`.
- While enabled, the terminal reports ambiguous keys as `CSI u` sequences: Ctrl+I arrives as `CSI 105 ; 5 u` instead of the Tab byte, Shift+Enter as `CSI 13 ; 2 u` instead of the Enter byte.

Support is probed, not assumed: terminal detection asks the terminal which enhancement flags it implements, and only terminals reporting the disambiguate flag are pushed. `supportsProgressiveKeyboard()` is false when:

- detection has not run (there is no probed bitmask to consult),
- the terminal did not report the disambiguate flag,
- the connection is remote, or
- a multiplexer (tmux, screen) stands between the bytes and the terminal.

## With Readline

Disambiguated alternates (`Key.CTRL_I_2`, `Key.SHIFT_ENTER`, ...) are bound to the same actions as their legacy twins, so behavior is identical until a user rebinds them — rebinding is exactly what the feature unlocks. Control characters keep their signal behavior: Ctrl+C and friends still raise `INT`/`QUIT` rather than arriving as input.

Note that keys whose control codes were remapped with `stty` (for example `stty intr ^X`) keep the legacy behavior.
