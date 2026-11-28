# Hitraten – Musik-Ratespiel mit Spotify

Eine Web-App für den Homescreen. Sie zieht zufällig Songs aus über 900 Klassikern (1960–2010) und lässt sie über die Spotify-App auf dem Handy laufen. Wer das Handy hat, ist Spielleiter und sieht Titel, Interpret und Jahr. Die anderen raten.

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App (Songliste, Design, Logik) |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | Name und Icon für den Homescreen |

## Einrichtung

### 1. Auf GitHub Pages stellen
1. Auf github.com ein neues **öffentliches** Repository anlegen, z. B. `hitraten`.
2. Alle Dateien aus diesem Ordner hochladen (*Add file → Upload files*).
3. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → *Save*.
4. Nach ca. 1 Minute läuft die App unter `https://DEINNAME.github.io/hitraten/`.

### 2. Spotify-App anlegen (braucht Spotify Premium)
1. <https://developer.spotify.com/dashboard> öffnen und mit deinem Spotify-Konto anmelden.
2. **Create app**: Name und Beschreibung beliebig.
   - **Redirect URI**: genau die Adresse aus Schritt 1.4, inkl. Schrägstrich am Ende, z. B. `https://DEINNAME.github.io/hitraten/`
     (Die App zeigt dir die richtige Adresse unter *Einstellungen* an.)
   - Bei den APIs **Web API** anhaken.
3. Die **Client ID** kopieren.
4. Falls später „Zugriff verweigert“ oder ein 403-Fehler kommt: unter **User Management** deinen Namen und die E-Mail deines Spotify-Kontos eintragen.

### 3. Aufs Handy
1. Die Adresse auf dem Handy öffnen.
   - iPhone: Safari → Teilen → *Zum Home-Bildschirm*
   - Android: Chrome → ⋮ → *Zum Startbildschirm hinzufügen*
2. **Die App vom Homescreen aus öffnen.** Auf dem iPhone hat die Homescreen-App einen eigenen Speicher, deshalb musst du dich dort einloggen.
3. Client ID einfügen → *Mit Spotify verbinden*.

## Spielen
- Vorher **die Spotify-App einmal öffnen**. Erst dann taucht das Handy bei Spotify als Abspielgerät auf. Falls nicht, zeigt die App einen Knopf *Spotify öffnen*. Danach einfach zurückwechseln, dann geht es automatisch weiter.
- *Spielen*: Anzahl (10–200) und Zeitraum wählen → *Spiel starten*.
- Steuerung: vorheriger Song · von vorne · Play/Pause · nächster Song.
- Schon gespielte Songs kommen erst wieder dran, wenn alle anderen im Zeitraum durch sind.

## Songs anpassen
- **Songs**: einzelne Songs an- oder abwählen, mit *Sichtbare an/aus* ganze Suchergebnisse (z. B. „1975“ oder „ABBA“) auf einmal.
- Auf einen Song tippen: Titel, Interpret oder **Jahr korrigieren**. Bei falschem Track lässt sich der richtige über *Anderen Track wählen* zuordnen.
- **+ Song suchen**: beliebige Songs von Spotify hinzufügen.
- **Playlist importieren**: Spotify gibt Apps nur die Songs aus **eigenen** Playlists heraus. Fremde Playlists also zuerst in eine eigene kopieren.
- Spotify liefert beim Hinzufügen das Album-Jahr. Bei Remastern oder Best-ofs stimmt es oft nicht und muss von Hand korrigiert werden.
- *Einstellungen → Exportieren/Importieren* sichert alles als Datei, z. B. um es auf ein zweites Handy zu übertragen.

## Gut zu wissen
- Gefunden werden die Songs beim ersten Abspielen über die Spotify-Suche, danach bleibt die Zuordnung gespeichert. Mit *Songs → Alle prüfen* lassen sich alle vorab suchen.
- Die Jahre in der Liste sind die Erstveröffentlichung (meist der Single-Release). Bei manchen Songs kann man darüber streiten. Einfach anpassen.
- Im Sperrbildschirm und in der Spotify-App sieht man den Songtitel. Das stört nur, wenn andere aufs Handy schauen können.
- Spotify erlaubt im Entwicklermodus maximal 5 Nutzer pro App. Für dich allein reicht das.
