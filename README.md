# content

Die einzige Quelle für den Produktkatalog und die Ratgeber-Artikel des Energieberatungs-Tools
([energytool-lab/energieberatungstool](https://github.com/energytool-lab/energieberatungstool), Plan in #1201).
Ein gemergter, geprüfter Stand ist nach wenigen Minuten im Tool, ohne Build und ohne Deploy.

```
Änderung (PR, später Staffportal) ──▶ main ──Validate grün──▶ Release content-<SHA> mit content-bundle.tar.gz
                                                                        │ (das Tool fragt alle 5 Minuten nach „latest“)
                                                                        ▼
                                                             Tool tauscht den Katalog ohne Neustart
```

## Was hier liegt

| Ordner | Inhalt | Regeln |
|---|---|---|
| `catalog/` | Produkte und Kosten als CSV, `catalog_meta.json` (Dateien, Prüfsummen, erlaubte Hersteller, Stand) | `catalog/auswahlkriterien.md`; geprüft von den Loadern des Tools |
| `catalog/hersteller.csv` | Herstellerliste: Seiten und Shop-Domains je Hersteller, Quelle der Domains für die Recherche-Läufe; gerechnet wird mit ihr nicht | Namen aus `allowed_manufacturers`; geprüft vom Prüfbefehl des Tools, wenn die Datei da ist |
| `ratgeber/de`, `ratgeber/en` | Ratgeber-Artikel als Markdown | `ratgeber/README.md` |

Beide Ordner kamen am 2026-12-01 Byte für Byte vom Tool-Repo (`backend/data/catalog/`, `frontend/content/ratgeber/`,
Stand `1cffe023`). Pfadangaben in `ratgeber/README.md` beziehen sich noch auf das Tool-Repo; sie werden mit
energytool-lab/energieberatungstool#1204 angepasst.

## Ändern

1. Branch `<name>/<thema>` von `origin/main`, Änderung, Pull Request auf `main`.
2. Die CI (`Validate`) prüft Katalog und Ratgeber mit dem Prüfbefehl des Tools. Rot heißt: nicht mergen.
3. Mergen darf das Kernteam (Paul, Tobi, Michi, Felix), erst nach grüner CI.
4. Nach dem Merge legt `Release` das Bundle an; das Tool übernimmt es beim nächsten Abruf. Fehlt das Bundle (Lauf übersprungen
   oder ausgefallen): Actions → Release → Run workflow auf `main`; das baut es für den Kopf von `main`, wenn Validate dafür grün war.

Lokal prüfen (im Tool-Repo, Backend-venv): `cd backend && python -m src.content.validate <pfad>/content/catalog --ratgeber <pfad>/content/ratgeber`.

Die CI prüft auch die Ratgeber-Artikel (`--ratgeber`, Regeln aus `ratgeber/README.md`, energytool-lab/energieberatungstool#1217).

## Bundle

- Ein Release je grünem Commit auf `main`: Tag `content-<SHA>`, Assets `content-bundle.tar.gz` und
  `content-bundle.tar.gz.sha256`. Das Archiv enthält `catalog/`, `ratgeber/` und `bundle.json` (Commit, Zeitpunkt).
- Der neueste grüne Stand ist das Release „latest“ (`GET /repos/energytool-lab/content/releases/latest`).
- Lesen braucht einen Token mit Lesezugriff auf dieses Repository (Contents: read); schreiben braucht das Tool nie.

## Einrichtung (einmalig)

- Paket `ghcr.io/energytool-lab/energieberatungstool-backend`: diesem Repository Lesezugriff geben
  (Paket-Einstellungen → Manage Actions access). Ohne ihn scheitert `Validate` beim `docker pull`.
- Runner: ohne Angabe der selbst gehostete Runner des Tools (`self-hosted, linux, energy-ci`); er muss für dieses
  Repository freigegeben sein. Anderer Runner: Repository-Variable `RUNNER_LABELS` als JSON-Liste, z. B.
  `["ubuntu-latest"]`.
- `Release` braucht `gh` auf dem Runner.
