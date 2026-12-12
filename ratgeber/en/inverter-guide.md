---
title: The inverter: what it does and what matters
description: Which kinds of inverters there are, what AC and DC coupling mean for your house and what to look for in size, efficiency, warranty and backup power.
slug: inverter-guide
date: 2026-11-29
updated: 2026-12-12
author: Eneriqon
sources:
  - HTW Berlin and aquu: Stromspeicher-Inspektion 2026 (battery storage inspection, in German; March 2026), hybrid inverters and battery inverters, warranty terms, backup power, limiting of feed-in, § 14a, [PDF](https://solar.htw-berlin.de/wp-content/uploads/HTW-aquu-Stromspeicher-Inspektion-2026.pdf), retrieved 2026-11-29
  - HTW Berlin: Neue Testsieger der Stromspeicher-Inspektion 2026 (new test winners of the battery storage inspection 2026, in German; 5 March 2026), [page](https://solar.htw-berlin.de/publikationen/neue-testsieger-der-stromspeicher-inspektion-2026/), retrieved 2026-11-29
  - HTW Berlin: Wirkungsgradrekord in der Stromspeicher-Inspektion 2025 (efficiency record in the battery storage inspection 2025, in German; 6 February 2025), [page](https://solar.htw-berlin.de/publikationen/wirkungsgradrekord-stromspeicher-inspektion-2025/), retrieved 2026-11-29
  - Fraunhofer ISE: Aktuelle Fakten zur Photovoltaik in Deutschland (current facts on photovoltaics in Germany, in German; version of 2026-11-11), [PDF](https://www.ise.fraunhofer.de/content/dam/ise/de/documents/publications/studies/aktuelle-fakten-zur-photovoltaik-in-deutschland.pdf), retrieved 2026-11-29
  - HTW Berlin: Testsieger der Stromspeicher-Inspektion 2024 (test winners of the battery storage inspection 2024, in German; 31 January 2024), [page](https://solar.htw-berlin.de/publikationen/testsieger-stromspeicher-inspektion-2024/), retrieved 2026-11-29; paragraph on part-load efficiency (10 kW inverters at 200 W output: 71 to 92 %, with the weakest device the storage discharges 282 W), retrieved again 2026-12-12
  - Bundesnetzagentur (Federal Network Agency): § 14a EnWG Steuerbare Verbrauchseinrichtungen (controllable consumption devices, in German), [page](https://www.bundesnetzagentur.de/DE/Vportal/Energie/SteuerbareVBE/artikel.html), retrieved 2026-11-29
  - Eneriqon, calculation path for storage: split by existing or new PV system (`backend/src/api/endpoints/products.py`, `backend/src/calculation/model_constants.py`)
cta:
  module: storage
  label: Check a battery storage for your house
---
This text explains what an inverter does and what to look for in an offer. It does not recommend a manufacturer.

## What the inverter does

The modules on the roof produce direct current. The inverter converts the direct current of the modules into alternating current that meets the grid requirements.

## The three kinds

- **PV inverter:** It belongs to the PV system and converts only the power of the modules.
- **Hybrid inverter:** The PV system and the battery storage connect to one device. The storage is charged on the direct current side (DC-coupled). About 90 % of the new home battery systems had a hybrid inverter in 2025.
- **Battery inverter:** It belongs to a storage that is added later to an existing PV system (AC-coupled). The PV inverter and the battery inverter then stand next to each other, separately.

## AC or DC coupling: what applies to you?

The coupling says where the storage connects to the power.

- **New PV system:** A hybrid inverter charges the storage directly (DC coupling).
- **Existing PV system:** The PV inverter stays. The storage comes with its own battery inverter and charges via the alternating current side (AC coupling).

::: diagram
type: coupling
caption: With a new system a hybrid inverter charges the storage directly; with an existing one a battery inverter is added.
:::

We assume this split: for a new system we calculate with a hybrid inverter, for an existing one with a storage that has its own battery inverter.

With AC coupling, a small part of the power is also lost when charging through the battery inverter. With DC coupling, usually a little less power is lost in converting. Example Kostal: 0.4 percentage points less loss with DC coupling. Even so, the most efficient system of the 2025 test was AC-coupled. So the individual device counts for more than the type.

## Size compared with the modules

Inverters are often chosen somewhat smaller than the power of the modules. The reason: modules rarely reach their nominal power. In Germany, the module power is on average just under 10 % above the inverter power.

Since February 2025, new PV systems without a smart meter (intelligent metering system) must limit the feed-in to the grid to 60 % of the module power.

## Efficiency: also at low load

Efficiency says how much of the power arrives after the conversion. Good hybrid inverters convert more than 96.9 % on average, the best in the test 98.2 %.

At low load, efficiency drops clearly. This matters mostly at night, when the storage delivers only a few hundred watts. In the 2024 inspection, efficiency at 200 watts was between 71 and 92 %. The tested systems also used power on standby, 13 watts on average. When the storage discharges, we take into account that small loads are converted less well.

::: diagram
type: bars
title: Power for 200 watts in the house
unit: W
values:
  - Arrives in the house: 200
  - Storage delivers, weakest device: 282
caption: Inverter with the lowest efficiency in the test, 71 % at 200 watts. Battery storage inspection 2024 of HTW Berlin.
:::

Data sheet values were in tests sometimes about 2 percentage points too high. So compare devices with independent measurements where possible.

## Warranty

For the tested storage systems, the manufacturers gave 5 to 15 years of product warranty, partly only with registration. Without registration it was partly only 2 or 5 years. In an offer, check whether the warranty requires registration and how long it lasts without. More on the warranty is in the [guide on buying a storage](/guide/battery-storage-buying-guide).

## Emergency power and backup power: additional parts are needed

All systems tested in 2026 can supply the house partly or fully during a grid outage. For this they need additional parts, for example a grid disconnection switch or a changeover switch for backup power (backup switch). Ask in the offer whether these parts are included.

The power in backup operation is between 4.6 and 12.5 kW, depending on the device.

An example from the study: the Fronius GEN24 has an emergency power socket (PV Point) with up to 3 kW. It needs enough sun. The device supplies the whole house only together with a storage.

In the question about the power outage, you set what should keep running.

## Lower grid fee (§ 14a EnWG)

Since 1 January 2024, a storage that draws more than 4.2 kW from the grid falls under § 14a EnWG; this concerns only the power drawn, not the feed-in of the PV system. What that means is in the [guide on electricity tariffs](/guide/electricity-tariff-guide).

## Devices and laws change

The information comes from the sources above, as of 12 December 2026. New devices and new rules can change it. Whether and how a storage suits your house, you can check with us.
