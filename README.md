# Jahresbilanz und MwSt

Windows-App: Einnahmen und Ausgaben eines Steuerjahres erfassen, Monatsgrafik, MwSt-Abrechnung (liquidazione IVA) mit Guthaben-Vortrag. Daten bleiben lokal auf dem PC.

## Neue Version veröffentlichen
1. Version in `src-tauri/tauri.conf.json` erhöhen (z. B. 1.0.1).
2. Änderung auf `main` hochladen – der Build startet automatisch und legt Tag und Release selbst an.
3. GitHub Actions baut den Installer und das Release. Installierte Apps bieten das Update beim nächsten Start an.

## Einmalig einrichten (GitHub → Settings → Secrets and variables → Actions)
- `TAURI_SIGNING_PRIVATE_KEY` = Inhalt der Datei `jahresbilanz.key` (NICHT ins Repository hochladen)
- `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` wird nicht gebraucht (Schlüssel hat kein Passwort) – nicht anlegen
