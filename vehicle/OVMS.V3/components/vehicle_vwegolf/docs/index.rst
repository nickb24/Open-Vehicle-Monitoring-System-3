
=========
VW e-Golf
=========

Vehicle Type: **VWEG**

This vehicle type supports the VW e-Golf.
Connection is made via the J533 gateway module, preferably using a harness
adapter that plugs into the existing connector.

-------
Adapter
-------

The adapter connects to the J533 gateway harness connector, giving access to
the Comfort CAN (KCAN) and Powertrain CAN (FCAN) buses.  While the car is
awake, everything the module reads arrives on KCAN: the J533 gateway rebroadcasts
the powertrain/HV frames (VIN, gear selector, SoC, pack current/voltage, speed)
onto KCAN.  During AC charging the car lets KCAN sleep, so the module also
listens on FCAN (listen-only, it never transmits there) and uses it only while
KCAN is silent, see `Charging While KCAN Sleeps`_.

The adapter extends the car harness — pins are connected straight through,
with the CAN pairs run as twisted pair (e.g. from CAT6 cable).  The
connector part number is VW 8E0972420 (buy both male and female).

.. image:: j533_to_ovms.svg

.. image:: adapter.jpg
    :width: 480px

------------
Installation
------------

Installation does not require removal of any trim pieces.
The J533 gateway module is located under the steering wheel, above the pedals.
Position yourself face-up under the dashboard — you should see the gateway
module with its red connector from there.

.. image:: installing_position.jpg
    :width: 480px

.. image:: gateway.jpg
    :width: 480px

Unplug the red connector, plug in the adapter, connect the OVMS module to the
adapter, and tuck it somewhere in the dashboard.

-------------------
Basic Configuration
-------------------

After selecting the VW e-Golf vehicle module, data should start flowing in
once the car is awake.

----------------
Support Overview
----------------

=========================== ==============
Function                    Support Status
=========================== ==============
Hardware                    Any OVMS v3 (or later) module. Vehicle support: 2014–2020
Vehicle Cable               Harness adapter for J533 gateway module (see above)
GSM Antenna                 1000500 Open Vehicles OVMS GSM Antenna (or compatible)
GPS Antenna                 1020200 Universal GPS Antenna (or compatible)
SOC Display                 Yes
Range Display               Yes
Cabin Pre-heat/cool Control Yes
GPS Location                Yes (decoded from KCAN frame 0x486)
Speed Display               Yes
Temperature Display         Yes (see list of metrics below)
BMS v+t Display             Yes, with the OBD diagnostics, while charging (see below)
TPMS Display                No
Charge Status Display       Yes
Charge Interruption Alerts  No
Charge Control              Charge-current limit, start/stop (see below)
Lock/Unlock Vehicle         No
Valet Mode Control          No
12V Charging Status         Yes (``v.e.charging12v``, see below)
Doors, Windows, Lights      Doors, locks, window positions, bonnet, side lights (see below)
Others
=========================== ==============

-------------------
12V Charging Status
-------------------

* ``v.e.charging12v`` is set while the DC-DC converter charges the 12V battery. The e-Golf has no alternator, so
  this is whenever the HV system is up: the HV-system-active bit of KCAN frame 0x187 (bit 15, ``HV_Bordnetz_aktiv``
  of ``Motor_EV_01`` in opendbc), HV charging in progress, or remote climate running. It clears when KCAN goes silent
* OVMS Power Management (``power`` config) relies on this metric to tell whether the 12V battery is being charged

---------
Car State
---------

OVMS works out the car's state from what it sees on the buses; it sends nothing for this.

=========================== ==========================================================================
Metric                      Meaning
=========================== ==========================================================================
``xvg.v.state``             ``off`` (asleep, no bus traffic), ``awake``, ``charging``, ``on`` (ignition on)
``xvg.v.state.reason``      What the state is based on, e.g. ``ignition on``, ``charging, FCAN (KCAN asleep)``
=========================== ==========================================================================

* ``charging`` and ``on`` are entered once their evidence has held for 30 s, and left at once
* ``v.e.aux12v`` is on while the state is not ``off``

