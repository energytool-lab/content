# Ratgeber-Artikel

Jede `.md`-Datei in `de/` und `en/` ist ein Artikel unter `/guide/<slug>`. Diese README ist kein Artikel.

Jeder Artikel gibt es in beiden Sprachen: `de/<datei>.md` und `en/<datei>.md` mit demselben `slug` und demselben `cta.module`; `title`, `description`, `author`, `sources`, `cta.label` und der Text werden übersetzt. Fehlt die englische Fassung, zeigt die Seite die deutsche; der Test `ratgeber-articles.test.ts` schlägt dann fehl.

Aufbau: ein Kopfbereich zwischen zwei `---`-Zeilen, danach der Text.

```
---
title: Lohnt sich ein Batteriespeicher?
description: Ein Satz, der den Artikel zusammenfasst (Vorschau in der Liste).
slug: battery-storage-worth-it
date: 2026-10-15
updated: 2026-10-15
author: Eneriqon
sources:
  - Quelle mit Stand, z. B. [BDEW Standardlastprofile](https://www.bdew.de/), abgerufen 2026-10-15
cta:
  module: storage
  label: Speicher berechnen
---
Text mit Überschriften der Ebene 2 und 3 (`##`, `###`), Absätzen, Listen mit `- `, **fett** und [Links](/pfad).
```

- Pflicht: `title`, `description`, `slug`, `date`, `updated` (JJJJ-MM-TT), `author`, `sources` (mindestens eine). Fehlt etwas, schlägt der Test fehl.
- `slug`: englisch, Kleinbuchstaben, Ziffern und Bindestriche; er ist die Adresse des Artikels (`frontend/AGENTS.md`, Routes and URLs). `terms` ist vergeben: Unter `/guide/terms` liegt die Seite „Begriffe von A bis Z“, ein Artikel mit diesem slug wird beim Laden abgelehnt.
- `cta` ist optional. `module` ist `pv`, `storage`, `dynamicTariff`, `electricVehicle` (führt in die Reise `/check`, die selbst nach den Themen fragt) oder `geg` (führt in die GEG-Reise). Nur setzen, wenn ein Rechner die Frage des Artikels beantwortet.
- Die Überschrift der Seite (H1) kommt aus `title`; im Text gibt es keine Ebene 1.
- Schaubilder stehen als feste Bausteine im Text, kein HTML (Entscheidung Paul, 2026-12-03, `docs/entscheidungen/2026-12-03-frontend-ratgeber-schaubilder.md` im Tool-Repo). Ein Block beginnt mit `::: diagram` und endet mit `:::`; jede andere Zeile, die mit `:::` beginnt, lehnt die Prüfung ab. Die englische Fassung hat dieselben Schaubilder in derselben Reihenfolge.

  ```
  ::: diagram
  type: solar-day
  caption: Mittags lädt der Speicher, abends gibt er den Strom ans Haus ab.
  :::

  ::: diagram
  type: bars
  title: Strom im Leerlauf
  unit: W
  values:
    - Niedrigster Wert der Studie: 4
    - Höchster Wert der Studie: 64
  caption: Spanne der Geräte in der Stromspeicher-Inspektion 2026 der HTW Berlin (S. 26)
  :::

  ::: diagram
  type: warranty
  offers: 60, 80
  caption: Beispiel mit zwei Angeboten. Die Hersteller sagen 60 bis 85 % zu.
  :::

  ::: diagram
  type: coupling
  caption: Bei einer neuen Anlage lädt ein Hybrid-Wechselrichter den Speicher direkt.
  :::

  ::: diagram
  type: price-day
  caption: Der Preis des dynamischen Tarifs folgt dem Börsenstrompreis.
  :::
  ```

  - `solar-day`: Schema eines sonnigen Tages mit Solaranlage und Speicher (Solarstrom, Verbrauch, Speicher lädt und entlädt, Netz). Ohne Zahlen; die Beschriftungen in der Zeichnung kommen aus dem Tool. Felder: `type`, optional `caption`.
  - `bars`: Balkenvergleich. Pflicht `unit` (höchstens 8 Zeichen) und `values` mit 2 bis 6 Zeilen `- Name: Zahl` (Name höchstens 40 Zeichen, Zahl mit Punkt als Dezimalzeichen, höchstens sechs Stellen davor und zwei danach, mindestens ein Wert über 0); optional `title` und `caption`. Für die Zahlen gelten dieselben Regeln wie im Text (Quelle in `sources`, siehe unten).
  - `warranty`: Schema der Leistungsgarantie eines Speichers in zwei Schritten: drei Speicher (neu, 5 und 10 Jahre alt) mit sinkendem Füllstand und der zugesagten Restkapazität zweier Angebote zum Umschalten; dazu ein Zeitbalken, der zeigt, dass eine Grenze für die Strommenge die Garantie früher enden lassen kann. Die Füllstände und Beschriftungen kommen aus dem Tool. Pflicht `offers`: genau zwei ganze Zahlen in Prozent, mit Komma getrennt, je 50 bis 85, die erste kleiner (Angebot A, Angebot B); die Zahlen brauchen eine Quelle in `sources` wie im Text. Optional `caption`.
  - `coupling`: Schema, wo der Speicher am Strom hängt (AC- oder DC-Kopplung), zum Umschalten mit zwei Knöpfen „Neue PV-Anlage“ (ein Hybrid-Wechselrichter, der Solarstrom fließt als Gleichstrom in den Speicher) und „Vorhandene PV-Anlage“ (PV-Wechselrichter und eigener Batterie-Wechselrichter, der Strom wird auf dem Weg in den Speicher zweimal umgewandelt); Module, Speicher, Wechselrichter, Haus und Netz mit Gleich- und Wechselstrom. Ohne Zahlen; Zeichnung und Texte kommen aus dem Tool. Felder: `type`, optional `caption`.
  - `price-day`: Schema eines Tages mit dynamischem Stromtarif: der Preis je Stunde als Stufenlinie gegenüber einem festen Tarif als gerader Linie, zum Umschalten mit zwei Knöpfen „Abends laden“ (18 bis 21 Uhr, im Beispiel über dem festen Tarif) und „Nachts laden“ (1 bis 4 Uhr, im Beispiel darunter). Ohne Zahlen, ein festes Schema des Tools und keine Messwerte; Zeichnung und Texte kommen aus dem Tool. Felder: `type`, optional `caption`.
- Zahlen nur aus den Registern (`backend/data/assumptions/`) und `backend/src/calculation/model_constants.py`, mit Quelle und Stand (`AGENTS.md` §5).
- Ausnahme: Eine Zahl, die keine Rechnung des Tools verwendet und nur den Text belegt (etwa eine Spanne aus einer Studie), darf ohne Registereintrag stehen, wenn `sources` die Fundstelle mit Seite und Abrufdatum nennt. Was rechnet, bleibt im Register; stimmt die Zahl mit einem Registerwert überein, gilt der Registerwert. Ein Registereintrag ginge als Annahme in jedes Ergebnis ein (Entscheidung Paul, 2026-11-26, `docs/entscheidungen/2026-11-26-frontend-ratgeber-zahlen-ohne-register.md`).
