# MGD eBook

**EPUB-Dateien in WordPress hochladen, verlinken und mit Cover und Vorschau-Fenster anzeigen.**

Ein Plugin von [Michael Gahn DESIGN](https://michael-gahn.de). Läuft mit WordPress 6.5 oder neuer und PHP 8.1 oder neuer. Lizenz: GPL-2.0-or-later.

---

## Neu in 2.5.8

- Ist der Lizenzserver nicht erreichbar, bleibt Pro jetzt 7 Tage an. Danach läuft das Plugin mit den Free-Funktionen weiter.
- Klarere Hinweise im Lizenzmenü.

## Neu in 2.5.7

- MGD Tools hat ein neues Design: Das Menü ist in Gruppen aufgeteilt, die Lizenz-Seite ist übersichtlicher.
- "Pro buchen" siehst du nur noch ohne Pro. Mit Pro gibt es "Konto verwalten".

## Was ist das?

Eine **EPUB-Datei** ist ein E-Book. Sie funktioniert auf Tolino, Kobo, Apple Books und in vielen Lese-Apps.

WordPress erlaubt normalerweise keine EPUB-Dateien. Dieses Plugin ändert das:

1. Du bekommst im WordPress-Menü den Punkt **MGD Tools** mit der Seite **eBook**.
2. Dort lädst du EPUB-Dateien hoch.
3. Zu jeder Datei bekommst du:
   - einen **Link** (zum Verlinken, zum Beispiel bei einem Button im Divi Editor),
   - einen **Shortcode** (zeigt das Cover; ein Klick öffnet ein Fenster mit Infos und einem Download-Button).

> **Was ist ein Shortcode?** Ein kurzer Text in eckigen Klammern, zum Beispiel `[mgd_ebook id="12"]`. Du fügst ihn in eine Seite ein. WordPress ersetzt ihn dann durch das Cover.

## Installieren (Schritt für Schritt)

1. Lade die neueste ZIP-Datei herunter: [Releases](https://github.com/MichaelGahnDESIGN/MGD-eBook-WordPress/releases). Die Datei heißt zum Beispiel `mgd-ebook-2.5.8.zip` (die Zahl ändert sich mit jeder Version).
2. Öffne in WordPress: **Plugins → Installieren → Plugin hochladen**.
3. Wähle die ZIP-Datei aus und klicke auf **Jetzt installieren**.
4. Klicke auf **Plugin aktivieren**.
5. Links im Menü erscheint jetzt **MGD Tools**. Dort ist die Seite **eBook**.

**Updates:** Neue Versionen erscheinen ganz normal unter **Dashboard → Aktualisierungen**, genau wie bei den anderen MGD-Plugins. WordPress fragt dafür bei theme.michael-gahn.de nach der neuesten Version und prüft die Datei vor dem Einspielen (Prüfsumme). Das Update startest du selbst mit einem Klick, es läuft nie automatisch.

## Benutzen

### EPUB hochladen

1. Klicke im Menü auf **MGD Tools → eBook**.
2. Klicke bei „EPUB hochladen“ auf **Dateien auswählen**. Du kannst mehrere Dateien auf einmal wählen.
3. Klicke auf **Hochladen**.
4. Oben erscheint eine Meldung. Grün heißt: hat geklappt. Rot heißt: diese Datei wurde abgelehnt, mit Grund.

Das Plugin liest beim Hochladen automatisch **Titel, Autor, Beschreibung und Cover** aus der Datei.

### Nur verlinken (zum Beispiel im Divi Editor)

1. Gehe zu **eBook** und suche das Buch in der Liste.
2. Klicke bei „Download-Link mit Zähler“ auf **Kopieren**. Dann wird jeder Download gezählt. (Der „Direkte Link zur Datei“ geht auch, zählt aber nicht mit.)
3. Öffne die Seite im Divi Editor. Wähle einen Button oder einen Text aus.
4. Füge den Link als Ziel (URL) ein.

Besucher laden die Datei dann direkt herunter.

### Cover mit Vorschau-Fenster

1. Gehe zu **eBook** und klicke beim Buch auf **Shortcode kopieren**.
2. Füge den Shortcode im Divi Editor in ein **Text-Modul** ein (oder in ein **Code-Modul**).
3. Speichere die Seite.

Besucher sehen das Cover. Ein Klick darauf öffnet ein Fenster mit Titel, Autor, Beschreibung und dem Download-Button.

**Beispiele:**

| Du schreibst | Das passiert |
| --- | --- |
| `[mgd_ebook id="12"]` | Cover in Standardgröße (220 Pixel breit) mit Titel darunter |
| `[mgd_ebook id="12" width="300"]` | Cover ist 300 Pixel breit |
| `[mgd_ebook id="12" caption="no"]` | Kein Titel unter dem Cover |
| `[mgd_ebook id="12" button="Jetzt laden"]` | Der Download-Button heißt „Jetzt laden“ |

Die Zahl bei `id` steht schon im kopierten Shortcode. Du musst sie nicht selbst suchen.

### Cover ändern

Das Cover aus der EPUB-Datei passt nicht oder fehlt? Du kannst ein eigenes Bild nehmen:

1. Gehe zu **eBook** und klicke beim Buch auf **Cover ändern**.
2. Klicke auf **Bild aus Mediathek wählen …**. Dort kannst du ein vorhandenes Bild auswählen oder ein neues hochladen.
3. Verschiebe das Bild im Rahmen mit der Maus (oder den Pfeiltasten). Mit dem Regler **Größe** (oder den Tasten **+** und **-**) vergrößerst du es. Der Rahmen zeigt genau den Ausschnitt, der später als Cover erscheint.
4. Klicke auf **Cover speichern**.

Das bisherige Cover kannst du im selben Fenster nochmal neu ausschneiden. Mit **Original aus der EPUB wiederherstellen** holst du das ursprüngliche Cover zurück.

Tipp: Bücher-Cover sind meist im Format 2 zu 3 (hoch). Der Rahmen hat dieses Format.

### Mit dem Divi Builder (Divi 5)

1. Seite im Divi Builder öffnen.
2. Modul hinzufügen und **MGD eBook** oder **MGD Bücherregal** suchen.
3. Bei **MGD eBook** das Buch aus der Liste wählen. Bei **MGD Bücherregal** eine Reihe wählen oder die IDs eintragen.
4. Breite, Bildunterschrift und Knopftext nach Wunsch einstellen. Abstände, Rahmen und Animation gehen wie bei jedem Divi-Modul.

Die Vorschau im Builder zeigt sofort das echte Cover. Klicks auf das Cover öffnen im Builder kein Fenster, das geht erst auf der fertigen Seite.

### Farbe anpassen

Die Knöpfe sind ab Werk dunkelrot. Eine andere Farbe (im Beispiel fast Schwarz) geht mit einer Zeile CSS (zum Beispiel in Divi unter Theme-Optionen → Benutzerdefiniertes CSS):

```css
.mgd-ebook, .mgd-ebook-regal { --mgd-ebook-accent: #1c1c1c; }
```

### Bücherregal (mehrere Bücher nebeneinander)

| Du schreibst | Das passiert |
| --- | --- |
| `[mgd_ebook_regal ids="12,15,9"]` | Drei Bücher nebeneinander, genau in dieser Reihenfolge |
| `[mgd_ebook_regal reihe="Spuren & Stimmen aus Allverund"]` | Alle Bücher dieser Reihe, sortiert nach Band |
| `[mgd_ebook_regal reihe="…" width="150"]` | Kleinere Cover |

Die Reihe und den Band trägst du beim Buch unter **Angaben, Anzeige und Leseprobe** ein. Auf dem Handy stehen immer zwei Bücher nebeneinander.

### Angaben ändern und auswählen, was angezeigt wird

1. Klicke beim Buch auf **Angaben, Anzeige und Leseprobe**.
2. Trage ein, was du ändern möchtest, zum Beispiel den richtigen Titel. Leere Felder nehmen den Wert aus der EPUB-Datei (er steht grau im Feld).
3. Bei **Im Vorschau-Fenster anzeigen** hakst du an, was Besucher sehen sollen.
4. Klicke auf **Speichern**.

### Leseprobe

1. Klicke beim Buch auf **Angaben, Anzeige und Leseprobe**.
2. Haken bei **Leseprobe im Vorschau-Fenster zeigen** setzen und die Zahl der Seiten wählen (1 bis 10).
3. **Speichern**. Das Plugin liest die Seiten einmal aus der Datei.

Besucher sehen dann im Vorschau-Fenster **Leseprobe lesen**. Gezeigt werden Text und Bilder der ersten Seiten. Bei Büchern mit festem Seitenlayout (zum Beispiel aus Affinity) sieht das nicht genau aus wie im E-Book-Reader, aber alles ist lesbar.

### eBooks verkaufen (mit WooCommerce)

Du kannst kostenlose und kostenpflichtige eBooks gleichzeitig anbieten. Dafür muss WooCommerce installiert und eingerichtet sein (Zahlungsarten, Rechtstexte).

1. Beim Buch **Angaben, Anzeige und Leseprobe** öffnen.
2. Unten bei **Verkauf (WooCommerce)** auf **Verkaufen** stellen.
3. Einen Preis eintragen (zum Beispiel `4,99`). Bei **Produkt** „neues Produkt anlegen“ lassen oder ein vorhandenes einfaches Produkt wählen.
4. **Speichern**.

Was dann passiert:

- Das Plugin legt ein WooCommerce-Produkt an (virtuell, zum Herunterladen) oder nutzt das gewählte Produkt.
- Die EPUB-Datei wird in den geschützten WooCommerce-Ordner verschoben. Nur Käufer bekommen sie, über den Download-Link in der Bestellbestätigung oder im Kundenkonto.
- Im Vorschau-Fenster stehen Preis, **In den Warenkorb** und **Zum Produkt**. Die Leseprobe bleibt sichtbar.
- Der „Download-Link mit Zähler“ funktioniert für dieses Buch nicht mehr. Käufer-Downloads werden trotzdem gezählt.

⚠️ Auf Servern mit **Nginx** schützt die übliche `.htaccess`-Sperre nicht. WooCommerce zeigt dann einen Hinweis. Der Hoster muss den Ordner `wp-content/uploads/woocommerce_uploads` sperren. Der Ordner pro Buch hat zusätzlich einen zufälligen Namen.

Zurück auf **Kostenlos** stellen: Die Datei wird wieder öffentlich, das Produkt wird auf Entwurf gesetzt. Gelöscht wird nichts.

### Downloads zählen

- Bei jedem Buch steht, wie oft es heruntergeladen wurde.
- Unter **Downloads pro Monat** siehst du die letzten 12 Monate.
- Es werden nur Zahlen gespeichert: keine IP-Adressen, keine Cookies. Suchmaschinen-Roboter und Link-Vorschauen (zum Beispiel WhatsApp) zählen nicht mit.

### Neue Version eines Buchs hochladen

1. Klicke beim Buch auf **Datei ersetzen**.
2. Neue EPUB-Datei auswählen und **Datei ersetzen** klicken.

Links, Shortcode, Zähler und deine Angaben bleiben gleich. Das Cover wird aus der neuen Datei gelesen.

### Wenn kein Cover in der Datei steckt

Dann zeigt das Plugin eine dunkle Karte mit dem Buchtitel. Du kannst jederzeit ein eigenes Cover festlegen (siehe oben). Alles andere funktioniert gleich.

### Löschen

In der Liste auf **Löschen** klicken und die Rückfrage bestätigen. Die Datei und das Cover werden dann **endgültig** entfernt. Links und Shortcodes dazu funktionieren danach nicht mehr.

## Datenschutz

- Meldet sich höchstens einmal am Tag bei theme.michael-gahn.de (Plugin, Version, Shopsystem, Domain, zufällige ID). Abschaltbar in den Einstellungen.
- So schaltest du das ab: Menü **MGD Tools → Übersicht und Updates** öffnen, den Haken bei „Installation bei Michael Gahn DESIGN melden“ entfernen und **Speichern** klicken. Der Eintrag auf theme.michael-gahn.de wird dann gelöscht. Das Plugin funktioniert genauso weiter.
- Den Schalter sehen nur Administratoren.
- Für Updates und die Liste „Weitere Plugins“ fragt WordPress bei theme.michael-gahn.de und GitHub an. Dabei sehen die Server die Adresse (IP) deines Servers.
- Beim Löschen des Plugins wird nur der Melde-Status entfernt. Deine eBooks bleiben in der Mediathek.

## Hell oder Dunkel

Oben rechts auf der Seite **MGD Tools → eBook** gibt es drei Knöpfe: **Automatisch**, **Hell** und **Dunkel**. Klicke einfach auf den, der dir gefällt.

## Plugins an- und ausschalten, Lizenz ansehen

Unter **MGD Tools → Übersicht und Updates** siehst du alle MGD-Plugins auf deiner Seite.
- Bei jedem Plugin gibt es einen Schalter zum **Aktivieren** und **Deaktivieren**. Du musst dafür nicht in die normale Plugin-Liste.
- Daneben steht die **Lizenz**: Free oder Pro, und ob sie gültig ist.
- MGD eBook ist kostenlos, hier steht also „Free“.

## Konto verbinden (freiwillig)

Du kannst deine Website mit deinem Konto auf theme.michael-gahn.de verbinden. Dann siehst du Updates und Lizenzen an einem Ort.

1. Öffne **MGD Tools → Übersicht und Updates**.
2. In der Karte **Konto** auf den Knopf zum Verbinden klicken. Es öffnet sich ein neuer Tab.
3. Dort anmelden und die Verbindung bestätigen.

Den Knopf gibt es erst, wenn „Installation melden“ eingeschaltet ist und sich die Website einmal gemeldet hat. Trennen kannst du die Verbindung in derselben Karte.

## Weitere Plugins

Unter **MGD Tools → Weitere Plugins** zeigt das Plugin andere MGD-Plugins als Karten (Pluginempfehlung), mit Bildern, Kategorien, Suche und Filtern. Mit **Details** siehst du mehr. Mit **Installieren** wird ein kostenloses Plugin installiert, aber **nie automatisch aktiviert**. Den Knopf sehen nur Administratoren.

## Wenn etwas nicht klappt

| Problem | Lösung |
| --- | --- |
| „Die Datei ist größer als das Upload-Limit“ | Der Server erlaubt nur kleine Dateien. Der Hoster kann das Limit erhöhen (`upload_max_filesize`). Das aktuelle Limit steht unter dem Uploader. |
| „Das ist keine gültige EPUB-Datei“ | Die Datei ist beschädigt oder wurde nur umbenannt. Bitte neu aus dem Schreibprogramm exportieren. |
| „Es fehlt die PHP-Erweiterung zip“ | Beim Hoster die PHP-Erweiterung „zip“ einschalten lassen. |
| Alle eBooks haben denselben Titel | Das Plugin nimmt den Titel, der **in der EPUB-Datei** gespeichert ist, nicht den Dateinamen. Manche Programme (zum Beispiel Affinity) übernehmen beim Export den Titel vom letzten Buch. Am schnellsten: beim Buch **Angaben, Anzeige und Leseprobe** öffnen und den richtigen Titel eintragen. Oder im Programm bei den Metadaten den Titel ändern, neu exportieren und mit **Datei ersetzen** hochladen. |
| Das Cover fehlt, obwohl die Datei eins hat | Manche Programme speichern das Cover ungewöhnlich. Das Buch funktioniert trotzdem, es zeigt dann die Platzhalter-Karte. |
| Der Download startet nicht, sondern zeigt Text | Der Server kennt die Endung `.epub` nicht. Der Hoster soll den Dateityp `application/epub+zip` für `.epub` eintragen. |

## Für Entwickler

```bash
find mgd-ebook -name '*.php' -exec php -l {} \;   # PHP-Syntax prüfen
node --check mgd-ebook/assets/ebook.js              # JavaScript prüfen
php tests/epub-parser.php                           # Parser-Test
php tests/kit-wiring.php                            # Test Baukasten-Einbau
php tests/cover-save.php                            # Test Cover speichern (auch mit Bild-Plugins)
php tests/title-downloads.php                       # Test Angaben, Anzeige, Zähler
php tests/shelf.php                                 # Test Bücherregal
php tests/schema.php                                # Test Google-Infos + Divi-Module
php tests/shop.php                                  # Test Verkauf (Preise, kostenlos/verkaufen)
python3 scripts/build-package.py                    # ZIP bauen (landet in dist/)
```

Zum Testen in einem echten WordPress gibt es `tests/compose.yaml` (Docker). Mehr dazu in [docs/ENTWICKLUNG.md](docs/ENTWICKLUNG.md).

Weitere Dokumente:

- [Plugin-Verwaltung und Updates](docs/WORDPRESS-VERWALTUNG.md)
- [Neue Version veröffentlichen](docs/RELEASE.md)
- [Sicherheit](SECURITY.md)
- [Änderungen](CHANGELOG.md)

<!-- MGD-RELATED:START -->
## Skill-Empfehlungen

## Verwandte MGD Projekte

<details><summary>Alle MGD-Skills und Werkzeuge anzeigen</summary>

| Projekt | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) | `/dev` | Release, Sync, Backup, Cleanup, Tests und Wissensdokumentation |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Living-Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) | `/doku` | Lebendige Dokumentation: keine Entscheidung geht verloren |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |
| [MGD_AI-PlayTest_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | `/playtest` | Test aus Nutzerperspektive für KI-gebaute Funktionen |
| [MGD_AI-Testaccount_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-Testaccount_SKILL) | `/testaccount` | Testkonten per Plus-Adresse mit klaren Sicherheitsregeln |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | `/software-updater` | Update-Systeme planen und umsetzen |
| [MGD_Divi5-Dev_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL) | `/divi` | WordPress und Divi 5: Animationen, Plugins, Child-Themes |
| [MGD_JTL-OPC_SKILL](https://github.com/MichaelGahnDESIGN/MGD_JTL-OPC_SKILL) | `/jtl-opc` | JTL-Shop-5-Seiten im OnPage Composer automatisch befüllen |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD-Motion-Graphics-Video-Skill](https://github.com/MichaelGahnDESIGN/MGD-Motion-Graphics-Video-Skill) | `/mgd-video` | Reels, YouTube, Werbefilme und Animationen |
| [MGD-Foundry-VTT_Skill](https://github.com/MichaelGahnDESIGN/MGD-Foundry-VTT_Skill) | `/vttl-notizbuch` | Foundry VTT und D&D-Notizbücher |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | `Vorlage` | Projektordner für ChatGPT Codex, Cowork und Claude Code |
| [MGD_Docker_Projektbuilder](https://github.com/MichaelGahnDESIGN/MGD_Docker_Projektbuilder) | `Generator` | Docker-Plattform-Gerüste aus sechs Fragen |
| [MGD_Claude-Codex_MCP](https://github.com/MichaelGahnDESIGN/MGD_Claude-Codex_MCP) | `MCP` | Lokales MCP für Aufgaben, Chat und Übergaben zwischen KI-Agenten |

</details>

Mit `/skill-update` (im Todo-Skill) holst du alle lokal installierten MGD-Skills auf den neuesten Stand.
<!-- MGD-RELATED:END -->

Alle MGD-Plugins für WordPress, Shopware, JTL und Shopify findest du im Katalog: [theme.michael-gahn.de/plugins](https://theme.michael-gahn.de/plugins).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Die Nutzung dieses Projekts erfolgt auf eigene Verantwortung. Prüfe Funktionen, Anleitungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Tests und Beispiele können nicht alle Systemumgebungen und Anwendungsfälle abdecken.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---

## Lizenz

Dieses Plugin steht unter der [GPL-2.0-or-later](https://www.gnu.org/licenses/gpl-2.0.html). Den vollständigen Text enthält die Datei [LICENSE](LICENSE).

## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de

Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:  
Ust-ID: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de
<!-- /MGD-LEGAL -->


## Lizenzvertrag und Dienste (Entwurf)

Lizenz: GPL-2.0-or-later, siehe `LICENSE`. Hinweise zu Marke, Namensnennung und dem offiziellen Update-Service: `MGD-HINWEISE.md`. Updates und Support gibt es optional über ein Konto auf https://theme.michael-gahn.de (Bedingungen: /nutzungsbedingungen, ab Veröffentlichung). Ohne Konto läuft das Produkt weiter.

_Entwurf, anwaltlich zu prüfen._