---------------
Battery Variant
---------------

The e-Golf was built with two battery packs: the "190" (24.2 kWh, 75 Ah, model years 2014–2016) and the "300"
(35.8 kWh, 111 Ah, model years 2017–2021). Battery health values (state of health, charge cycles) depend on which
one is fitted. OVMS works it out from the VIN, which the car sends on the comfort bus; it sends nothing for this.

* VINs with the e-Golf code in characters 4–8 (North America: ``PP7AU`` / ``KP7AU`` = 190, ``PR7AU`` / ``KR7AU``
  = 300) name the pack directly
* Other VINs (``ZZZAU``) give the model year: 2014–2016 = 190, 2018–2021 = 300. Model year 2017 covers both packs,
  so the variant stays unknown; set it yourself: ``config set xvg variant 190`` or ``config set xvg variant 300``
* With the OBD diagnostics on (see `OBD Diagnostics (optional)`_), a battery health read that measures more than
  80 Ah proves a 300 (a 190 has 75 Ah when new). This is stored and wins over the VIN, so a model year 2017 car is
  detected too. A lower capacity proves nothing (a worn 300 can measure less).
* An explicit setting is never overridden; ``config set xvg variant auto`` (the default) returns to detection
* The last detected variant is kept (``xvg variant.detected``), so it is known after a module restart before the car
  sends its VIN again

=========================== ==========================================================================
Metric                      Meaning
=========================== ==========================================================================
``xvg.b.variant``           Battery variant: 190, 300, or 0 = unknown
``xvg.b.variant.source``    Where it comes from: ``config``, ``VIN``, ``VIN model year``, ``capacity``,
                            ``stored``, ``unknown``
=========================== ==========================================================================

--------------------------
OBD Diagnostics (optional)
--------------------------

OVMS can read battery and charging values from the car's control units over the diagnostic CAN bus (the bus of the
OBD socket). It only reads: it never writes, codes, adapts or clears fault codes.

* Off by default. To enable: ``config set xvg obd.enable yes``
* Needs the diagnostic CAN of the J533 gateway connected to the OVMS can1 (DB9 pin 7 CAN-H, pin 2 CAN-L)
* OVMS reads automatically only while the car is charging. It reads nothing on its own while you drive (only if you
  run one of the read commands below), and it never wakes the car by itself. It switches can1 on for the reading
  and off again afterwards
