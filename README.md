# Zendure Control

An add-on package and dashboard tab for the [Gielz zenSDK package](https://github.com/gielz1986/zendure-ha-zensdk) (Zendure SolarFlow 2400 AC / AC+ in Home Assistant).

Zendure Control chooses the Gielz *Operation Mode* for you:

- **EV charging:** while the car charges, the battery covers only the house, not the car. It supports the car only when the sun is expected to refill it before sunset.
- **Battery losses and taxes:** before charging from the grid, it checks whether the price difference pays after battery losses, energy tax, purchase costs and VAT.
- **Grid charging:** when too little sun is expected, it charges from the grid in the cheapest hours before a time you choose.

🇳🇱 Nederlandse versie: [README.nl.md](README.nl.md) · Savings and payback: the separate **Zendure Savings** package.

![Zendure Control](screenshots/en_control.png)

*The screenshot uses made-up sample data.*

---

## Which folder do I need?

Pick the folder that matches the Gielz integration you installed:

| Your Gielz integration | Language | Folder |
|---|---|---|
| Global (EN) Integration | English | `en/` |
| Global (EN) Integration | Dutch | `nl/` |
| Dutch (NL) Integration | Dutch | `nl-gielz-nl/` |

Each folder has a package in `packages/` and the dashboard tab in `dashboard/`. **Install one folder only.** The `nl-gielz-nl/` version uses Gielz's Dutch entity IDs and mode names (*Nul op de meter*, *Alleen slim opladen*, …).

## Requirements

- **Home Assistant 2025.11 or newer.** The package uses `default_entity_id` for template entities. Built on 2026.10.
- **The Gielz zenSDK package, including its dashboard.** Either the *Global (EN) Integration* or the *Dutch (NL) Integration*; see the table above. Built against Gielz v20261113.
- **Packages enabled** in `configuration.yaml` (Gielz needs this too):
  ```yaml
  homeassistant:
    packages: !include_dir_named packages
  ```
- **A solar forecast in kWh**: Forecast.Solar or Open-Meteo Solar Forecast.
- **EPEX Spot** (HACS), for the price sensor with a `data` attribute.
- **A P1 meter**, for example HomeWizard.
- **Optional:** a power meter on the EV charger (one or more sensors, W or kW) and a charger status sensor.
- **Optional:** the **Zendure Savings** package. If it's installed, Control uses its tariffs; without it, the Dutch 2026/2027 defaults apply (energy tax, ANWB purchase costs, 21% VAT).

## Installation

1. Copy the package file from **one** folder to `<config>/packages/`.
2. Check the configuration (*Developer tools → YAML → Check configuration*) and restart Home Assistant.
3. Add the tab to the Gielz Zendure dashboard. Open the dashboard, then *pencil → three dots → Raw configuration editor*. Paste the tab file from the line `  - type: sections` onward under `views:`, after the *Settings* tab (`path: configuratie`). The file has the exact steps in its header.
4. On the **Zendure Control** tab, press **Default settings**. This sets the advised starting values and fills empty sensor fields with common defaults.
5. Check the sensor fields (see the table below).
6. In the Gielz **Settings** tab, set **Home Energy Meter Sensor** to `sensor.zendure_p1_corrected` (Dutch integration: **Afwijkende P1 Sensor** on the **Configuratie** tab).
7. Choose **Base Mode**, then switch **Control Active** on.

The **Checks** block at the bottom of the tab tells you what is still missing.

## Sensor fields

All sensors are entered as entity IDs in text fields on the dashboard. Fields that take several sensors, separated by commas, add them up. That works for one forecast sensor per roof side, or one charger meter per phase.

| Field | Default | Notes |
|---|---|---|
| Solar Forecast Today / Tomorrow / Remaining Today | `sensor.energy_production_today`, `…_tomorrow`, `…_today_remaining` | kWh; several allowed |
| Price Sensor With Data | `sensor.epex_spot_data_market_price` | EPEX Spot, bare price excl. VAT |
| Grid Power Sensor (P1) | `sensor.homewizard_p1_power` (`nl-gielz-nl/`: `sensor.homewizard_p1_vermogen`) | the real P1 meter: + import, − export |
| EV Charging Power Sensor | *(empty)* | the charger's own meter, W or kW; several allowed |
| EV Charger Status Sensor / When Charging | *(empty)* / `Charging` | optional |

## How the control decides

The Gielz automation still controls the battery every 5 seconds. Zendure Control only decides **which** Operation Mode is active, in this order:

1. **Quick Charge**: Grid Charging Allowed is on and this is one of the cheapest slots needed to reach the target state of charge.
2. **Smart Charge Only**: the car is charging, the sun won't refill the battery today, and there is no EV meter.
3. **Smart Matching / Smart Charge Only**: the base mode is a Gielz Dynamic mode, but grid charging does not pay today. With *Dynamic Smart Matching (Expensive)* this means Smart Matching in Gielz's expensive hours and Smart Charge Only in the other hours.
4. **Base Mode** in all other cases.

While the car charges and the battery may not support it, `sensor.zendure_p1_corrected` equals P1 minus the EV charging power. Gielz then covers only the house.

"Pays" means: battery efficiency × (expensive price + taxes) ≥ cheap price + taxes + wear. Battery efficiency comes from Gielz *RTE total*.

## Good to know

- **Only one Home Assistant may control the Zendure.** On any second system, turn off the Gielz automation and Control Active.
- **Re-importing the Gielz dashboard removes this tab.** Paste it back afterwards.
- **Before removing the package, set Home Energy Meter Sensor (Dutch integration: Afwijkende P1 Sensor) back to your own P1 sensor.** Otherwise Gielz stops the Zendure after one minute without a meter.
- The automation is called *Zendure Control Director* in every version, because its entity ID comes from its name.

## Disclaimer

This is a community add-on, not affiliated with Gielz or Zendure. Use it at your own risk. Check what it does with your battery, and keep an eye on the logbook on the Control tab for the first days.
