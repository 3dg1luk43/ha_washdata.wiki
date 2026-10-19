# Automation templates

Templates are Home Assistant [blueprints](https://www.home-assistant.io/docs/automation/using_blueprints/)
that ship with WashData (0.5.9+). Each one becomes a normal Home Assistant automation: you can edit it,
switch it off, and see its traces like any other. WashData itself never switches anything; the
automation does.

## Install

Open the panel's **Automations** tab and pick your appliance. Templates that suit its type are listed.

- **Use with this device** (administrators): installs the template, creates the automation with your
  appliance filled in, and opens it in Home Assistant's editor so you can check the settings and save.
- **Install template** (templates with a setting that has no default, such as which light to use):
  installs it and opens Home Assistant's blueprint list; pick it there and fill in the form.
- **View YAML:** read it first, copy it, or import it through My Home Assistant.

Updates arrive with WashData. A template you installed earlier keeps working; re-import it from
Home Assistant's blueprint list to get the newer version.

## Included

| Template | For | What it does |
| --- | --- | --- |
| End a long dryer anti-crease phase | dryers, washer-dryers | After the program finishes (or anti-crease starts), waits 20 min, then switches the plug off in a low-power moment between tumbles and back on after 10 s. Optionally only switches back on when someone is home. A new cycle cancels it. ([#478](https://github.com/3dg1luk43/ha_washdata/issues/478)) |
| Turn something on while a cycle runs | all | Turns a light, switch or helper on at the start and off at the end, also after a false start. |

The anti-crease template switches a relay while the dryer is plugged in. Use it only with a plug
rated for your dryer.

## Share your own

Open a pull request with one YAML file and its catalog entry; no issue needed. See
[CONTRIBUTING](https://github.com/3dg1luk43/ha_washdata/blob/main/CONTRIBUTING.md#automation-templates).
Build on WashData's device triggers (see [[Notifications-and-Events]]).