* You can also read on request (see `Commands`_); only the ``wake`` option wakes a sleeping car
* A tester at the OBD socket (OBD dongle, VCDS, OBDeleven, a workshop's ODIS) shares the bus with OVMS. OVMS stops its
  requests while it sees one, until 10 minutes after the tester's last request
* Before you send diagnostic requests yourself on can1 (e.g. ``obdii can1 request ...`` in the OVMS shell), run
  ``xvg obd pause``, and ``xvg obd resume`` afterwards
* If can1 reports errors, OVMS stops using it until the car has been asleep

While the car charges, OVMS reads:

================================================ ======================================================
When                                             What
================================================ ======================================================
Every minute                                     Battery management mode and the energy into the
                                                 battery; on AC also the charging values (mains side)
5 minutes into a charge, at most every 12 hours  Battery health, lifetime counters, parked time,
                                                 capacity history, insulation and current limits
5 minutes into a charge, then every 10 minutes   All cell voltages and module temperatures
================================================ ======================================================

Commands
^^^^^^^^

============================== ==========================================================================
Command                        What it does
============================== ==========================================================================
``xvg obd status``             Whether OVMS reads, and if not, why; the latest values and the last read
``xvg obd read``               Reads the battery data now: battery health, counters, parked time, history,
                               insulation, current limits and cells. The car must be charging, switched on
                               or awake
``xvg obd read wake``          The same, and wakes a sleeping car for it. The car is held awake until the
                               reading is done (at most a minute) and then left to sleep again. At most once
                               every 15 minutes, and not while the 12V battery alert is on
``xvg obd ident [wake]``       Reads the part numbers of the control units (see `Control Unit
                               Identification`_)
``xvg obd pause`` / ``resume`` Stops / resumes all requests. A pause lasts until ``resume``, a module
                               restart or a vehicle module reload
============================== ==========================================================================

The result of a read appears after a few seconds in the log and in ``xvg obd status`` ("Read (command)").

Battery Health
^^^^^^^^^^^^^^

=============================== =========================================================================
Metric                          Meaning
=============================== =========================================================================
``v.b.soh``                     State of health in %: the precise value while it is at most 6 months old,
                                else the estimate
``v.b.cac``                     Battery capacity in Ah (new: 75 Ah for the 190, 111 Ah for the 300)
``xvg.b.soh.vw``                Estimated state of health: capacity / capacity when new
``xvg.b.soh.precise``           Precise state of health from the last measurement (see below)
``xvg.b.soh.precise.date``      Date it was read
``xvg.b.soh.source``            Which value ``v.b.soh`` shows, and why
``xvg.b.c.cap``                 Capacity of each of the 88 cell groups in Ah
``xvg.b.c.soh``                 The same in % of the capacity when new
=============================== =========================================================================

* The state of health needs the battery variant (see `Battery Variant`_). While it is unknown, only the capacities
  are shown
* The precise value only exists after a measurement procedure, see `Getting the Precise State of Health`_. It stays
  shown with its date until a newer one is read
* A failed automatic read is tried once more 10 minutes later in the same charge

OVMS stores a few values in the ``xvg`` config: the detected battery variant, the last precise state of health, the
time of the last read and a short car identifier from the VIN. When the module is moved to another car, these are
cleared as soon as it sees the new car's VIN.

Getting the Precise State of Health
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The battery management system provides the precise state of health only after a full charge from a nearly empty
battery, with a rest before and after it. These steps follow VW's preparation for its dealer tests "Battery Health
Quicktest" and "Battery Health Status" (supplementary information to service bulletin 2071535):

1. The battery must be warmer than 10 °C (outside temperature above 5 °C)
2. Drive until the charge level is as low as possible, ideally below 5 % (VW asks for below 10 %)
3. Lock the car and wait 60 minutes, with the key at least 20 yards (about 18 m) away from the car
4. Charge in one go, without interrupting the charge, ideally to 100 % (VW asks for at least 90 %)
5. Lock the car and wait 60 minutes again, with the key away
6. Read the value with ``xvg obd read wake``

* The value is shown in ``xvg.b.soh.precise`` with its date, and ``v.b.soh`` shows it for 6 months (after that,
  the estimate again). The battery management system drops the value again later, so read it soon after the
  procedure; OVMS keeps the last one
* If ``xvg obd status`` still shows "Precise SOH: no value read yet", the conditions were not met. After a long time
  without such a charge, it may take two or three rounds
* Don't wake the car during the two waits: no remote climate, charge commands or ``xvg obd read wake``. OVMS itself
  does not wake the car

Lifetime Counters
^^^^^^^^^^^^^^^^^

These counters come with the battery health read and are kept over a module restart.

========================================== =================================================================
Metric                                     Meaning
========================================== =================================================================
``v.b.energy.recd.total``                  Energy into the battery since new, in kWh (charging and
                                           recuperation)
``v.b.energy.used.total``                  Energy out of the battery since new, in kWh
``v.b.coulomb.recd.total``                 Charge into the battery since new, in Ah
``v.b.coulomb.used.total``                 Charge out of the battery since new, in Ah
``xvg.b.cycles``                           Full charge cycles: energy out of the battery / battery size in
                                           kWh (24.2 for the 190, 35.8 for the 300)
``xvg.b.consumption.avg``                  Average consumption since new in kWh/100 km: energy out of the
                                           battery, less what recuperation put back, per km driven. It
                                           includes heating and all other use, but no charging losses
``xvg.b.energy.share.regen``               Share of the energy into the battery from recuperation, in %
``xvg.b.energy.share.ac`` / ``.ccs``       The same from AC and from DC (CCS) charging
``xvg.b.time.charged.ac`` / ``.dc``        Hours of AC and of DC charging since new
``xvg.b.contactor.hv`` / ``.ccs``          How often the main contactors and the DC charging contactors have
                                           switched
========================================== =================================================================

While the car charges, the energy totals are updated every minute.

Charging Values
^^^^^^^^^^^^^^^

While the car charges on AC, OVMS reads the charger every minute and shows the mains side:

=============================================== ============================================================
Metric                                          Meaning
=============================================== ============================================================
``v.c.voltage`` / ``current`` / ``power``       Mains voltage, current and power (with two phases, the
                                                current is the sum of both)
``xvg.c.ac.u1`` / ``u2`` / ``i1`` / ``i2``      Voltage and current per phase
``xvg.c.ac.p``                                  Mains power in kW
``v.c.efficiency``                              Power into the battery / mains power, in %. Everything the
                                                car uses while charging counts as a loss, e.g. the cabin
                                                climate
``v.c.kwh``                                     Energy into the battery during this charge, from the battery
                                                management's own counter
``v.c.kwh.grid`` / ``v.c.kwh.grid.total``       Energy from the mains during this charge / in total
``v.c.temp``                                    Charger coolant temperature
``xvg.c.temp.socket.ac`` / ``.dc``              Temperatures of the charge socket's AC and DC contacts
``xvg.c.source``                                Where ``v.c.voltage`` / ``current`` / ``power`` come from:
                                                ``mains`` or ``pack`` (battery side)
=============================================== ============================================================

* During DC charging, and with the diagnostics off, ``v.c.voltage`` / ``current`` / ``power`` show the battery side
  (what goes into the battery). The DC charger itself is not read
* If no mains reading arrives for 2.5 minutes (e.g. while another tester is connected), the battery side is shown
* ``v.c.kwh`` and ``v.c.kwh.grid`` are only counted with the diagnostics on

Cells and Modules
^^^^^^^^^^^^^^^^^

The battery has 88 cell groups (three cells in parallel each) in 27 modules. OVMS reads all cell group voltages and
module temperatures while charging and with ``xvg obd read``. They appear in the standard cell metrics
(``v.b.c.voltage``, ``v.b.c.temp`` and their minimum, maximum and deviation, ``v.b.p.voltage.min`` / ``max``,
``v.b.p.temp.min`` / ``max`` …), in ``bms status`` and on the web page *Battery Monitor* (vehicle menu).

=============================================== ============================================================
Metric                                          Meaning
=============================================== ============================================================
``xvg.b.cell.delta``                            Spread between the highest and the lowest cell group in V
``xvg.b.cell.max.num`` / ``min.num``            Number of the highest / lowest cell group
``xvg.b.module.max.num`` / ``min.num``          Number of the warmest / coldest module
=============================================== ============================================================

* Alerts: OVMS warns when a cell group is more than 20 mV away from the average (alert at 30 mV), and a module more
  than 2 °C (alert at 3 °C), in addition to the normal spread. The settings are in the ``vehicle`` config:
  ``bms.dev.voltage.warn`` / ``alert``, ``bms.dev.temp.warn`` / ``alert``, ``bms.alerts.enabled``. The voltage
  check starts after five readings (about 50 minutes of charging after a module restart)
* The battery has no liquid cooling, so some modules get a few degrees warmer than the others while charging,
  depending on where they sit in the pack. If that causes temperature alerts, raise the limit, e.g.
  ``config set vehicle bms.dev.temp.alert 5``
* The bars on the Battery Monitor page show each value's range since the statistics were last reset (a module
  restart or "Reset min/max" on the page), so after a charge they span the whole charge
