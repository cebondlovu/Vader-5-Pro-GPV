# Vader 5 Pro GPV skin

Flydigi Vader 5 Pro custom CSS skin for Gamepad Viewer, using embedded SVG artwork.

## GPV 2 Beta

Select **Custom CSS URL** as the GamePad skin and paste this URL into the Custom CSS URL field:

https://raw.githubusercontent.com/cebondlovu/Vader-5-Pro-GPV/main/vader-5-pro.css

Paste the URL, rather than the stylesheet source or the GitHub file page.

## Classic Gamepad Viewer and OBS

[Open the skin](https://gamepadviewer.com/?p=1&css=https%3A%2F%2Fraw.githubusercontent.com%2Fcebondlovu%2FVader-5-Pro-GPV%2Fmain%2Fvader-5-pro.css)

Use this viewer URL as an OBS Browser Source at **750 x 560**. The skin background is transparent. Change `p=1` to the player number of your connected controller when necessary.

## Inputs

This stylesheet styles GPV's standard controller elements: ABXY, D-pad, sticks and stick clicks, bumpers, triggers, View/Menu and Guide. GPV supplies the actual input events.

C and Z are currently static artwork. This CSS alone does not add independent input detection for C/Z, rear paddles or other extra buttons. Their availability depends on what the controller mode and browser expose, as well as GPV's mapping support.

## Updating

Edit `vader-5-pro.css` on `main`. Allow for caching before refreshed styles appear.

This is an unofficial community skin and is not affiliated with Flydigi or Gamepad Viewer.
