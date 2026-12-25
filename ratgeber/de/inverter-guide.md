---
title: Der Wechselrichter: was er macht und worauf es ankommt
description: Welche Arten von Wechselrichtern es gibt, was AC- und DC-Kopplung für Ihr Haus bedeutet und worauf Sie bei Größe, Wirkungsgrad, Garantie und Ersatzstrom achten.
slug: inverter-guide
date: 2026-11-29
updated: 2026-12-12
author: Eneriqon
sources:
  - HTW Berlin und aquu: Stromspeicher-Inspektion 2026 (März 2026), Hybrid-Wechselrichter und Batterie-Wechselrichter, Garantiebedingungen, Ersatzstrom, Begrenzung der Einspeisung, § 14a, [PDF](https://solar.htw-berlin.de/wp-content/uploads/HTW-aquu-Stromspeicher-Inspektion-2026.pdf), abgerufen 2026-11-29
  - HTW Berlin: Neue Testsieger der Stromspeicher-Inspektion 2026 (5. März 2026), [Seite](https://solar.htw-berlin.de/publikationen/neue-testsieger-der-stromspeicher-inspektion-2026/), abgerufen 2026-11-29
  - HTW Berlin: Wirkungsgradrekord in der Stromspeicher-Inspektion 2025 (6. Februar 2025), [Seite](https://solar.htw-berlin.de/publikationen/wirkungsgradrekord-stromspeicher-inspektion-2025/), abgerufen 2026-11-29
  - Fraunhofer ISE: Aktuelle Fakten zur Photovoltaik in Deutschland (Fassung 11.11.2026), [PDF](https://www.ise.fraunhofer.de/content/dam/ise/de/documents/publications/studies/aktuelle-fakten-zur-photovoltaik-in-deutschland.pdf), abgerufen 2026-11-29
  - HTW Berlin: Testsieger der Stromspeicher-Inspektion 2024 (31. Januar 2024), [Seite](https://solar.htw-berlin.de/publikationen/testsieger-stromspeicher-inspektion-2024/), abgerufen 2026-11-29; Absatz zum Teillastwirkungsgrad (10-kW-Wechselrichter bei 200 W Abgabe: 71 bis 92 %, beim schwächsten Gerät 282 W Entladeleistung des Speichers), erneut abgerufen 2026-12-12
  - Bundesnetzagentur: § 14a EnWG Steuerbare Verbrauchseinrichtungen, [Seite](https://www.bundesnetzagentur.de/DE/Vportal/Energie/SteuerbareVBE/artikel.html), abgerufen 2026-11-29
  - Eneriqon, Rechenweg Speicher: Aufteilung nach vorhandener oder neuer PV-Anlage (`backend/src/api/endpoints/products.py`, `backend/src/calculation/model_constants.py`)
cta:
  module: storage
  label: Speicher für Ihr Haus prüfen
---
Dieser Text erklärt, was ein Wechselrichter macht und worauf es im Angebot ankommt. Er empfiehlt keinen Hersteller.

## Was der Wechselrichter macht

Die Module auf dem Dach erzeugen Gleichstrom. Der Wechselrichter wandelt den Gleichstrom der Module in netzkonformen Wechselstrom um.

## Die drei Arten

- **PV-Wechselrichter:** Er gehört zur PV-Anlage und wandelt nur den Strom der Module um.
- **Hybrid-Wechselrichter:** PV-Anlage und Speicher hängen an einem Gerät. Der Speicher wird auf der Gleichstromseite geladen (DC-gekoppelt). Rund 90 % der neuen Speicher hatten 2025 einen Hybrid-Wechselrichter.
- **Batterie-Wechselrichter:** Er gehört zum Speicher, der später zu einer vorhandenen PV-Anlage dazukommt (AC-gekoppelt). PV-Wechselrichter und Batterie-Wechselrichter stehen dann getrennt nebeneinander.

## AC- oder DC-Kopplung: Was gilt bei Ihnen?

Die Kopplung sagt, an welcher Stelle der Speicher am Strom hängt.

- **Neue PV-Anlage:** Ein Hybrid-Wechselrichter lädt den Speicher direkt (DC-Kopplung).
- **Vorhandene PV-Anlage:** Der PV-Wechselrichter bleibt. Der Speicher kommt mit einem eigenen Batterie-Wechselrichter dazu und lädt über die Wechselstromseite (AC-Kopplung).

::: diagram
type: coupling
caption: Bei einer neuen Anlage lädt ein Hybrid-Wechselrichter den Speicher direkt, bei einer vorhandenen kommt ein Batterie-Wechselrichter dazu.
:::

Wir gehen von dieser Aufteilung aus: Bei einer neuen Anlage rechnen wir mit einem Hybrid-Wechselrichter, bei einer vorhandenen mit einem Speicher mit eigenem Batterie-Wechselrichter.

Bei der AC-Kopplung geht beim Laden über den Batterie-Wechselrichter zusätzlich ein kleiner Teil des Stroms verloren. Bei der DC-Kopplung geht beim Umwandeln meist etwas weniger Strom verloren. Beispiel Kostal: 0,4 Prozentpunkte weniger Verluste bei DC-Kopplung. Das effizienteste System des Tests 2025 war trotzdem AC-gekoppelt. Das einzelne Gerät zählt also mehr als die Bauart.

## Die Größe im Verhältnis zu den Modulen

Wechselrichter werden oft etwas kleiner gewählt als die Leistung der Module. Der Grund: Module erreichen ihre Nennleistung selten. In Deutschland liegt die Modulleistung im Mittel knapp 10 % über der Wechselrichterleistung.

Seit Februar 2025 müssen neue PV-Anlagen ohne Smart Meter (intelligentes Messsystem) die Einspeisung ins Netz auf 60 % der Modulleistung begrenzen.

## Wirkungsgrad: auch bei kleiner Last

Der Wirkungsgrad sagt, wie viel vom Strom beim Umwandeln ankommt. Gute Hybrid-Wechselrichter wandeln im Mittel mehr als 96,9 % um, der beste im Test 98,2 %.

Bei kleiner Last sinkt der Wirkungsgrad deutlich. Das betrifft vor allem die Nacht, wenn der Speicher nur wenige hundert Watt abgibt. In der Inspektion 2024 lag der Wirkungsgrad bei 200 Watt zwischen 71 und 92 %. Auch im Standby verbrauchten die getesteten Systeme Strom, im Mittel 13 Watt. Wir berücksichtigen beim Entladen des Speichers, dass kleine Lasten schlechter umgewandelt werden.

::: diagram
type: bars
title: Strom für 200 Watt im Haus
unit: W
values:
  - Kommt im Haus an: 200
  - Gibt der Speicher ab, schwächstes Gerät: 282
caption: Wechselrichter mit dem niedrigsten Wirkungsgrad im Test, 71 % bei 200 Watt. Stromspeicher-Inspektion 2024 der HTW Berlin.
:::

Datenblattwerte waren in Tests teils etwa 2 Prozentpunkte zu hoch. Vergleichen Sie Geräte deshalb möglichst mit unabhängigen Messungen.

## Garantie

Bei den getesteten Speichersystemen gaben die Hersteller 5 bis 15 Jahre Produktgarantie, teils nur mit Registrierung. Ohne Registrierung galten teils nur 2 oder 5 Jahre. Achten Sie im Angebot darauf, ob die Garantie eine Registrierung verlangt und wie lange sie ohne gilt. Mehr zur Garantie steht im [Ratgeber zum Speicherkauf](/guide/battery-storage-buying-guide).

## Notstrom und Ersatzstrom: Zusatzteile sind nötig

Alle 2026 getesteten Systeme können bei einem Netzausfall teilweise oder ganz weiter versorgen. Dafür brauchen sie aber Zusatzteile, zum Beispiel einen Netztrennschalter oder einen Umschalter für Ersatzstrom (Backup-Switch). Fragen Sie im Angebot danach, ob diese Teile enthalten sind.

Die Leistung im Ersatzstrombetrieb liegt je nach Gerät zwischen 4,6 und 12,5 kW.

Ein Beispiel aus der Studie: Beim Fronius GEN24 gibt es eine Notstrom-Steckdose (PV Point) mit bis zu 3 kW. Sie braucht genug Sonne. Das ganze Haus versorgt das Gerät nur zusammen mit einem Speicher.

Bei der Frage zum Stromausfall legen Sie fest, was weiterlaufen soll.

## Günstigeres Netzentgelt (§ 14a EnWG)

Ein Speicher mit mehr als 4,2 kW Netzbezug fällt seit dem 1. Januar 2024 unter § 14a EnWG; das betrifft nur den Strombezug, nicht die Einspeisung der PV-Anlage. Was das bedeutet, steht im [Ratgeber zum Stromtarif](/guide/electricity-tariff-guide).

## Geräte und Gesetze ändern sich

Die Angaben stammen aus den unten genannten Quellen, Stand 12.12.2026. Neue Geräte und neue Regeln können sie ändern. Ob und wie ein Speicher zu Ihrem Haus passt, können Sie bei uns prüfen.
