# Zendure Home Assistant Integration
Choose your preferred language

 [![English 🌍 Global](https://img.shields.io/badge/English-Global-blue?style=for-the-badge)](README.md) [![Dutch 🇳🇱 NL](https://img.shields.io/badge/Dutch-NL-orange?style=for-the-badge)](README.nl.md)<br><br>
![Preview](Images/Global-Dashboard-290526.gif)
<a href="https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/Global-%E2%80%90-Available-entities">
Go to the explanation of all entities and the dashboard
</a>


<br>

**Get your battery running locally in Home Assistant in just 2️⃣ simple steps.**

Based on the zenSDK RESTful API for Home Assistant. This package connects locally to one **Zendure Solarflow 2400 (AC, AC+ or AC Pro) / Zendure Solarflow 1600 AC+ / Zendure Solarflow 800 (Pro(2) or Plus) / Zendure Solarflow 3000 Mix AC+ / Zendure Solarflow 4000 Mix (AC+ or Pro)**. Perfect for anyone who wants to run their battery **100% local** in Home Assistant. There are now **11 preconfigured modes** — from relaxed solar-based usage to acting like an energy trader with dynamic pricing for a few extra cents.

Several integration add-ons are also available, including support for multiple inverters and older models such as the SolarFlow Hyper 2000. See [Integration add-ons](#-optional-integration-add-ons) for a complete overview.

The standard installation uses REST. An [experimental MQTT + REST installation](#optional-mqtt--rest-installation) is available for a SolarFlow 1600 AC+ with one battery pack.

Do you find this project useful and want to support further development?  
Buy me a coffee ☕️ and follow this GitHub repository ⭐⭐⭐.

<a href="https://www.buymeacoffee.com/gielz" target="_blank">
  <img src="https://github.com/Gielz1986/Zendure-zenSDK-HA/blob/main/Images/bmc.png?raw=true" width="120" alt="Buy Me a Coffee">
</a><br><br>


## 1️⃣ Making Entities Available

#### ℹ️ Required Hardware

- Homewizard P1 (or another home energy meter that provides per-second data (+watt import / -watt export)).
- One Solarflow 2400 (AC, AC+ or AC Pro) / Solarflow 1600 AC+ / Solarflow 800 (Pro(2) or Plus) / Solarflow 3000 Mix AC+ / Solarflow 4000 Mix (AC+ or Pro).
- Or mutiple identical inverters combined with the [Node-RED proxy by Gast777](https://github.com/gast777/Zendure-zenSDK-proxy)

---

### #️⃣ Configuration and Restart

1. Make sure **HEMS is disabled** in the Zendure app.
2. Place [Zendure_gielz1986_global.yaml](./Global%20(EN)%20Integration/packages/zendure_gielz1986_global.yaml) from the GitHub packages folder into your Home Assistant `packages` folder. If it does not exist, create it. If you use a HomeWizard P1, also install [homewizard_p1_rest_global.yaml](./Global%20(EN)%20Integration/optional/homewizard_p1_rest_global.yaml) from the optional folder; otherwise, skip it.
3. Create a **backup** of your `configuration.yaml`.
4. Then edit your `configuration.yaml` and add the following:

```
homeassistant:
  packages: !include_dir_named packages
```

| ![Preview](Images/packages2.png) |
|-----------------------------------|

5. Restart Home Assistant.
6. Optionally create the plug-n-play dashboard [Go to Plug-N-Play Dashboard](#-optional-plug-n-play-dashboard). Or fill in the entities below in Home Assistant and restart again.
7. Go to [part 2](#2️⃣-zendure-zensdk-gielz-automation) to not only read data but also use the battery with an single automation.

### Optional MQTT + REST installation

MQTT supplies live battery readings. The modified automation reads `/properties/report` at Home Assistant startup and every 30 seconds while enabled, to get values such as SOC-limit and PV status that we did not see on MQTT. The existing five-second control loop and REST write actions are kept. Those REST-supplied values can be up to about 30 seconds behind. Control waits if a required MQTT topic stops updating for 30 seconds or a valid REST report is missing. Disabling this automation stops its battery GETs. HomeWizard P1 polling is in a separate optional package and runs independently when installed; the GitHub release check is unchanged.

**What was tested:** The upgrade from REST, live MQTT readings, the 30-second REST refresh, and manual discharge were verified on one SolarFlow 1600 AC+ with one battery pack. We also verified that the inverter switched from discharge mode back to charge mode when Manual power changed from `-30 W` to `+30 W`. Other models, multiple packs, and proxies have not been tested.

1. Configure [Home Assistant MQTT](https://www.home-assistant.io/integrations/mqtt/) on the same broker your Zendure uses and turn the battery on. In Home Assistant, go to **Settings → Devices & services → MQTT → Configure**. Under **Listen to a topic**, enter `Zendure/#` and select **Start listening**. Wait for messages like these (the IDs are examples):
   - `Zendure/sensor/HEAD123/electricLevel` → `HEAD_ID` is `HEAD123`, the part between `sensor/` and `/electricLevel`.
   - `Zendure/sensor/PACK456/PACK456_socLevel` → `PACK_ID` is `PACK456`, the part after `sensor/`. It repeats before `_socLevel`; copy the ID only once.

   Copy the IDs from the **topic**, not the payload, and keep the exact capitalization. If no messages appear, check that the battery is on and publishing to the same broker.
2. Back up your package and automation outside the `packages` folder. Disable the battery automation.
3. **Upgrading from REST?** Before installing the MQTT package, create a Home Assistant backup, move the old REST package out of the `packages` folder, check the configuration, and restart Home Assistant. In **Settings → Devices & services → Entities**, select only the retired Zendure REST battery sensors marked **Not provided** and choose **Delete selected**. Leave HomeWizard and other REST sensors alone. This frees the original entity IDs before MQTT loads, so existing dashboards and automations can keep using them. Skip this step for a fresh install.
4. Download [mqtt_package_global.yaml](./Global%20(EN)%20Integration/optional/mqtt_package_global.yaml). Replace every `HEAD_ID` and `PACK_ID` **in the package only**. Use the MQTT package **instead of** the standard REST package in your Home Assistant `packages` folder. Do not load both packages. If you use a HomeWizard P1, also install [homewizard_p1_rest_global.yaml](./Global%20(EN)%20Integration/optional/homewizard_p1_rest_global.yaml); otherwise, skip it. No Python or generator is needed.
5. Check the configuration and restart Home Assistant. Set or verify the inverter's local IP address (or hostname) in **Zendure IP-address** (`input_text.zendure_setting_ip_address`). MQTT can show readings without this address, but the REST refresh and battery control need it. Verify that the battery sensors use the expected entity IDs before enabling control.
6. Paste [mqtt_automation_global.yaml](./Global%20(EN)%20Integration/optional/mqtt_automation_global.yaml) as-is into your existing battery automation, or create one if this is a fresh install. The automation reads the device IDs from the package. Enable **Zendure zenSDK (Gielz) Global MQTT** only after the checks above. Control waits for a valid REST report and MQTT readings. Do not run both automations.

**Already seeing `_2` IDs?** Keep the battery automation disabled and follow the backup and bulk deletion steps above for the retired REST sensors. In **Entities**, select the `_2` replacements and choose **Recreate entity IDs of selected**. Confirm only if the preview shows the exact original IDs. If it suggests a different ID, set that sensor's original ID manually before enabling control.

The MQTT sensors for the head unit and pack appear under one device: **Zendure SolarFlow 1600 AC+**. Its identifier and serial number are based on `HEAD_ID`. The dashboard still uses the existing sensor entity IDs. With one pack, the unused battery slots remain unavailable and hidden on the dashboard. The total battery level updates as soon as the head unit publishes `electricLevel`; it does not need a REST snapshot or an enabled automation.

**Switching back to REST:**

1. Disable the battery automation and create a Home Assistant backup. Move the MQTT package out of the `packages` folder and restore the original REST package and automation YAML. Check the configuration and restart Home Assistant with the automation still off.
2. In **Settings → Devices & services → Entities**, check whether any restored REST battery sensors have `_2` IDs. For each, check that the original ID is held by a retired **Template** sensor from the MQTT package marked **Not provided**. Select and delete only those conflicting template entries. Leave active sensors, raw MQTT sensors, and HomeWizard alone.
3. Select the restored REST sensors with `_2` IDs and choose **Recreate entity IDs of selected**. Confirm only if the preview matches the original IDs your dashboard and automations use. Otherwise cancel and set the affected entity IDs manually. Verify the original IDs and dashboard readings before enabling the REST automation.

Keep files with your real device IDs out of Git.


---

<img alt="image" src="https://github.com/user-attachments/assets/c3dc867f-6022-4d12-8926-0e593f411856" />
*plug-n-play dashboard

<br>
<br>

| Explanation per configuration item | |
|-|-|
| **Configuration (Basic)** | **Information** |
| `zendure_setting_ip_address` | **e.g. 192.168.0.172** – Found in the Zendure app under device information. |
| `homewizard_setting_p1_ip_address` | **e.g. 192.168.0.192** – Enable local API in the Homewizard app |
| `zendure_setting_standby_delay` | **(Recommended: 15 minutes) 5–30 minutes** – Defines how quickly the inverter goes into full standby at 0 activity. Prevents ~19W idle consumption. |
| `zendure_setting_set_default_settings` | Once the battery is running, you can use this to apply the recommended settings below. |
| **Configuration (Charging)** | **Information** |
| `zendure_setting_max_charge_power` | **400–2400W** – Maximum charging power (up to 7200W with multiple inverters via Node-RED). |
| `zendure_setting_start_charging_at` | **(Recommended: -300W) -1000 to -80W** – Defines when charging starts. |
| `zendure_setting_charge_buffer` | **(Recommended: 50W) 0–250W** – Determines how much less to include during charging. In summer you can increase this (e.g. 200W) to prevent daytime grid import. |
| **Configuration (Discharging)** | **Information** |
| `zendure_setting_max_discharge_power` | **400–2400W** – Maximum discharge power (up to 7200W with multiple inverters via Node-RED). |
| `zendure_setting_start_discharging_at` | **(Recommended: 100W) 80–500W** – Defines when discharging starts. |
| `zendure_setting_discharge_buffer` | **(Recommended: 5W) 0–250W** – Extra margin for discharging. |
| **Configuration (State Of Charge)** |**Information**|  
| `zendure_setting_soc_protection_disabled`    | Check this to disable the dual SOC protection. When the battery drops below the minimum allowed charge percentage, it will no longer automatically recharge. It will wait until the BMS (Battery Management System) takes action. |  
| `zendure_setting_minimum_allowed_state_of_charge` | **(Recommended: 10%) 5% to 50%** – Set the minimum allowed state of charge percentage here. | 
| `zendure_setting_maximum_allowed_state_of_charge` | **(Recommended: 100%) 70% to 100%** – Set the maximum allowed state of charge percentage here. At 100%, an SOC calibration is performed to accurately estimate the state of charge level. | 
| **Configuration (PV)** |**Information**|  
| `zendure_setting_pv_export_disabled`    | Check this to disable the pv export. When the battery is full it will no longer export the energy of connected solarpanels. | 
| **Configuration (Optional)** | **Information** |
| `home_energy_setting_meter_sensor` | **e.g. sensor.custom_energy** – Add your own home energy sensor (+watt import / -watt export). This will take priority. [Go to WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/Global-and-NL-%E2%80%90-P1-CT-meters-(API's))) for P1/CT API's. |
| `zendure_setting_battery_order` | **e.g. 1;5;3;4;2** – Manually define battery order based on serial numbers and physical stacking. |
| **Configuration (Dynamic)** | **Information** |
| `dynamic_setting_nordpool_sensor` | **e.g. sensor.nordpool_kwh_nl_eur_3_09_0** – Your Nordpool (HACS) sensor. |
| `dynamic_export_correction` | Specify how many cents should be subtracted during export. This value is used in the spread calculation. |
| `dynamic_setting_minimal_spread` | **e.g. 25%** – Minimum price spread before dynamic charging/discharging activates. |
| `dynamic_setting_15_minute_interval` | Enable this if you want to use 15-minute intervals. |
| **Configuration (Dashboard)** | **Information** |
| `dashboard_setting_show_help` | Enable to show help text on the dashboard. |
| `dashboard_setting_show_pv` | Enable to show connected (offgrid/mppt) PV on the dashboard. |
| `dashboard_setting_show_dynamic` | Enable to show dynamic control on the dashboard. |

---

## 2️⃣ Zendure zenSDK (Gielz) Automation

The engine of everything: it charges smartly, discharges smartly, and ensures everything works together. Choose from 11 different modes to make it behave exactly how you want.

If you didn’t change any entity names above, you can simply create this automation:

1. Create a new automation.
2. Click **Edit in YAML**.
3. Paste the YAML code from [Automation_global.yaml](./Global%20(EN)%20Integration/automation_global.yaml).
4. Save and start the automation.

In **Manual** mode, positive watts request charging and negative watts request discharging. This applies to both the REST and MQTT automations. Changing from `+50 W` to `-50 W`, or back again, switches direction even when both saved power limits are already 50 W.

![Preview](Images/Global-Automation-300326.gif)  
![Preview](Images/Global-Automation2-300326.gif)

---

## ✅ Battery Ready to Go

The moment has arrived: time for your battery to prove it’s more than just an expensive decoration with cables.

1. Open the plug-n-play dashboard or add the entity **Zendure Operation Mode**.
2. The mode will be set to **Standby**.
3. Select your desired mode to activate the **Zendure zenSDK (Gielz)** automation.
4. The battery will with the desired operation mode.

![Preview](Images/Mode-290326.gif)  
<a href="https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/Global-%E2%80%90-Operation-modes">
Go to the explanation of all modes
</a>


---

## 🔃 (Optional) Plug-N-Play Dashboard

You can now also directly use a fully plug-n-play dashboard:

1. Requires [Apexcharts HACS](https://github.com/RomRider/apexcharts-card) and (optionally) [Graphite HACS](https://github.com/TilmanGriesel/graphite).
2. Create a new empty dashboard via ⚙️ and go to **Dashboards**.
3. Click **Add Dashboard** and choose **New dashboard from scratch**
4. Open the new dashboard.
5. Click on the 3 dots → **Edit Dashboard**.
6. Click on the 3 dots → **Raw configuration editor**.
7. Paste the YAML from [Dashboard_global.yaml](./Global%20(EN)%20Integration/dashboard_global.yaml).
8. Save — dashboard is ready to use.
9. [Go to the WIKI](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki/Global-%E2%80%90-Available-entities) for explanation of all entities.

![Preview](Images/Global-Plug-N-Play-Dashboard.gif)

---

## 🔃 (Optional) Integration add-ons

Several users have created additional code to integrate directly with this integration. They are listed below.

| Extra add-ons | Use case | Information |
|-|-|-|
| [Node-RED proxy](https://github.com/gast777/Zendure-zenSDK-proxy) from [@gast777](https://github.com/gast777) | Multiple inverters in use | Then you can expand this with this Node-RED proxy. This proxy ensures everything in this automation works seamlessly together, allowing multiple identical inverters to be controlled intelligently with optimal power distribution.  |
| [Node-RED proxy (Hyper 2000)](https://github.com/twoenter/Zendure-zenSDK-Hyper-proxy) from [@twoenter](https://github.com/twoenter) | SolarFlow Hyper 2000 user | Then you can use this add-on to connect Zendure Home Assistant (MQTT/Cloud) through a Node-RED proxy and gain access to all the features of this integration. |