* Which cell groups belong to which module is not known

Capacity History
^^^^^^^^^^^^^^^^

The battery management system records the capacity of each module once a quarter (every 91 days) since the battery
was built. It has room for 40 quarters (10 years).

=============================================== ============================================================
Metric                                          Meaning
=============================================== ============================================================
``xvg.b.hist.cap.mod.01`` … ``.27``             Capacity of each module per quarter in Ah, oldest first
``xvg.b.hist.soh.mod.01`` … ``.27``             The same in % of the capacity when new (needs the battery
                                                variant)
``xvg.b.hist.cap.min`` / ``max``                Lowest / highest module per quarter, in Ah
``xvg.b.hist.steps``                            Number of quarters recorded so far
``xvg.b.hist.first``                            Number of leading quarters with the same value in every
                                                module (see below)
=============================================== ============================================================

* The values are shown as the battery stores them. The first quarters may hold the same value in every module (or
  0): they look like starting values rather than measurements. ``xvg.b.hist.first`` says how many there are, which
  is also the position of the first measured value in the lists (counted from 0)
* The number of quarters times 91 days gives a rough age of the battery
* It is not known what the battery does when all 40 quarters are filled. To keep the history beyond that, record
  the metrics outside the car, e.g. with MQTT and Home Assistant
* The history is not kept over a module restart; it is read again in the next charge or with ``xvg obd read``

