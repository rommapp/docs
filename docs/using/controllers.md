---
title: Controllers
description: Browse with a gamepad and test that it works
---

# Controllers

The whole web UI can be used with a gamepad. Connect one, press any button to wake it up, and it works alongside your mouse, keyboard or touchscreen.

## Controller buttons

| Button                 | Action                                  |
| ---------------------- | --------------------------------------- |
| D-pad or left stick    | Move around                             |
| A / ✕                  | Select                                  |
| B / ○, or Back / Share | Close what's open, or go back a page    |
| Start / Options        | Open the user menu                      |
| LB / L1 and RB / R1    | Go to the previous or next main section |

While a game is running, these actions are off and the game's player reads the controller instead.

## Testing a controller

Open `/controller-debug` on your server to see what the browser receives from your controller. The page shows:

- Every connected controller, with its sticks, triggers and buttons responding as you press them
- Which input type is active (mouse, keyboard, touch or gamepad)
- The key events the page receives, marked as either real key presses or ones generated from the controller

Button actions are off on this page, so you can press everything without leaving it. To leave with the controller, hold B / ○ or Back / Share for a moment.

## Troubleshooting

- **The controller isn't listed.** Browsers hide a controller until you press one of its buttons with the page in focus. Some browsers, such as Firefox, also only allow controllers on pages served over HTTPS. If neither helps, check that your operating system detects it.
- **The wrong buttons light up.** The browser doesn't recognise the controller's layout. Each controller's entry says which mapping the browser reports, and anything other than `standard` can put buttons in the wrong place.
- **It works on the test page but not in a game.** The connection is fine, so look at the player's own controls (see [In-Browser Play troubleshooting](../troubleshooting/in-browser-play.md#controls-do-nothing)).
