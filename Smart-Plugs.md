# Smart Plugs

WashData only sees what your plug reports. A good plug, set up right, gives cleaner cycles, earlier
program recognition and quicker finishes.

## 1. Pick a plug that can carry the load

A washer, dryer or dishwasher heats water or air for an hour or more. The plug carries all of it.

- Check the appliance's **peak** power (often over 2500 W) against the plug's rating.
- A 10 A plug is about 2300 W at 230 V and about 1200 W at 120 V. Use **16 A** or more, or a
  hardwired relay / metering module.
- Cheap or under-rated plugs can overheat, melt or catch fire. Check yours regularly.
- One plug per appliance. A plug feeding two appliances mixes their power curves, so WashData can
  neither separate the cycles nor recognise the programs.

## 2. Choose the right entity

In the setup dialog, pick the plug's **power** sensor (unit W or kW). Not the energy counter (kWh), not
current (A). From 0.5.9 setup refuses an energy counter, and Settings flags one already in use.

**Two power entities that look the same (Matter, Eve Energy):** some plugs added through Matter
show every entity twice. One stays at 0 W. Pick the one whose value changes while the appliance
runs, and delete the stale one in Home Assistant so it cannot be picked by mistake.

**Your sensor reports kW:** from 0.5.9 WashData converts kW to watts itself, so pick it as it is.
On 0.5.8 and older it read 2.1 kW as 2.1 W and no cycle started: create a template sensor in watts
there (Settings > Devices & services > Helpers > Create helper > Template > Template a sensor, state
`{{ states('sensor.washer_power_kw') | float(0) * 1000 }}`, unit W, device class Power).

**Your plug only has an energy counter (kWh):** WashData needs power. Create a **Derivative**
helper from the counter (Settings > Devices & services > Helpers > Create helper > Derivative
sensor; source: the kWh counter, time unit: hours). It reports kWh/h, which is kW, and from 0.5.9
WashData reads it as watts. It updates only as often as the counter does, so short programs are
harder to tell apart.

**Optional energy counter:** if the plug also has a kWh counter, set it as **Energy Meter Entity**
(Settings). Cycle energy is then read from the counter, which is more accurate on a slow plug.

## 3. Make it report often

| Plug reports | What you get |
| :--- | :--- |
| Every 1-10 s | Best: clean curves, early recognition, quick finishes |
| Every 30-60 s | Works; short programs are harder to tell apart and ends come later |
| Only on change (Matter, many MQTT and KNX devices) | Works; WashData fills the silence itself. Keep the change threshold small (1-2 W) |

The slower the plug, the longer WashData has to wait before it can be sure a cycle has ended.

**Zigbee2MQTT:** open the device, **Reporting** tab, and for the active power attribute set:

- Min reporting interval: 1-10 s
- Max reporting interval: 1200 s
- Min reportable change: 1-2 W (default is often 5 W)

This adds a little Zigbee traffic.

**Tasmota and similar:** lower the telemetry period (Tasmota `TelePeriod`) so readings arrive at
least every 10-30 s.

WashData uses at most one reading every 2 s on washers, washer-dryers and dishwashers (10 s pumps,
30 s others), so a faster plug needs no setting.

## 4. Standby, displays and power-off

- **Minimum Power** (default 2 W): the idle floor; unless you set them, Start and Stop Threshold
  default from it, so on those defaults readings below it do not start a cycle. Raise it only if the plug
  itself reports a phantom load when the appliance is off.
- **Display left on:** many appliances draw a few watts after the program ends. WashData shows
  `idle` then, and `off` only when it is really off. It learns the standby level from your
  cycles; to set it yourself, put **Power Off Threshold** above the switched-off draw and below
  the standby draw.
- **Start Threshold and Stop Threshold** both belong above the standby draw: a Start Threshold
  below it starts cycles on standby, a Stop Threshold below it keeps cycles from ending. When the
  Stop Threshold sits below the measured standby draw, Settings offers a **Required fix** that moves
  it above.

## 5. Pause with power cut (optional)

If the plug can switch, set it as **Switch Entity** and turn on **Pause Also Cuts Power**. Pausing
a cycle then switches the appliance off; resuming switches it back on. Only use this on appliances
that can safely lose power mid-cycle.

## 6. Check it works

Open the panel's **Overview** while the appliance runs. The live power should follow the plug's own
value within a few seconds (up to 30 s on dryers and other types that take one reading every
30 s). If it stays at 0 W, you picked the wrong entity; if it moves in large
steps minutes apart, the plug reports too rarely.

See also: [[FAQ]], [[Settings-Visual-Guide]].
