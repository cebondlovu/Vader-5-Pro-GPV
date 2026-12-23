# Vader 5 Pro GPV skin

A realistic black-and-gold Flydigi Vader 5 Pro skin for Gamepad Viewer, based on the supplied product reference.

## Use in GPV 2 Beta

Select **Custom CSS URL** and paste:

https://raw.githubusercontent.com/cebondlovu/Vader-5-Pro-GPV/main/vader-5-pro.css

[Edit the configured Vader 5 pro overlay](https://beta.gamepadviewer.com/gamepads/DgKQWaoBaD)

[Open the OBS overlay](https://overlay.gamepadviewer.com/gamepad/DgKQWaoBaD)

## OBS

Add the overlay URL as a Browser Source. Set width **750** and height **531**. The artwork has a transparent background.

## Artwork and animation

The shell uses transparent photographic-style artwork edited from the user's reference. The two thumbstick caps are separate CSS layers sampled from the complete controller image, so GPV can move them above the sockets.

ABXY, D-pad, stick clicks, bumpers, triggers and menu/guide controls use gold input highlights. GPV supplies the actual input events; this repository does not install drivers or remapping software.

C and Z appear in the artwork. Independent C/Z and rear-button detection is not implemented by this CSS; those inputs depend on what the controller mode/browser exposes and GPV supports.

The disconnected preview shows the complete controller for layout inspection. Live controller input still needs to be checked on the user's device.

## Caching

Raw GitHub URLs can be cached. An immutable commit URL can be used in GPV when immediate updates are required; switch to the next revision URL after future updates.

This is an unofficial community skin, not affiliated with Flydigi or Gamepad Viewer.
