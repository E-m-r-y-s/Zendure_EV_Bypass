# Zendure Regie

Een aanvullend package en dashboard-tabblad voor het [Gielz zenSDK-package](https://github.com/gielz1986/zendure-ha-zensdk) (Zendure SolarFlow 2400 AC / AC+ in Home Assistant).

Zendure Regie kiest de modus van Gielz voor je (*Modus Selecteren* in de Dutch-integratie, *Operation Mode* in de Global-integratie):

- **Laden van de auto:** terwijl de auto laadt, voedt de accu alleen het huis, niet de auto. Alleen als de zon de accu vóór zonsondergang naar verwachting weer vult, mag de accu de auto ondersteunen.
- **Accuverliezen en belastingen:** voordat de accu van het net laadt, rekent de regie uit of het prijsverschil loont na accuverliezen, energiebelasting, inkoopkosten en btw.
- **Netladen:** als er te weinig zon wordt verwacht, laadt de accu van het net in de goedkoopste uren vóór een tijdstip dat je zelf kiest.

🇬🇧 English version: [README.md](README.md) · Besparing en terugverdientijd: het aparte package **Zendure Besparing**.

![Zendure Regie](screenshots/nlg_control.png)

*Versie voor de Dutch (NL)-integratie van Gielz, met verzonnen voorbeelddata. In de versie voor de Global-integratie zijn de modusnamen en Gielz-instellingen Engels (`screenshots/nl_control.png`).*

---

## Welke map heb ik nodig?

Kies de map die past bij de Gielz-integratie die je hebt geïnstalleerd:

| Jouw Gielz-integratie | Taal | Map |
|---|---|---|
| Dutch (NL) Integration | Nederlands | `nl-gielz-nl/` |
| Global (EN) Integration | Nederlands | `nl/` |
| Global (EN) Integration | Engels | `en/` |

Elke map heeft een package in `packages/` en het tabblad in `dashboard/`. **Installeer maar één map.**

Weet je niet welke integratie je hebt? Heet de modus-keuze in je Gielz-dashboard *Zendure 2400 AC Modus Selecteren* met modi als *Nul op de meter*, dan is het de Dutch-integratie. Heet die *Zendure Operation Mode* met *Smart Matching*, dan is het de Global-integratie.

## Wat je nodig hebt

- **Home Assistant 2025.11 of nieuwer.** Het package gebruikt `default_entity_id` voor template-entiteiten. Gebouwd op 2026.10.
- **Het Gielz zenSDK-package met het bijbehorende dashboard.** De *Dutch (NL) Integration* of de *Global (EN) Integration*; zie de tabel hierboven. Gebouwd op Gielz v20261113.
- **Packages aan** in `configuration.yaml` (dat heeft Gielz ook nodig):
  ```yaml
  homeassistant:
    packages: !include_dir_named packages
  ```
- **Een zonneverwachting in kWh**: Forecast.Solar of Open-Meteo Solar Forecast.
- **EPEX Spot** (HACS), voor de prijssensor met het attribuut `data`.
- **Een P1-meter**, bijvoorbeeld van HomeWizard.
- **Optioneel:** een vermogensmeter op de laadpaal (een of meer sensoren, W of kW) en een sensor voor de laadpaalstatus.
- **Optioneel:** het package **Zendure Besparing**. Staat dat erop, dan gebruikt de regie de tarieven daaruit; zonder dat package gelden de Nederlandse standaardwaarden van 2026/2027 (energiebelasting, inkoopkosten ANWB, 21% btw).

## Installatie

1. Kopieer het package-bestand uit **één** map naar `<config>/packages/`.
2. Controleer de configuratie (*Ontwikkelhulpmiddelen → YAML → Configuratie controleren*) en herstart Home Assistant.
3. Voeg het tabblad toe aan het Gielz Zendure-dashboard. Open het dashboard en kies *potlood → drie puntjes → Raw-configuratie-editor*. Plak het tabbladbestand vanaf de regel `  - type: sections` onder `views:`, na het tabblad *Configuratie* (Global-integratie: *Settings*; in beide gevallen `path: configuratie`). Het bestand beschrijft de precieze stappen bovenin.
4. Druk op het tabblad **Zendure Regie** op **Standaardwaarden**. Dat zet de geadviseerde startwaarden en vult lege sensorvelden met gangbare standaardsensoren.
5. Controleer de sensorvelden (zie de tabel hieronder).
6. Zet op het Gielz-tabblad **Configuratie** de **Afwijkende P1 Sensor** op `sensor.zendure_p1_corrected`. In de Global-integratie heet dat **Home Energy Meter Sensor** op het tabblad **Settings**.
7. Kies de **Basismodus** en zet daarna **Regie Actief** aan.

Het blok **Controles** onderaan het tabblad laat zien wat er nog ontbreekt.

## Sensorvelden

Alle sensoren vul je als entity-ID in tekstvelden op het dashboard in. Velden die meerdere sensoren nemen, gescheiden door komma's, tellen ze op. Dat werkt voor een verwachtingssensor per dakvlak of een laadpaalmeter per fase.

| Veld | Standaard | Opmerking |
|---|---|---|
| Zonneverwachting Vandaag / Morgen / Rest Vandaag | `sensor.energy_production_today`, `…_tomorrow`, `…_today_remaining` | kWh; meerdere mogelijk |
| Prijssensor Met Data | `sensor.epex_spot_data_market_price` | EPEX Spot, kale prijs excl. btw |
| Netvermogen Sensor (P1) | `sensor.homewizard_p1_vermogen` (Global: `sensor.homewizard_p1_power`) | de echte P1-meter: + afname, − teruglevering |
| EV Laadvermogen Sensor | *(leeg)* | de eigen meter van de laadpaal, W of kW; meerdere mogelijk |
| Laadpaal Status Sensor / Bij Laden | *(leeg)* / `Charging` | optioneel |

## Hoe de regie beslist

De Gielz-automatisering stuurt de accu nog steeds elke 5 seconden aan. Zendure Regie bepaalt alleen **welke** modus actief is, in deze volgorde (tussen haakjes de naam in de Global-integratie):

1. **Snel opladen** (*Quick Charge*): Netladen Toegestaan staat aan en dit is een van de goedkoopste tijdvakken die nodig zijn om het doel-laadniveau te halen.
2. **Alleen slim opladen** (*Smart Charge Only*): de auto laadt, de zon vult de accu vandaag niet meer aan en er is geen EV-meter.
3. **Nul op de meter / Alleen slim opladen** (*Smart Matching / Smart Charge Only*): de basismodus is een dynamische modus van Gielz, maar netladen loont vandaag niet. Bij *Dynamisch NOM (Duur)* (*Dynamic Smart Matching (Expensive)*) betekent dat Nul op de meter in de dure uren van Gielz en Alleen slim opladen in de andere uren.
4. **Basismodus** in alle andere gevallen.

Zolang de auto laadt en de accu hem niet mag ondersteunen, is `sensor.zendure_p1_corrected` gelijk aan P1 min het EV-laadvermogen. Gielz voedt dan alleen het huis.

"Loont" betekent: accurendement × (dure prijs + belastingen) ≥ goedkope prijs + belastingen + slijtage. Het accurendement komt uit Gielz *RTE totaal* (*RTE total*).

## Goed om te weten

- **Maar één Home Assistant mag de Zendure aansturen.** Zet op een tweede systeem de Gielz-automatisering en Regie Actief uit.
- **Als je het Gielz-dashboard opnieuw importeert, verdwijnt dit tabblad.** Plak het daarna terug.
- **Zet Afwijkende P1 Sensor (Global: Home Energy Meter Sensor) terug op je eigen P1-sensor voordat je het package verwijdert.** Anders zet Gielz de Zendure na een minuut zonder meter stil.
- De automatisering heet in elke versie *Zendure Control Director*, omdat de entity-ID uit de naam komt.

## Disclaimer

Dit is een community-aanvulling, niet van Gielz of Zendure. Gebruik op eigen risico. Controleer wat het met je accu doet, en houd de eerste dagen het logboek op het tabblad Regie in de gaten.
