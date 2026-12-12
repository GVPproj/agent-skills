---
name: drive-firefox
description: Drive an existing local Firefox window on Linux/X11 to reproduce UI issues, inspect screenshots, and compare visible animation timing. Use when the user wants to test their actual Firefox session, not a headless substitute.
---
# Drive Firefox

Use the user's real tab, viewport, zoom, and graphics stack. Scope actions to the requested page and interaction. Do not enumerate browsing history, capture the whole desktop, copy clipboard contents, or launch remote debugging on the user's profile. Ask before submitting forms, changing settings, or navigating away from unsaved work.

1. Check `printf '%s %s\n' "$XDG_SESSION_TYPE" "$DISPLAY"`, `command -v wmctrl xdotool xwininfo import`, and `xdpyinfo >/dev/null`. On native Wayland, macOS, or an inaccessible display, stop: offer a user-recorded clip or local Firefox Profiler export instead of disabling security controls. Do not assume XWayland can see a native Firefox window.
2. List candidates with `wmctrl -lx | grep -i firefox`. Match the requested page; ask if ambiguous. Set `win` to its hex window ID and `out=$(mktemp -d)`. Remember the starting page. Activate with `wmctrl -ia "$win"`, then verify `xdotool getactivewindow` numerically equals `$((win))`. Pause if the user changes focus.
3. Get geometry with `xwininfo -id "$win"`. Capture the **target window only**: `import -window "$win" "$out/window.png"`. Read the PNG with Pi's image reader. For later samples crop to page content. Inspect at native resolution or convert preview coordinates back to original pixels. Offscreen or obscured regions are unreliable. Never reuse coordinates from another run.
4. Use window-relative coordinates: `xdotool mousemove --window "$win" "$x" "$y"`. Verify focus again immediately before `xdotool click 1`. Confirm the resulting title and page screenshot before continuing. Remeasure after scrolling, resizing, opening DevTools, or switching pages. Keep shell variables in the same invocation or explicitly set them again.

## For animation and performance

- Pick a repeatable round trip and capture a baseline before editing. For a short clip, choose an unobscured page-content rectangle using **absolute screen coordinates**, excluding browser chrome, other windows and panels. With numeric `W`, `H`, `X`, `Y` and a private output directory:
  ```sh
  ffmpeg -nostdin -loglevel error -f x11grab -draw_mouse 0 -framerate 60 \
    -video_size "${W}x${H}" -i "${DISPLAY}+${X},${Y}" -t 4 "$out/nav.mkv" &
  recorder=$!
  # Trigger the verified interaction while recording.
  wait "$recorder"
  ```
- Compare consecutive frames in a region that actually changes; exclude cursors, hover states, clocks, and media. Report the number of visible updates, the gaps between them, route, and capture rate. A single jump is not a smooth animation. Captured updates are not browser FPS.
- Change one variable and repeat the same route at the same zoom. Confirm with recording off (e.g. Firefox Profiler Graphics preset) before attributing time to rendering vs page loading. Keep profiles local; ask before sharing.
- Restore the starting page and any temporary instrumentation; close only tools you opened. Remove unnecessary captures, and report retained artifact paths, measurements, and what remains uncertain.