Parked Time
^^^^^^^^^^^

The battery management system counts how long the car has stood still, split into 6 charge-level bands and
8 temperature bands.

=============================================== ============================================================
Metric                                          Meaning
=============================================== ============================================================
``xvg.b.time.parked``                           Total time parked since new, in days
``xvg.b.time.parked.full``                      Time parked in the highest charge-level band (VW's battery
                                                report calls it "idle time fully charged")
``xvg.b.time.parked.full.share``                The same in % of the total
``xvg.b.time.parked.empty``                     Time parked in the lowest charge-level band
``xvg.b.time.parked.cold`` / ``.hot``           Time parked in the three coldest / the three warmest
                                                temperature bands
``xvg.b.time.parked.state``                     All 48 counters in days (charge-level band changing fastest)
=============================================== ============================================================

* The band limits are not documented. The highest band seems to start above 90 %. "Cold" and "hot" use the limits
  assumed for the VW e-Up (below 0 °C, above 30 °C), which may not be exact
* VW's battery report can show a total idle time smaller than the time fully charged (a share above 100 %).
  ``xvg.b.time.parked`` is the sum of the battery's own counters and does not have that problem
* ``parked``, ``full`` and ``full.share`` are kept over a module restart; the others come with the next read
* Each read writes all 48 counters to the log in hours, with the charge level and battery temperature at that
  moment, so two reads show which bands the time in between went to

Insulation and Current Limits
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

=============================================== ============================================================
Metric                                          Meaning
=============================================== ============================================================
``xvg.b.insulation.sys.pos`` / ``sys.neg``      Insulation resistance of the high-voltage system outside the
                                                battery, plus and minus side, in kΩ
``xvg.b.insulation.bat.pos`` / ``bat.neg``      The same for the battery
``xvg.b.insulation.min``                        The lowest of the four
``xvg.b.limit.charge`` / ``.discharge``         Current the battery management allows now for charging /
                                                discharging, in A
``xvg.b.limit.charge.pred``                     The battery management's "predictive" charge limit, in A
``xvg.b.limit.discharge.pred``                  Its "predictive" discharge limit, in A
=============================================== ============================================================

* The battery's own monitor measures the insulation. Healthy values are in the megohm range; insulation rules for
  electric vehicles ask for at least about 40 to 200 kΩ for a battery of this voltage. 10210 kΩ appears to be the
  highest value the car reports
* OVMS sends no alert on these values: the car checks the insulation itself and reports a fault
* The values are a snapshot from the start of a charge or from ``xvg obd read``; the current limits change during
  a charge (they get lower as the battery fills). The metrics are marked stale an hour after the read

Control Unit Identification
^^^^^^^^^^^^^^^^^^^^^^^^^^^

``xvg obd ident`` reads the software part number, software version and hardware part number of the battery
management (J840), the charge manager (J966), the charger (J1050) and the gateway (J533). The result is written to
the log and shown in ``xvg obd status`` under "Control units"; there are no metrics. It is useful for bug reports and
to see whether a workshop updated the software. For a complete list of the car's control units, use a diagnostic
tool such as OBDeleven or VCDS.

-------------------------
Doors, Windows and Lights
-------------------------

All read from the comfort bus while the car is awake. The values are kept while the car sleeps (windows and locks
cannot change then).

