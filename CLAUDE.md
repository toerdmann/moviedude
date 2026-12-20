# MovieDude – Projektnotizen für Claude

Details zu Aufbau und Änderungen: `docs/ARCHITEKTUR.md`. Aktueller Stand und nächste Schritte: `STAND.md`.

Private Filmauswahl-App von Tobias („Dude“) und seiner Frau Sarah. Sprache im Umgang: Deutsch, locker, kurz.
Live: https://toerdmann.github.io/moviedude/ (GitHub Pages, Branch `main`, Root).

## Aufbau
- Reine statische Seite: `index.html`, `style.css`, Logik in `js/` (kein Build, klassische Skripte mit gemeinsamem globalem Scope, Reihenfolge in `index.html`): `base` → `tmdb` → `db` → `library` → `list` → `dialogs` → `discover` → `start`. `config.js` enthält Supabase-URL und publishable key (öffentlich ok).
- Filmdaten live von TMDB im Browser (Key liegt in Supabase `household.tmdb_key`, nie im Code). Verfügbarkeit Region DE (JustWatch über TMDB).
- Supabase (Org „Nubsicorp“, Projekt `moviedude`): Login per Mail-Link oder Passwort. Schema in `supabase/schema.sql`
  (Mail-Adressen dort nur als Platzhalter – echte Adressen nie ins öffentliche Repo).
  - `members`: Gästeliste, Rollen `owner` (Tobias) und `partner` (Sarah).
  - `household`: tmdb_key, services, shelf (Regal-Zuordnung für Sarah), match (TMDB-Zuordnungen), shelf_extra (per „+ Film“ eingetragene Discs).
  - `marks`: persönliche Markierungen pro Film (hidden, seen, unseen, extra, snooze, lists).
  - `prefs`: lists, lastSeen, ratedDone (altes `tray` wird beim Start einmalig nach `shared_items`/`tonight` übernommen).
  - `shared_items`: `list_id='ours'` = gemeinsame Liste „Unsere“; `list_id='noov'` = Prime ohne englischen O-Ton (mit Datum); `list_id='tonight'` = gemeinsames „Heute Abend“ (Sterne sehen beide, Stern legt den Film auch in „Unsere“).
- Ohne Supabase-Config zeigt die App nur einen Hinweis (der alte Browser-only-Modus aus Etappe 1 ist entfernt).

## Daten aktualisieren
- Letterboxd: Tobias schickt den ZIP-Export → `python3 -I scripts/import_letterboxd.py <zip>` (schreibt watchlist/watched/ratings.json und listet, was neu ist). Keine Schreib-API zu Letterboxd, kein Scraping.
- MyMovies: `python3 -I scripts/import_mymovies.py <Collection.csv>` → `data/shelf.json`. Regeln (Sarahs Filme usw.) stehen oben im Skript.
- Einzelne gekaufte Filme trägt Tobias selbst über „+ Film“ ein.

## Regeln
- Vor jedem Push: `bash tests/run.sh` (Smoke-Test + Browser-Test + Datenbank-Regeln). Neue Features bekommen Checks in `tests/e2e.cjs`.
- Commits immer als `toerdmann <340679489+toerdmann@users.noreply.github.com>`, nie mit Gmail-Adresse.
- Cache-Version (`?v=` in `index.html`) setzt `tests/run.sh` automatisch über `scripts/bump.sh`, sobald App-Dateien geändert sind.
- Größere Features erst als Konzept besprechen, dann bauen.
- Am Ende jeder Session `STAND.md` aktualisieren (Datum, Stand, Als Nächstes, Letzte Session) und mit committen.
- Verfügbarkeit: „Heute verfügbar“ = eigenes Regal oder aktiver Dienst; Prime zählt nicht bei englischem Original ohne O-Ton (noov).
- Trailer: bei englischem Original englisch, sonst deutsch.

## Offene Ideen
- Homescreen-App (PWA) mit Icon.
- Automatische Prüfung „Prime mit O-Ton?“ (z. B. Streaming Availability API) – Daten dafür sind vorbereitet (noov mit Datum).
- Serien (z. B. Doku-Zweiteiler) unterstützen.
- Sprüche im Kopf irgendwann auf 69 ausbauen.
- Automatischer Letterboxd-Sync bräuchte eine saubere Lösung (offizielle API nicht frei verfügbar).
