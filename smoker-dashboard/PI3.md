# Setup guide: Raspberry Pi 3

This guide runs the smoker dashboard on a **Raspberry Pi 3**. The normal
Home Assistant install (Home Assistant OS, used in the [main guide](README.md))
needs a Pi 4 or 5 with 2 GB of RAM, so on a Pi 3 we use the
**Docker ("Container") install** instead. Home Assistant still lists the Pi 3
for that route ([source](https://home-assistant.io/docs/installation/raspberry-pi/)).

Be aware before you start:

- **It's more hands-on.** You type commands over SSH, and there's no app store
  inside Home Assistant (no "Apps" menu), so HACS and file edits are done from
  the command line. Every command you need is below.
- **It's slow.** The Pi 3 has 1 GB of RAM. Expect the first start to take 10 to
  20 minutes and pages to load slowly. It is fine for a smoker dashboard and a few
  alerts. Don't plan to add lots of other integrations.
- **It's on its own if something breaks.** Home Assistant doesn't help with
  problems on small, low-memory installs. If it turns out to be painful, a Pi 4/5
  or Home Assistant Green can reuse the same files.

Plan on about 1.5 hours.

## What you need

- Raspberry Pi 3 (Model B or B+).
- Its official 2.5 A power supply. Weak phone chargers cause random crashes.
- A good microSD card: 32 GB or more, "A2" rated (SanDisk Extreme, Samsung EVO Plus or similar).
- An Ethernet cable to your router.
- A computer to set it up from, with an SD card reader.

## 1. Put Raspberry Pi OS on the card

1. On your computer, install [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Choose device **Raspberry Pi 3**, OS **Raspberry Pi OS (other) > Raspberry Pi OS Lite (64-bit)**,
   and your SD card. It **must be the 64-bit** version.
3. When it asks about OS customisation, click **Edit settings**:
   - Hostname: `homeassistant`
   - Set a username and password (write them down)
   - Set your time zone
   - On the **Services** tab, turn on **Enable SSH** (password authentication)
4. Write the card, put it in the Pi, plug in Ethernet, then power.

## 2. Log in to the Pi

Wait about 3 minutes, then on your computer open a terminal (Terminal on Mac,
PowerShell on Windows) and run, using your username:

```bash
ssh YOUR_USERNAME@homeassistant.local
```

Type `yes` the first time, then your password. Everything below is typed into
this SSH window.

Update the system (takes a while):

```bash
sudo apt update && sudo apt full-upgrade -y
```

## 3. Give it more memory headroom

Compressed memory (zram) helps a lot with 1 GB:

```bash
sudo apt install -y zram-tools
echo -e "ALGO=zstd\nPERCENT=50" | sudo tee /etc/default/zramswap
sudo systemctl restart zramswap
```

## 4. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

Then **log out and back in** so the last line takes effect:

```bash
exit
ssh YOUR_USERNAME@homeassistant.local
```

Check it works: `docker run --rm hello-world` should print "Hello from Docker!".

## 5. Start Home Assistant

Create a folder and the settings file:

```bash
mkdir -p ~/homeassistant/config && cd ~/homeassistant
nano compose.yaml
```

Paste this in. Change `America/New_York` to your time zone
([list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), "TZ identifier" column):

```yaml
services:
  homeassistant:
    container_name: homeassistant
    image: "ghcr.io/home-assistant/home-assistant:stable"
    volumes:
      - ./config:/config
      - /etc/localtime:/etc/localtime:ro
      - /run/dbus:/run/dbus:ro
    restart: unless-stopped
    stop_grace_period: 60s
    privileged: true
    network_mode: host
    environment:
      TZ: America/New_York
```

Save with **Ctrl+O**, **Enter**, then exit with **Ctrl+X**. Start it:

```bash
docker compose up -d
```

The first download and start can take 15 to 20 minutes on a Pi 3. Watch progress with
`docker logs -f homeassistant` (press **Ctrl+C** to stop watching. It keeps running).

## 6. First start

Open <http://homeassistant.local:8123> on your computer. Create your account,
set your location and choose **°F**/Imperial units.

Then install the **Home Assistant** phone app, sign in and allow notifications.

## 7. Install HACS (the community store)

Back in the SSH window:

```bash
docker exec -it homeassistant bash
wget -O - https://get.hacs.xyz | bash -
exit
docker restart homeassistant
```

Wait a few minutes, refresh the browser, then go to **Settings > Devices & services >
Add integration**, search **HACS** and follow the prompts. It asks you to sign
in to GitHub with a code. A free GitHub account is enough.

## 8. Add your Traeger

1. Open **HACS** in the sidebar, search **Traeger** (the one by *njobrien1006*), click **Download**.
2. In SSH: `docker restart homeassistant`, and wait a few minutes.
3. **Settings > Devices & services > Add integration**, search **Traeger**, sign in
   with your **Traeger app** email and password.
4. Turn the grill on and check that your grill shows up with temperatures.

## 9. Find your grill ID and phone name

Same as the main guide, [step 6](README.md#6-find-your-grill-id-and-phone-name):
the 12-character grill ID from the `climate.` entities, and your phone's name
after `notify.mobile_app_`.

## 10. Add the smoker sensors and alerts

In SSH, download the package and fill in your values (replace
`0123456789ab` and `brunos_iphone` with yours):

```bash
cd ~/homeassistant/config
mkdir -p packages
wget -O packages/smoker.yaml https://raw.githubusercontent.com/Portobruno/mynotebook/main/smoker-dashboard/homeassistant/smoker_package.yaml
sed -i 's/GRILLID/0123456789ab/g; s/YOUR_PHONE/brunos_iphone/g' packages/smoker.yaml
```

(Until the pull request that adds these files is merged, use `claude/project-thread-bzqo5r`
instead of `main` in that link.)

Turn on packages and keep the history database small (this saves the SD card):

```bash
cat >> configuration.yaml <<'EOF'

homeassistant:
  packages: !include_dir_named packages

recorder:
  purge_keep_days: 5
  commit_interval: 30
EOF
```

> If `configuration.yaml` already had a `homeassistant:` or `recorder:` line,
> open it with `sudo nano configuration.yaml` and merge them so each appears only once.

Check the config, then restart:

```bash
docker exec homeassistant python -m homeassistant --script check_config -c /config
docker restart homeassistant
```

The check should end with "Successful config". If not, it says which line is wrong.

## 11. Add the dashboard

Same as the main guide, [step 8](README.md#8-add-the-dashboard): create a
dashboard called **Smoker**, open the raw configuration editor and paste in
[`homeassistant/dashboard.yaml`](homeassistant/dashboard.yaml).

## 12. Test it

Same as the main guide, [step 9](README.md#9-test-it).

## Keeping it running

- **Update Home Assistant** (about monthly):
  ```bash
  cd ~/homeassistant && docker compose pull && docker compose up -d && docker image prune -f
  ```
- **Back up** the `~/homeassistant/config` folder now and then, for example
  `scp -r YOUR_USERNAME@homeassistant.local:homeassistant/config ./ha-backup`
  from your computer.
- **If it gets very slow or crashes:** check memory with `free -h`. Remove
  integrations you don't use. If it is still struggling, the SD card or the
  Pi 3 has hit its limit, and moving the `config` folder to a Pi 4/5 keeps all your setup.