================================ =========================================================================
Metric                           Meaning
================================ =========================================================================
``v.d.fl`` … ``v.d.rr``          Door open (standard metrics), ``v.d.trunk`` tailgate, ``v.d.hood`` bonnet
``v.e.locked``                   All doors locked (key fob, keyless entry or central-lock button)
``xvg.v.d.lock.fl`` … ``rr``     Door locked, per door
``xvg.v.d.window.fl`` … ``rr``   Window position in % open (0 = closed, 100 = fully open, -1 = not seen yet)
``xvg.v.e.sidelights``           Light switch in the side-light position
``xvg.v.rhd``                    Steering side reported by the car: ``yes`` = right-hand drive
================================ =========================================================================

* The car's unlock setting (infotainment menu: all doors, single door or vehicle side) decides which doors a key
  fob press or a door handle unlocks, and on a car locked from inside a door's inside handle unlocks only that
  door. Each door reports its own lock state: the per-door lock metrics show which doors are unlocked, and
  ``v.e.locked`` reads ``no`` as soon as one door is unlocked
* Left / right: the car reports doors, windows and locks per driver / passenger side. OVMS maps them to left / right
  using ``xvg.v.rhd``. Verified on a left-hand-drive car and on a right-hand-drive car (UK); please report
  anything shown on the wrong side in a
  `GitHub issue <https://github.com/openvehicles/Open-Vehicle-Monitoring-System-3/issues>`_

---------------------
Cabin Climate Control
---------------------

* Temperature setpoint is set in the car's infotainment system (e-Manager)
* Climatise on battery power is force-enabled
* OVMS may show the car as charging/plugged-in even if it is not charging/plugged-in
* Climate control heats or cools the cabin only
* Every climate start clears any window heating option stored in the car. The former
  ``xvg charge profile set 0 frontwindow`` setting has been removed
* With window heating included in a climate start, the windscreen only heated below 4 °C outside, as set in the
  HVAC module (08) adaptation "IDE07303-Rem.start funct.:activ.temper. of windshield defrost.heat." (default 4 °C)
* The outside temperature ``v.e.temp`` comes from the outside sensor's unfiltered value while the car is switched off,
  and from the instrument cluster's filtered value (the one on the dashboard) while it is on, as in VW's own
  telematics unit
* The metrics ``xvg.v.env.heated_front_window`` and ``xvg.v.env.heated_rear_window`` show whether the car reports
  window heating running in a remote session (see `Climate and Charge Status`_)
* The window heaters use additional energy, which reduces range when running on battery power

--------------
Charge Control
--------------

Charge control only applies to the default settings in the car, not the user defined charge locations/departure timers.

This means:

* Current limit does not apply by default if you have departure timers enabled because the car will not use the default settings.
* The moment you use the charge control feature the car will switch to the default charge profile (profile 0,
  "Optionen") and charge immediately with its settings, including its charge limit. Where profile 0 sets no limit
  (``xvg charge profile list`` shows ``-`` under TgtSoC), the car charges to 100% SoC
* You cannot switch back to your departure timer via OVMS, press the delayed charging button on the charge port

Furthermore to make it compatible with climate control:

* When climate control is started while charging you have to turn off climate control first before you can stop charging
* Enabling climate control while plugged in will cause the car to start charging again
* To avoid climate preconditioning from starting when using the charge start command while unplugged the flag "climatise on battery" is cleared
* Climate, charge start / stop and charge current commands run one at a time, as each one goes through the same
  profile in the car. A command sent while another is still running (usually a few seconds) is refused with an
  alert, e.g. "Charge refused: a Climate command is still running — try again shortly"

Charge current limit accepts any whole amp value from 2A to 32A (32A = Max). The car's own screen only
offers 5A, 10A, 13A and Max and shows any other value as 10A (display only); the car charges with the
value that was set. 2A, 5A, 10A, 13A and Max have been tested on the car. 2A is the lowest value that
charges steadily: at 1A the car keeps stopping and restarting the charge.

-------------------------
Climate and Charge Status
-------------------------

The battery control unit reports its plug, charge and climate status while the car is awake, about every 13 s and
on every change. OVMS shows it in these metrics:

