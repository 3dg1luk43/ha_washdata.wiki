# Community Store

The [WashData Community Store](https://3dg1luk43.github.io/washdata-store) is a free library of
appliance setups shared by other users: programs, their recorded cycles and optional phase maps
and settings. If someone with your machine has shared theirs, you can recognise programs from day
one instead of recording and labelling each one yourself.

The catalog is organised as **Brand > Model > Program > Recordings**. Browsing and downloading
need no account. Sharing, confirming and rating need a free GitHub connection.

---

## Turn on online features

Off by default: nothing is sent or fetched until you turn them on.

1. Open **Preferences** (gear icon in the panel header) > **Online & Community**.
2. Turn on **Enable online features**. One switch covers every WashData device. Only Home
   Assistant administrators see this tab.
3. Optional: **Connect GitHub** in the same place, if you want to share, confirm or rate.

Other switches there:

| Switch | What it does |
|---|---|
| **Show my name on what I share** | Off by default: your uploads carry no name. |
| **Show contributor names** | Shows "by ..." on community appliances and "Shared by ..." on recordings in the Store tab. |
| **Refresh catalog** | The brand and model lists are cached for up to an hour. Refresh to see entries just added. |

To turn it all off, use the same switch. Programs you already downloaded stay.

## Tell WashData which appliance you own

Do this per device, in **Settings > Basic > Device info**:

1. **Appliance Brand**: start typing; the field searches the catalog.
2. **Appliance Model**: pick from that brand's models.

Not listed? The **+** button opens the store website to add it; when you save it there, the panel
selects the new appliance for this device by itself.

Once connected, administrators can also **Confirm this appliance** (a new catalog entry is
approved after 5 confirmations by default) and **Rate quality** under the model field.

## Find and adopt a setup

1. Open the **Store** tab (shown when online features are on). On a new, empty device the
   **Profiles** tab also offers **Browse community setups**.
2. The list is limited to your brand. Your own model is tagged **Yours**. Search by brand or model
   to look further.
3. **Nothing shared for your model?** Try a related model from the same brand. Regional variants
   (for example `WAN282H2` and `WAN282H3`) are often the same machine.
4. Open a model to see its programs, then:
   - **Download this setup** adds every program, its recordings and phase maps. It runs in the
     background with progress in the panel header and a cancel button.
   - Or open one program and press **Import** on a single recording, as a **New profile** or
     **Merge into existing**.

**Also adopt settings** (next to Download this setup) copies the sharer's detection and matching
thresholds onto your device. It never copies Off Delay, Minimum Off Gap, the power-off settings or
the match interval (they depend on the sharer's plug), and never your notifications, entities or
energy price. Leave it off unless you have the exact same model.

### What happens to downloaded recordings

- **Checked first.** A recording needs at least 30 readings, no gap over 15 minutes (or a
  tenth of the run, if that is longer) and at most 6 hours. Ones that fail are skipped and the message says how many.
- **No duplicates.** A recording you already have, under any program name, is skipped. Downloading
  the same setup again adds only what is new.
- **Matching only.** Downloads never count in your statistics, energy or cycle count, and cannot
  be edited.
- **Your cycles win.** Once a program has cycles of your own, its reference shape comes from yours,
  not from a download. Downloads still help shape its curve unless you untick them under **Cycles
  that shape a program**.
- **You can see if it fits.** In **Profiles**, an imported program shows **Imported** and
  **Matched N of your cycles** (counted on your device, nothing is sent). A program that never
  matches probably does not fit your machine; delete it.
- **You can switch them off.** **Settings > Matching > Cycles that shape a program**: untick
  **Downloaded from the community store**. Nothing is deleted.

If the store cannot be reached, the Store tab says so instead of showing an empty list.

## Share your setup

Sharing is for administrators, with GitHub connected and the brand and model declared.

1. Press **Share this device** in **Settings > Basic > Device info**. (**Share to store** on a
   program or on a cycle shares just that.)
2. Tick the programs and recordings to upload. Only your reference cycles (⭐) are offered, never
   downloaded ones. A program without one is shown greyed out.
3. Optional, per program: **Include phase map**. Optional, per device: **Include detection &
   matching settings**.
4. Tick **I confirm these cycles ran to normal completion without interruption** and press
   **Share N cycle(s)**.

Uploads start as **pending**: others can already see and adopt them, with a tag, and they are
approved once enough users confirm them. Recordings already in the store are skipped. You can delete
a recording you shared on the store website: **Delete** on its card or in its details.

Names are in English so everyone can find them. A new brand, model or program, and a new program's
description and phase names, take letters A-Z, digits, ordinary punctuation and °; anything else
(accented letters, other scripts, emoji) is refused with a message naming what to change. A program
the store already has takes your recording whatever its name.

## Make a cycle shareable

A cycle can be shared once it is a **reference cycle** labelled with a program. Two ways:

| Way | Steps |
|---|---|
| **Record it** (cleanest) | **Overview > Manual Recording > Start Recording** just before you start the appliance. Press **Stop** when it finishes, then **Process** to save it to a program. Recordings are reference cycles automatically. |
| **Mark an existing cycle** | In **Cycles**, open a clean finished run and tick **Recorded reference cycle**. |

Reference cycles also improve matching on your own device.

## Privacy

- **Browsing and downloading** send nothing about you or your home. A download adds one to the
  recording's public download counter.
- **A shared recording** contains the power trace (watts over time), the program name, duration,
  energy, peak and mean power, the sampling interval, the brand and model, and anything you chose to include (description,
  phase map, settings). No entity ids, location or Home Assistant details. Each recording
  carries your store account id, which is public even when no name is shown.
- **Your name** is published only with **Show my name on what I share** on. Recordings shared
  earlier keep their name; delete one on the website to remove it.
- **Downloads cannot control anything.** They only help WashData recognise programs; adopted
  settings are checked and limited to the thresholds listed above.

## Tips

- After downloading, run your common programs and answer WashData's review prompts. If one keeps
  matching poorly, record your own run of it.
- Share 2 or 3 clean runs per program, not one.
- Name programs in English, as on the dial or display: "Cotton 40", "Eco 60".
- Share temperature or spin variants as separate programs.
- Include settings only if you changed them for a reason, and phase maps only if you checked them.

## Store website

On [the website](https://3dg1luk43.github.io/washdata-store) you can browse and preview power curves
without an account. Sign in with GitHub to add appliances, confirm, rate, comment, report
content and delete recordings you shared. Downloads happen in the integration.

See also: [[Export-and-Import]] for moving data between your own installs.
