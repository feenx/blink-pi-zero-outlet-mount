# Blink Sync Module 2 and Pi Zero 2 W outlet mount

A one-piece bracket that hangs below a USB wall charger. The Blink sits on the left and the Pi in its Flirc Zero case sits on the right. Both slide into side rails and rest on bottom stops.

![Outlet bracket with charger collar, two cradles and cable clips](images/bracket.png)

[3MF](print/Outlet%20Mount.3mf) · [STL](print/Outlet%20Mount.stl) · [Editable Blender model](source/Slim%20mount.blend) · [Fit tests](tests/)

## Check fit before printing

The Blink and the revised **72.6 mm** Flirc rail opening passed physical fit tests. The charger collar is sized for an example body about 30.6 × 21 mm. Check the collar on your unplugged charger with the separate charger test. Keep the prongs completely clear. Only use the mount if the plug seats fully and the charger holds securely.

Download [Adjust fit.html](source/Adjust%20fit.html) and open it locally for sizing adjustments. The Blender model also includes shape keys. A value of +1 adds 1 mm to the corresponding dimension.

## Print and assemble

Print one of the two model files at 100% with the flat back on the bed. The PETG slicing setup used a 0.4 mm nozzle, 0.20 mm layers, three walls, 15% gyroid infill and no supports.

With the bracket unplugged and off the wall, depress the upper catches toward the back. Slide the devices down to the stops and check that the catches lift back into place. Face the Blink power port left and the Pi connectors down.

## Cable routing

The Blender cable mockup shows an earlier straight charger plug. The intended setup uses 90° plugs at both ends of both leads. Route the Blink power lead upward through the left clip. Route the Blink USB-A lead right toward the Pi and the Pi Micro-B lead left through the lower clip. The clips target round 3.0–3.4 mm jackets.

Check plug direction on the actual hardware. The charger fit, final cable lengths and ability of the Blink USB port to power or communicate with the Pi remain unverified.
