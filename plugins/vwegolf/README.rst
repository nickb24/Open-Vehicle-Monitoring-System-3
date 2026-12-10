===============================
VW e-Golf: Dashboard web plugin
===============================

**Remote climate and window heating for the VW e-Golf (VWEG), plus battery health and a status overview**

- :download:`vwegolf-climate.htm`

Requires the VWEG vehicle module with BatteryControl climate support (the ``xvg windowheat`` and
``xvg charge profile`` commands). Car state, door locks, windows, sidelights and battery health need
newer VWEG firmware; without it those fields show "–".

--------
Features
--------

- **Readiness strip:** SOC, 12V voltage, 12V charging, plug state, parked time, car state
  (asleep / awake / charging / on, with the reason). The 12V value turns red on a 12V alert.
- **Climate:** start/stop remote climate (``climatecontrol on|off``) with cabin, target and outside
  temperatures, BCU climate mode and state, and battery draw.
- **Target temperature:** 15.5–30.0 °C slider; "Save to car" writes charge profile 0
  (``xvg charge profile set 0 temp <°C>``), the same value the MIB shows.
- **Window heating:** front, rear or both (``xvg windowheat on|off front|rear|both``).
- **Vehicle status:** read-only cards for vehicle (incl. per-door locks, window positions,
  sidelights), HV battery (incl. state of health, capacity in Ah, battery variant 190 / 300),
  charging and module metrics.
- **Read battery data:** ``xvg obd read``, or ``xvg obd read wake`` after confirmation when the car
  is asleep. Needs ``config set xvg obd.enable yes``; the button only appears on firmware with
  battery health. The command returns at once; the values follow within seconds, or about a minute
  when the car has to be woken.
- **Last command:** the command sent and the module's reply; refusals ("another command is in
  progress", "Not read: …") are highlighted.
- **Details (debug):** raw BCU climate, charge and plug metrics, car state reason, battery variant
  source and BMS mode, and a switch that shows the metric name under each value.

Opening the page never wakes the car: all status comes from metrics the module already has. When the
car is asleep (``v.e.awake`` = no), every button asks for confirmation before sending a command that
wakes it. "Read battery data" decides asleep by the car state (``xvg.v.state`` = off), the same rule
the module uses.

------------
Installation
------------

1. Save :download:`vwegolf-climate.htm` to your computer.
2. In the OVMS web UI open Config → Web Plugins, add an entry named ``vwegolf-climate`` of type
   Page, save the list, then click its Edit button. Recommended setup:

  - Page:          ``/usr/vwegolf-climate``
  - Label:         e-Golf Dashboard
  - Menu:          Vehicle
  - Authorization: Cookie

3. Paste the file content into the editor and save. The page appears in the Vehicle menu.

To update, open the same entry's editor and paste the new version.

-----
Notes
-----

- Climate and window heating commands are fire-and-forget: the reply only says the request was
  accepted. The status pills and badges update as the BCU reports, roughly every 13 s while awake.
- Right after a module restart, door locks show "unlocked" until the car has reported them.
- The target temperature write blocks while the car wakes and answers (up to about 22 s).
- Scheduled climate preconditioning needs a firmware change (registering the framework's
  precondition schedule page) and is not part of this plugin.
