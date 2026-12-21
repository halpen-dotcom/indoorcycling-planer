# Indoorcycling Planer (mit Spotify-Automatik und Cloud-Sync)

Lektionen planen (Berg-/Flachfahrt-Blöcke, BPM/Herzfrequenz pro Song), als Bibliothek speichern, live durchführen (BPM, HF-Ziel, Timer, Vorschau nächste Songs) — daraus auf Knopfdruck eine Spotify-Playlist mit den exakt gleichen Songs in der exakt gleichen Reihenfolge erstellen, und die Bibliothek optional automatisch zwischen MacBook und iPad abgleichen.

`index.html` ist die komplette App in einer Datei, keine Abhängigkeiten, kein Build-Schritt. Die Bibliothek entspricht dem Stand der Online-Version (claude.ai-Artefakt) zum Zeitpunkt der Erstellung dieser Kopie (21.12.2026). Seit dieser Version merkt sich die App Änderungen auch beim Neuladen/Neuöffnen zuverlässig (vorher ging das in der eigenständigen Datei-Version verloren).

## Einfachster Weg zur Verwendung: GitHub Pages

Für Spotify funktioniert nur eine echte `https://`-Adresse als Redirect-URI (Spotify akzeptiert keine lokale Datei dafür). Darum ist der einfachste und zuverlässigste Weg, die App einmal auf GitHub Pages zu legen und sie von dort auf MacBook und iPad zu nutzen — als ganz normale Webseite, die sich wie eine App anfühlt.

**Einmalige Einrichtung (ca. 5 Minuten):**

1. Auf [github.com](https://github.com) einloggen, neues öffentliches Repository anlegen (z. B. `indoorcycling-planer`).
2. `index.html` hochladen ("Add file" → "Upload files").
3. Unter **Settings → Pages**: Branch `main`, Ordner `/root` auswählen, speichern.
4. Nach 1-2 Minuten läuft die App unter `https://<dein-github-name>.github.io/indoorcycling-planer/`.
5. Auf [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) eine App anlegen, als Redirect-URI genau diese Adresse eintragen, die Client ID kopieren.

**Auf dem MacBook:** die Adresse in Safari/Chrome öffnen, als Lesezeichen setzen oder (Safari, neuere macOS-Versionen) über "Ablage → Zum Dock hinzufügen" als eigenständiges Fenster ohne Adressleiste.

**Auf dem iPad:** die gleiche Adresse in Safari öffnen, dann Teilen-Symbol → "Zum Home-Bildschirm" — danach liegt ein eigenes App-Icon auf dem Home-Bildschirm, startet im Vollbild, kein Safari-Rahmen mehr sichtbar.

Auf jedem Gerät einmal im Spotify-Knopf oben die Client ID eintragen und "Mit Spotify verbinden" antippen — danach bleibt die Verbindung gespeichert.

## Cloud-Sync: Bibliothek automatisch zwischen MacBook und iPad abgleichen

Diese Version hat (anders als die Online-Version über claude.ai) keinen eigenen Server im Hintergrund — Lektionen würden ohne weiteres Zutun nur auf dem Gerät gespeichert, auf dem sie angelegt wurden. Mit dem **☁ Sync**-Knopf oben in der Leiste lässt sich das optional nachrüsten, über eine kostenlose Firestore-Datenbank (Google Firebase). Kein Login nötig, nur ein einmal eingerichteter "Sync-Code", den du auf beiden Geräten identisch einträgst.

**Einmalige Einrichtung (ca. 5 Minuten):**

1. Auf [console.firebase.google.com](https://console.firebase.google.com) mit einem Google-Konto einloggen, "Projekt hinzufügen" wählen, einen beliebigen Namen vergeben (Google Analytics kann dabei abgewählt werden). Der kostenlose "Spark"-Tarif reicht völlig aus.
2. Im Projekt links auf "Build → Firestore Database" gehen, "Datenbank erstellen", Standort frei wählen (z. B. `eur3 (europe-west)`), Modus **"Testmodus"** wählen fürs Erste.
3. Danach unter dem Reiter **"Regeln"** den Text durch folgendes ersetzen und auf "Veröffentlichen" klicken:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /libraries/{syncCode} {
         allow read, write: if true;
       }
     }
   }
   ```
   Das öffnet absichtlich nur genau den einen Dokumentpfad für jeden, der den exakten (zufälligen, schwer zu erratenden) Sync-Code kennt — ausreichend sicher für Lektionsdaten, es sind keine persönlichen oder sensiblen Informationen darin.
4. Links oben auf das Zahnrad → "Projekteinstellungen", unter "Deine Apps" eine **Web-App** hinzufügen (`</>`-Symbol), einen beliebigen Namen vergeben. Im angezeigten Code-Ausschnitt `firebaseConfig` die Werte für **`projectId`** und **`apiKey`** herauskopieren.
5. In der App auf **☁ Sync** klicken, Projekt-ID und API-Key eintragen, bei "Sync-Code" auf "Erzeugen" klicken (oder einen eigenen Code eintragen), auf "Speichern & verbinden" klicken.
6. Auf dem zweiten Gerät (iPad bzw. MacBook) ebenfalls **☁ Sync** öffnen, die gleiche Projekt-ID, den gleichen API-Key und **exakt denselben Sync-Code** eintragen, speichern.

Ab dann gleichen sich Änderungen automatisch ab (die App prüft beim Öffnen der Bibliotheksansicht und danach alle 15 Sekunden). Ohne Cloud-Sync-Einrichtung funktioniert die App genau wie zuvor, einfach pro Gerät lokal gespeichert — Spotify und alles andere ist davon unabhängig nutzbar.

Falls dir das zu umständlich ist, bleibt die Online-Version über claude.ai (mit dem Homescreen-Icon, das du schon eingerichtet hast) die Variante ganz ohne Einrichtung — die synchronisiert automatisch über alle Geräte, hat aber die Spotify-Funktion nicht eingebaut.

## Ohne GitHub Pages: nur zum Anschauen/Planen

`index.html` lässt sich auch einfach per Doppelklick öffnen oder lokal auf ein Gerät übertragen — Planen, Bearbeiten und CSV-/Offline-Export funktionieren dann genauso. Nur die Spotify-Verbindung braucht zwingend die echte Internetadresse von oben, weil Spotify sonst die Anmeldung ablehnt.

## Spotify-Playlist erstellen

Im Editor einer Lektion auf **🎵 Playlist erstellen** klicken. Die App sucht jeden Songtitel (+ Interpret) auf Spotify, legt eine neue private Playlist an und fügt die gefundenen Songs in der richtigen Reihenfolge ein. Nicht gefundene Songs werden am Ende aufgelistet, damit sie von Hand ergänzt werden können.

## Struktur des Codes (in `index.html`)

- `<head>`: Meta-Tags (iOS-Homescreen-Unterstützung), Icon, Styling.
- `<body>`: leere `<div id="app">`, per JavaScript befüllt.
- `<script type="application/json" id="state-json">`: gespeicherte Lektionsdaten.
- `<script id="app-script">`: gesamte App-Logik — BPM-Regeln, Bibliothek, Editor, Live-Ansicht, CSV-/Offline-Export, Spotify-Integration (PKCE-Login, Suche, Playlist-Erstellung), Cloud-Sync (Firestore REST API, Sync-Code statt Login).

## Regeln hinter der Planung

Die inhaltlichen Regeln (BPM-Bereiche, Herzfrequenz-Prinzip, Lektionsaufbau) stehen im Projekt-Gedächtnis unter `indoor_cycling_regeln.md`.