=================================== =========================================================================
Metric                              Meaning
=================================== =========================================================================
``xvg.v.env.climate.state``         Remote climate: ``idle``, ``running``, ``completed``, ``aborted: <reason>`` …
``xvg.v.env.climate.heaterstate``   Remote seat / window heating, same values
``xvg.v.env.climate.mode``          ``climating``, ``heating``, ``cooling``, ``defrost``, ``ventilation`` (or ``none``)
``xvg.v.env.climate.heaters``       Seat / window heaters running, e.g. ``front window`` (or ``none``)
``xvg.v.env.climate.raw``           The car's climate status bytes, for diagnosis
``xvg.v.env.heated_front_window``   Windscreen heating running in a remote session
``xvg.v.env.heated_rear_window``    Rear window heating running in a remote session
``xvg.v.c.bcu.mode``                Charge mode: ``off``, ``AC``, ``DC``, ``conditioning`` …
``xvg.v.c.bcu.state``               Charge state: ``idle``, ``running``, ``completed``, ``aborted: <reason>`` …
``xvg.v.c.bcu.remaining``           Remaining charge time in minutes, in 5-minute steps (-1 = none)
``xvg.v.c.bcu.startreason``         What started the charge: ``timer 1`` … ``timer 4``, ``immediately`` …
``xvg.v.c.bcu.raw``                 The car's charge status bytes, for diagnosis
``xvg.v.c.plug.state``              ``plugged`` / ``unplugged``
``xvg.v.c.plug.supply``             Power supply: ``inactive``, ``active``, ``charging station connected``
``xvg.v.c.plug.lock``               Charge port lock: ``locked`` / ``unlocked``
``xvg.v.c.plug.lockerror``          Charge port lock error: ``no error``, ``auto-lock error``, ``unlock error``
=================================== =========================================================================

* The value names come from VW's firmware. Most abort reasons have not been seen on a car yet. A value the
  firmware does not define reads ``unknown (N)``; ``no data`` means nothing has been received yet
* The climate metrics reset once nothing has been received from the battery control unit for 30 s (climate cannot
  run while the car sleeps). The plug and charge metrics keep their last values, as the car can charge while asleep
* While the car is not switched on, ``v.e.hvac`` follows the remote climate state (on while ``running``). While it
  is switched on, or before the climate status has been received, ``v.e.hvac`` comes from the climate control unit
  as before. ``v.e.heating`` and ``v.e.cooling`` follow the climate mode
* A "power reduction" reported while climating counts as ``running``: the car keeps heating at reduced power
* Alerts: ``xvg.climate`` when remote climate or seat / window heating stops or does not start for a reason (sent
  only if it does not run again within 15 s, and not when the driver switches the car on or opens it);
  ``xvg.charge`` when charging is aborted or the charge port lock reports an error
* When the battery control unit rejects a command, the failure alert and the command's output give the car's
  error code. Codes seen on the car also get a name: "start refused, charge plug not locked (error 0x42)" was
  sent for a charge start with the charge cable unplugged, and with it plugged in but not locked. Any other code
  reads "unknown error (error 0xNN)"

--------------------------
Charging While KCAN Sleeps
--------------------------

The car keeps AC charging with KCAN asleep, and FCAN then still carries the charge frames. While KCAN is
silent (10 s without a frame), the module takes these from FCAN instead:

* SoC (0x131), pack current / voltage / power and charge current / power (0x191), charging state, type and time to
  full (0x594), pack temperature (0x59E) and energy content (0x5CA)
* The battery control unit's plug, charge and climate status (see `Climate and Charge Status`_)

Notes:

* The range estimate is not in this set: it keeps its last value until KCAN wakes up
* FCAN carries about 900 frames per second. A hardware filter in the CAN controller lets only the frames above
  through (about 70 per second), so the extra CPU load stays small. It is set again whenever ``can2`` restarts,
  e.g. after ``can can2 start``. For an unfiltered capture, clear it with ``can can2 setaccfilter`` (no arguments)
* While KCAN is awake, FCAN frames are ignored: KCAN carries the same values
* ``power can2 off`` stops the FCAN fallback until ``can can2 start listen 500000`` or a reboot
