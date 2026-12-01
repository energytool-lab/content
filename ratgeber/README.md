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
- Zahlen nur aus den Registern (`backend/data/assumptions/`) und `backend/src/calculation/model_constants.py`, mit Quelle und Stand (`AGENTS.md` §5).
- Ausnahme: Eine Zahl, die keine Rechnung des Tools verwendet und nur den Text belegt (etwa eine Spanne aus einer Studie), darf ohne Registereintrag stehen, wenn `sources` die Fundstelle mit Seite und Abrufdatum nennt. Was rechnet, bleibt im Register; stimmt die Zahl mit einem Registerwert überein, gilt der Registerwert. Ein Registereintrag ginge als Annahme in jedes Ergebnis ein (Entscheidung Paul, 2026-11-26, `docs/entscheidungen/2026-11-26-frontend-ratgeber-zahlen-ohne-register.md`).
