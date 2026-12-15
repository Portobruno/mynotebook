# Traeger smoker dashboard (Home Assistant)

A live dashboard and phone alerts for a Traeger WiFIRE grill, built on
[Home Assistant](https://www.home-assistant.io/).

What you get:

- Gauges for pit and probe temperature, plus grill state, heating state and pellet level.
- Charts of pit temp against set temp and probe temp against target for the current cook, and a week of history.
- Phone alerts when the probe is almost done, when it reaches its target, when it falls out of the meat, when the pit drifts more than 20°F off its set temp, when the grill goes offline mid-cook and when pellets run low.

Files:

| File | What it is |
| --- | --- |
| [`homeassistant/smoker_package.yaml`](homeassistant/smoker_package.yaml) | Sensors and alerts. You edit two placeholders in it. |
| [`homeassistant/dashboard.yaml`](homeassistant/dashboard.yaml) | The dashboard. Paste it in as is. |

> **Heads up:** Traeger has no official API. The grill is read through the
> community [Traeger integration](https://github.com/njobrien1006/hass_traeger),
> which uses the same cloud service as the Traeger app. A Traeger update can
> break it until the integration is updated.

---

## Setup guide (start here if you have never used Home Assistant)

Home Assistant is free software that runs on a small computer that stays on at
home. It connects your smart devices, records their history and can send
alerts to your phone. Plan on about an hour the first time.

### 1. Get the hardware

Pick one:

- **Home Assistant Green (recommended, about $199).** A ready-made box with Home
  Assistant already installed. Plug in power and an Ethernet cable to your
  router and it's done. Buy it from the [official page](https://www.home-assistant.io/green/).
- **Raspberry Pi 4 or 5 (2 GB of RAM or more).** It ends up costing about the same once you
  add the official power supply, a cooler and a good microSD card (32 GB+,
  A2 rated). Follow [the Raspberry Pi install guide](https://www.home-assistant.io/installation/raspberrypi).
  Pick this if you already own one or like tinkering.
- **Raspberry Pi 3.** The standard Home Assistant install no longer supports it
  (only 1 GB of RAM). It can still run Home Assistant through Docker, which is more
  hands-on and slower. Follow the separate [Pi 3 guide](PI3.md) instead of this one.
- **An old PC or mini PC you already have.** See the [install options](https://www.home-assistant.io/installation/).

Either way, use a **wired Ethernet** connection to your router and leave the box
on all the time.

### 2. First start

1. Plug it in and wait about 5 to 20 minutes for the first boot.
2. On a computer on the same network, open <http://homeassistant.local:8123>.
   If that doesn't load, find the box's IP address in your router's app and open
   `http://<that-ip>:8123`.
3. Create your account and set your home location and units (pick **°F**/Imperial
   so temperatures match the Traeger app).

### 3. Install the phone app

Install **Home Assistant** from the App Store or Google Play, sign in with the
account you just made, and allow notifications. This is how alerts reach you.

### 4. Install HACS (the community store)

Traeger isn't built into Home Assistant, so you install it from HACS.
Follow the [official HACS steps](https://www.hacs.xyz/docs/use/download/download).
On Home Assistant Green or a Pi they are, in short:

1. **Settings > Apps > Install app**, open the menu (⋮) > **Repositories**, add
   `https://github.com/hacs/addons`.
2. Find **Get HACS**, click **Install**, then **Start**.
3. Open its **Log** tab and do what it says, then restart Home Assistant
   (**Settings > System > Restart**).
4. **Settings > Devices & services > Add integration**, search **HACS**, and
   follow the prompts. It asks you to sign in to GitHub with a code. A free GitHub
   account is enough.

### 5. Add your Traeger

1. Open **HACS** in the sidebar, search **Traeger**, open it and click **Download**.
   (Make sure it's the one by *njobrien1006*. It's the actively maintained one.)
2. Restart Home Assistant.
3. **Settings > Devices & services > Add integration**, search **Traeger**, and sign
   in with the **same email and password you use in the Traeger app**.
4. Turn the grill on. Under **Settings > Devices & services > Traeger** you should
   see your grill with a climate entity, temperature sensors and a probe.

### 6. Find your grill ID and phone name

You need two values for the next step.

- **Grill ID:** go to **Settings > Devices & services > Entities** and search
  `climate.`. You'll see something like `climate.traeger_0123456789ab_climate`
  and `climate.0123456789ab_probe_p0`. The 12 characters (`0123456789ab`) are
  your grill ID.
- **Phone name:** go to **Developer tools > Actions**, type
  `notify.mobile_app_` and pick your phone. The part after `mobile_app_`
  (for example `brunos_iphone`) is your phone name.

### 7. Add the smoker sensors and alerts

1. **Settings > Apps > Install app**, install **File editor**, start it and turn
   on **Show in sidebar**.
2. Open **File editor**. Open `configuration.yaml` and add these lines at the
   bottom (if a `homeassistant:` line already exists, put the `packages:` line
   under it instead):

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

3. Create a folder named `packages` and a file inside it named `smoker.yaml`.
4. Paste in the contents of [`homeassistant/smoker_package.yaml`](homeassistant/smoker_package.yaml).
5. Replace every `GRILLID` with your grill ID and every `YOUR_PHONE` with your
   phone name. (File editor has find and replace under the ⋮ menu. Your
   browser's copy of the file works too.)
6. Save. Then **Developer tools > YAML > Check configuration**. If it
   says valid, click **Restart**.

> If your entity names don't match the pattern in step 6 (integrations sometimes
> rename them), open `smoker.yaml` and fix the entity IDs at the top so they
> match what you see in **Entities**. Everything else uses the `smoker_*` names.

### 8. Add the dashboard

1. **Settings > Dashboards > Add dashboard > New dashboard from scratch**, name it
   **Smoker** and choose an icon like `mdi:grill`.
2. Open it, click the pencil (edit), then ⋮ > **Raw configuration editor**.
3. Replace everything with the contents of [`homeassistant/dashboard.yaml`](homeassistant/dashboard.yaml)
   and save.

### 9. Test it

- Turn the grill on and set a temperature. The pit gauge should start moving
  within a minute.
- Put the probe in and set a probe target in the Traeger app. The probe gauge
  and target should appear.
- To test alerts without cooking: **Settings > Automations**, open
  "Smoker: probe reached target", click ⋮ > **Run actions**. Your phone
  should buzz.

---

## Troubleshooting

- **Gauges show "Unavailable".** The grill is off or offline, or the entity IDs in
  `smoker.yaml` don't match yours (see the note under step 7).
- **No pellet level.** Only grills with a pellet sensor report it. The tile just
  stays unavailable.
- **The Traeger integration stopped updating.** Check HACS for an update to the
  Traeger integration, then restart. Traeger cloud outages also cause this.
- **Alerts never arrive.** Check that notifications are allowed for the Home
  Assistant app on your phone, and that `YOUR_PHONE` was replaced correctly.
