# MovieDude – aktueller Stand

Zuletzt aktualisiert: 20.12.2026

## Was ist MovieDude?
Private Filmauswahl-App von Tobias und Sarah. Sie beantwortet die Frage „Was schauen wir heute?“: Watchlists („Meine“, „Unsere“), Verfügbarkeit auf den eigenen Streamingdiensten (Region DE, über TMDB/JustWatch) oder im eigenen Regal (MyMovies), Genre-Filter, Swipe-Modus „Entdecken“, gemeinsame „Heute Abend“-Auswahl. Sarah hat einen eigenen, eingeschränkten Zugang (Rolle „partner“).

## Technik
Statische Web-App ohne Build (HTML/CSS/JS in `js/`), gehostet auf GitHub Pages. Login und Sync über Supabase (Org „Nubsicorp“, Projekt `moviedude`), Filmdaten live von TMDB. Daten kommen aus Letterboxd-ZIP und MyMovies-CSV, die die Skripte in `scripts/` einlesen. Details: `CLAUDE.md` und `docs/ARCHITEKTUR.md`.

## Stand
- Läuft live, Etappe 2 (Login, Sync zwischen beiden Accounts) ist umgesetzt.
- Der Code ist in thematische Dateien unter `js/` aufgeteilt (ehemals `app.js`).
- Es gibt eine Testsuite (`bash tests/run.sh`: Smoke, Playwright-E2E, Datenbankregeln).
- Drin sind auch die „noch zu bewerten“-Liste und die Regel „Prime ohne englischen O-Ton zählt nicht“ (manuell markiert).
- Letzte Code-Änderung: 15.11.2026.

## Als Nächstes
Kein fest geplanter Schritt. Offene Ideen (siehe `CLAUDE.md`):
- Homescreen-App (PWA) mit Icon
- Automatisch prüfen, ob Prime-Filme einen O-Ton haben (z. B. Streaming Availability API)
- Serien unterstützen (z. B. Doku-Zweiteiler)
- Sprüche im App-Kopf auf 69 ausbauen
- Automatischer Letterboxd-Sync (noch keine saubere Lösung, die offizielle API ist nicht frei verfügbar)

## Wo liegt was?
- Code: GitHub, `toerdmann/moviedude` (öffentlich, privater Account)
- Live: https://toerdmann.github.io/moviedude/
- Datenbank: Supabase, Projekt `moviedude`
- Lokal: keine feste Kopie auf Tobias' Mac. Gearbeitet wird über Claude in einer Cloud-Sandbox, Exporte hängt Tobias im jeweiligen Chat an.

## Letzte Session
20.12.2026: `STAND.md` angelegt, Regel zur Pflege in `CLAUDE.md` ergänzt.
