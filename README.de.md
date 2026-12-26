> [!WARNING]
> ### Dies ist ein Fork der [ursprünglichen](https://github.com/Divested-Mobile/Hypatia) (eingestellten) App von DivestOS.
> ### Dieses Repository ([Jdont9/Asclepios](https://github.com/Jdont9/Asclepios)) ist **Asclépios AV**, mein persönlicher Fork von [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), siehe [Änderungen in diesem Fork](#%C3%A4nderungen-in-diesem-fork-490).

![Banner](./fastlane/metadata/android/en-US/images/featureGraphic.png)

Asclépios AV
============
_Ein Fork von [Hypatia](https://github.com/MaintainTeam/Hypatia), ursprünglich von der Divested Computing Group erstellt._

Übersicht
---------
Asclépios AV ist ein Fork von Hypatia, dem weltweit ersten FOSS-Malwarescanner für Android. Er basiert auf Signaturdatenbanken im Stil von ClamAV.

<!-- [<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
     alt="Get it on F-Droid"
     height="80">](https://f-droid.org/packages/us.spotco.malwarescanner/) -->
[<img src="./graphics/translation-status.png"
     alt="Übersetzungsstatus: 323 Zeichenketten, 28 Sprachen, 100 % übersetzt"
     height="66">](./app/src/main/res)

Weitere Sprachen: [English](README.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Türkçe](README.tr.md)

KI-Unterstützung
----------------

Ich nutze [Claude](https://claude.ai) (den KI-Assistenten von Anthropic), um den Code dieses Forks zu schreiben und zu aktualisieren sowie um seine Zeichenketten und README-Dateien zu übersetzen. So erstellte Übersetzungen wurden möglicherweise nicht von Muttersprachlern geprüft: Korrekturen sind willkommen.

<a id="changes"></a>
Änderungen in diesem Fork (4.9.1)
---------------------------------
Asclépios AV (Anwendungs-ID `fr.jd.asclepios`) ist [mein persönlicher Fork](https://github.com/Jdont9/Asclepios) von [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), das selbst ein Fork der eingestellten App [Divested-Mobile/Hypatia](https://github.com/Divested-Mobile/Hypatia) ist. Signierte APKs gibt es auf der [Releases-Seite](https://github.com/Jdont9/Asclepios/releases). Im Vergleich zum Upstream-`stable` (3.18):

- **Link-Prüfung und manuelle Aktualisierung (4.9.1):** Teilen Sie einen Link mit Asclépios oder wählen Sie *Link prüfen* im Menü des Startbildschirms, um seine Domain mit der lokalen Datenbank abzugleichen (ohne Bedienungshilfen-Berechtigung, nichts wird gesendet). Vom Ergebnis aus lässt sich die VirusTotal-Seite der Domain im Browser öffnen. Geprüft wird nur die Domain; Kurzlinks und Weiterleitungen werden nicht verfolgt. Ein Tipp auf das Symbol der Kachel zur letzten Aktualisierung aktualisiert jetzt die Datenbanken, in den in den Aktualisierungseinstellungen erlaubten Netzen.
- **Hinweise auf versteckten Code (4.9.1):** APK-Dateien und installierte Apps, die nicht aus einem bekannten Store stammen, werden auf als Bild oder Datendatei getarnten Code und auf deklarierte, aber im DEX-Code fehlende Komponenten (möglicher Packer) geprüft. Beides erhöht nur die Risikobewertung, da auch seriöse Apps Packer verwenden.
- **Übersetzungen (alle Sprachen vollständig):** Alle Zeichenketten der App sind jetzt in allen 27 Sprachen übersetzt (Afrikaans, Arabisch, Bulgarisch, Chinesisch vereinfacht und traditionell, Kroatisch, Tschechisch, Estnisch, Finnisch, Französisch, Galicisch, Deutsch, Griechisch, Hebräisch, Indonesisch, Italienisch, Japanisch, Polnisch, Portugiesisch und brasilianisches Portugiesisch, Rumänisch, Russisch, Slowakisch, Spanisch, Tamil, Türkisch, Ukrainisch), statt bei den meisten nur 80 bis 95 von 323. Das Übersetzungs-Badge wird jetzt aus diesem Repository erzeugt (`graphics/translation-status.png`) statt aus dem Weblate-Projekt des ursprünglichen Hypatia, und das IzzyOnDroid-Badge (ursprüngliches Hypatia) wurde entfernt. Die README gibt es auf Französisch, Deutsch, Spanisch, Italienisch, Polnisch und Türkisch; sie wird mit der englischen synchron gehalten.
- **Online-NSRL-Abfrage (4.9.0, optional, standardmäßig aus, kein zusätzlicher Akkuverbrauch):** Einstellungen → Erweitert → *NSRL-Online-Abfrage* fragt die [HashScanner](https://www.hashscanner.com/api)-API, ob eine soeben erkannte Datei im NSRL des NIST verzeichnet ist (über 1,5 Milliarden bekannte Datei-Hashes), ohne dass etwas importiert werden muss. Dafür ist Ihr eigener HashScanner-API-Schlüssel nötig (ein kostenloses Konto genügt); er wird mit dem Android Keystore verschlüsselt gespeichert, und eine Schaltfläche *Testen* prüft ihn. Nur der SHA-256 einer Datei, die die Signaturdatenbanken gerade gemeldet haben, wird per https gesendet (nie die Datei, und gar nichts, solange nichts erkannt wird). Antworten werden für spätere Scans auf dem Gerät zwischengespeichert, ein 429 (Ratenlimit oder Monatskontingent) pausiert die Abfragen eine Weile, und die Tor/Orbot-Einstellung wird beachtet. Ein Treffer setzt die Datei **nicht** auf die Whitelist, denn der NSRL sagt nur „verzeichnet“, nicht „sicher“: Die Erkennung bleibt in der Liste und in der Benachrichtigung, mit der Zeile „Im NSRL des NIST bekannt: …“ als Entscheidungshilfe. Außerdem korrigiert: der NSRL-Tutorial-Link in der App, der das Tutorial nicht öffnete.
- **Temporäre Downloads (4.8.2):** Die APK-Überwachung überspringt Android-Dateien mit dem Präfix `.pending-` während des Downloads und vermeidet so verfrühte APK-Prüfmeldungen. Die endgültige Datei bleibt bei einem Dateiereignis für die Prüfung geeignet; der Echtzeit-Malwarescan bleibt unverändert. Dateien mit der Endung `.part` oder `.crdownload` gelten ebenfalls nicht als installierbare APKs.
- **Korrektur der Signaturanzahl (4.8.1):** Die Signaturanzahl auf dem Startbildschirm war rechts abgeschnitten (die letzte Ziffer fehlte). Der Text wird nun automatisch verkleinert, damit er in seine Kachel passt. Abhängigkeiten aktualisiert (Android Gradle Plugin 9.5.3, Kotlin coroutines 1.11.0, Guava 33.8.0, BouncyCastle 1.87, commons-io 2.22.0).
- **Geräteprüfung und Härtung (4.8.0, kein zusätzlicher Akkuverbrauch):**
  - *Prüfung der Gerätekonfiguration* (Einstellungen → Schutz, standardmäßig an, abschaltbar): Am Ende eines vollständigen Scans meldet sie eine fehlende Bildschirmsperre, USB- oder Wireless-Debugging, Entwickleroptionen, unverschlüsselten Speicher, einen Sicherheitspatch, der älter als 6 Monate ist, und ein deaktiviertes privates DNS, jeweils mit einer Schaltfläche zur passenden Systemeinstellung. Ignorierte Funde bleiben ignoriert.
  - *Aktive sensible Dienste* (Einstellungen → Schutz): listet die Drittanbieter-Apps auf, bei denen tatsächlich ein Bedienungshilfendienst, Benachrichtigungszugriff, Geräteadministrator, eine aktivierte Tastatur, das Overlay-Recht oder das Recht „Unbekannte Apps installieren“ eingeschaltet ist. Die App-Risikoanalyse berücksichtigt diese nun ebenfalls (deklariert **und** aktiviert), wodurch echte Banking-Trojaner erkannt werden, ohne jede App zu markieren, die die Berechtigung nur deklariert.
  - *Update-Überwachung* (Teil der App-Risikoanalyse): Hält einen kleinen lokalen Schnappschuss dessen, was jede installierte App deklariert, und warnt, wenn ein Update einer App einen Bedienungshilfendienst, Geräteadministrator, Benachrichtigungszugriff, SMS-, Overlay- oder Installationsrechte gibt, die sie vorher nicht hatte. Beim ersten Mal wird nur die Ausgangsbasis erstellt.
  - *Neue Risikokriterien*: debugbarer Build, für Android vor 8.0 gebaut, ausdrücklich unverschlüsselter Netzwerkverkehr.
  - *Gehärtete App*: kein Backup und keine Geräteübertragung ihrer Daten (`allowBackup` aus, Regeln zur Datenextraktion), nur https (http:// wird nur für `.onion`-Datenbankserver akzeptiert), Screenshots und Vorschau in den zuletzt verwendeten Apps blockiert (unter Erweitert abschaltbar), und Berührungen werden verworfen, solange eine andere App über die Bedrohungsliste oder ihre Dialoge zeichnet (Anti-Tapjacking).
  - *Anti-Rollback für die Datenbanken*: Der Server veröffentlicht jetzt ein signiertes Manifest (`hypatia-manifest.txt`, plus `hypatia-extended-manifest.txt` für die erweiterte Datenbank) mit einer Sequenznummer und dem SHA-256 jeder Datei. Die App lehnt ein älteres Manifest und jede nicht passende Datenbankdatei ab, sodass ein alter, aber gültig signierter Dateisatz nicht wieder eingespielt werden kann. Sobald ein Server ein Manifest veröffentlicht hat, wird ein fehlendes oder ungültiges nicht mehr akzeptiert; Server, die nie eines hatten (benutzerdefinierte Server), funktionieren weiter.
- **Phishing-Domains (4.7.1):** Die Datenbank bösartiger Domains enthält jetzt auch die aktiven Phishing-Domains der [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database), nach derselben Allowlist-Filterung wie die anderen zusätzlichen Quellen. Es ist nichts einzustellen: Der Link-Scanner und der URL-Scan von Dateien nutzen sie, sobald die Datenbanken aktualisiert sind. Die App selbst ist in dieser Version unverändert; sie wechselt nur auf 4.7.1, um zu den Datenbanken zu passen.
- **Stalkerware-Erkennung (4.7.0, standardmäßig an):** Vergleicht den Paketnamen und das Signaturzertifikat installierter Apps (und von APK-Dateien) mit einer GPG-signierten Liste, `hypatia-stalkerware-bloom.bin`, die von [HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) aus den [Stalkerware Indicators](https://github.com/AssoEchap/stalkerware-indicators) des Vereins Echap erstellt wird. Das Zertifikat ist entscheidend; ein Paketname allein wird bei System-Apps ignoriert. Aktualisieren Sie die Datenbanken einmal, um die Liste herunterzuladen. Vor dem Deinstallieren warnt die App, dass derjenige, der die Stalkerware installiert hat, ihre Entfernung bemerken könnte, und verweist auf stopstalkerware.org.
- **App-Risikoanalyse (4.7.0, standardmäßig an, heuristisch):** Ein Wert, berechnet aus dem, was das Manifest deklariert (Bedienungshilfendienst, Geräteadministrator, Benachrichtigungszugriff, SMS, Overlay, App-Installation, Mikrofon, Anrufliste, Kontakte, Standort im Hintergrund, Zugriff auf alle Dateien), einem fehlenden Launcher-Symbol, einer unbekannten Installationsquelle und einem Signierer, der sich von der installierten App gleichen Namens unterscheidet. Nur Kombinationen lösen einen Alarm aus (Profile von Banking-Trojanern, Spyware und Fernsteuerung), und jeder Grund wird in den Bedrohungsdetails aufgeführt. Die Daten stammen vom PackageManager, dem Parser, den Android selbst verwendet, sodass ein verschleiertes Manifest nichts verbergen kann. Läuft bei Installation und Update sowie bei der App-Liste während eines vollständigen manuellen Scans.
- **Überwachung heruntergeladener APKs (4.7.0, standardmäßig an):** Eine `.apk`, die im Speicher landet (außerhalb der privaten `Android/`-Ordner), typischerweise ein Browser-Download, wird vor der Installation analysiert. Eine Benachrichtigung sagt, ob sie gefährlich oder nur eine installierbare App ist. Bundles `.apks`, `.xapk` und `.apkm` werden gemeldet, aber nicht analysiert. Benötigt den Echtzeitscanner.
- **Links (4.7.0):** Der Link-Scanner (Bedienungshilfen) und der URL-Scan von Dateien verwenden jetzt dieselben Regeln: Die Domain und ihre übergeordneten Domains werden geprüft (`a.b.evil.co.uk` entspricht `evil.co.uk`), und Unicode- und Punycode-Schreibweisen (`xn--`) werden beide nachgeschlagen. Eine Domain, die ähnlich aussehende Buchstaben mehrerer Alphabete mischt (zum Beispiel ein kyrillisches „а“ in einem lateinischen Namen), wird als täuschend gemeldet, auch wenn keine Liste sie kennt. Der Bildschirmtext wird jetzt mit festem Locale in Kleinbuchstaben umgewandelt: In einem türkischen Locale wurde „I“ zu „ı“ und ASCII-Domains wurden übersehen.
- **Ordner oder Datei scannen (4.6.1):** Das Menü des Startbildschirms hat zwei neue Einträge, „Ordner scannen…“ und „Datei scannen…“. Sie öffnen die Systemauswahl und scannen nur das Gewählte, ohne die Scan-Optionen der Einstellungen. Ordner müssen im internen oder SD-Speicher liegen; eine Datei ohne echten Pfad (Cloud-Anbieter) wird von einer temporären Kopie gescannt, die danach gelöscht wird.
- **Uhrzeit der automatischen Aktualisierung (4.6.1):** Unter Einstellungen → Updates → Optionen für automatische Updates legt die neue Einstellung „Uhrzeit des Updates“ die Tageszeit der Prüfung fest (für tägliche, alle 2 Tage und wöchentliche Updates; „Beliebig“ behält das systemgesteuerte Verhalten). Der Job wartet auf ein erlaubtes Netzwerk und wird nach jedem Lauf neu geplant; Android kann ihn etwas später starten (Akku, Doze). Der Job prüft beim Start auch erneut die gewählte Netzwerkrichtlinie, sodass ein durch seine Frist ausgelöster Job bei „Nur WLAN“ nicht mehr über mobile Daten oder Roaming lädt. Zur Erinnerung: Um im Roaming zu laden, wählen Sie „Beliebiges Netzwerk, Roaming inbegriffen“ und, falls der Datensparmodus an ist, erlauben Sie die App unter „Uneingeschränkte Daten“.
- **Korrektur beim Teilen und mehrere Dateien (4.6.1):** Das Teilen einer Datei öffnete die App nur, ohne zu scannen. Der Scan läuft jetzt vom Hauptbildschirm aus (Fortschritt und Ergebnis dort) und wartet auf die Signaturdatenbank, falls sie nach einem Kaltstart noch lädt. Teilen akzeptiert auch mehrere Dateien auf einmal (zuvor nur eine): Teilen → Asclépios AV. Geteilte Dateien werden von temporären Kopien gescannt, die nach dem Scan alle gelöscht werden (zuvor nur die erste Kopie).
- **Laden der Datenbank (4.5.3):** Der Zustand „Laden“ wird immer freigegeben, wenn ein Ladevorgang abgebrochen wird oder fehlschlägt, und eine teilweise geladene Datenbank gilt nicht mehr als geladen (sie wird neu geladen).
- **Benachrichtigung (4.5.2):** Die dauerhafte Benachrichtigung öffnet beim Antippen die App und zeigt wieder die Signaturanzahl (und gescannte Dateien) an, egal ob der Link-Scanner oder der Echtzeitscanner läuft.
- **Protokoll-Scrollen (4.5.1):** Das Protokoll lässt sich auf dem Startbildschirm wieder nach oben scrollen.
- **Scan nach bösartigen URLs in Dateien (4.5.0, optional):** Sucht nach Webadressen in APKs (DEX-Code und Text-Assets) und textähnlichen Dateien und prüft deren Host gegen die Datenbank bösartiger Domains. Ein Treffer landet bei den aktiven Bedrohungen. Benötigt den Link-Scanner (er lädt die Domain-Datenbank herunter). Das binäre Manifest und die Ressourcen einer APK werden nicht gelesen.
- **Liste vertrauenswürdiger Dateien (4.5.0):** „Immer ignorieren“ bei einer Bedrohung fügt den SHA-256 der Datei einer Whitelist hinzu, deren Dateien nie wieder gemeldet werden. Die Liste kann aus einer Textdatei mit einem SHA-256 pro Zeile importiert, in Einstellungen → Erweitert angezeigt und geleert werden. Eine Online-Whitelist bekannter, unbedenklicher Dateien (`hypatia-whitelist-sha256-bloom.bin`, dasselbe signierte Bloom-Format wie die anderen Datenbanken) wird mit den Signaturdatenbanken heruntergeladen und geladen; sie kann unter Einstellungen → Updates abgeschaltet werden.
- **NSRL-Import (4.5.0, optional, manuell):** Einstellungen → Erweitert → NSRL-Liste importiert die SHA-256 bekannter Android-APKs, die aus der NIST NSRL aufbereitet wurden, damit sie nie gemeldet werden. Siehe [die Anleitung](#nsrl).
- **Aktive Bedrohungen (4.5.0):** Eine neue Zeile „Aktive Bedrohungen“ auf dem Startbildschirm öffnet die Liste der noch aktiven Bedrohungen. Jede Bedrohung zeigt, warum sie markiert wurde (Treffer in der Signaturdatenbank und Hash-Typ, Datei, SHA-256, Datum), mit VirusTotal-Abfrage sowie den Aktionen Löschen / Deinstallieren und Ignorieren. Bedrohungen bleiben aufgelistet, bis die Datei gelöscht, die App deinstalliert oder die Bedrohung ignoriert wird.
- **Ransomware-Köderdateien (4.5.0, optional):** Köderdateien in Download, Documents, Pictures und DCIM. Ändert, benennt um oder löscht eine App eine davon, erhalten Sie einen Alarm und der Köder wird wiederhergestellt. Funktioniert nur, solange der Echtzeitscanner läuft; Ransomware, die nur bestimmte Dateiendungen angreift, kann einen `.txt`-Köder ignorieren.
- **Erkennung von Massenumbenennungen (4.5.0, optional):** Warnt, wenn bei mindestens 15 Dateien innerhalb von 10 Sekunden ein Suffix an den Namen angehängt wird, das Kennzeichen von Ransomware, die Dateien an Ort und Stelle verschlüsselt. Benötigt den Echtzeitscanner.
- **Neugestaltung (4.4.0):** rotes Design (hell und dunkel), eine Statuskarte mit Kacheln für Signaturen und letzte Aktualisierung, eine große Schaltfläche Scan starten / stoppen und ein Badge, das zeigt, ob der Echtzeitschutz aktiv ist. Das Protokoll ist verborgen, bis Sie „Protokoll anzeigen“ antippen.
- **Einstellungsseite (4.4.0):** Ein nach Kategorien gegliederter Einstellungsbildschirm (Netzwerk, Updates, Schutz, Scans, Erweitert), geöffnet über das Zahnradsymbol, ersetzt das Überlaufmenü. Scan-Optionen (Apps, externer Speicher, Wechselspeicher, Tiefenscan, /system) werden jetzt zwischen Starts gespeichert.
- **Letzter Scan (4.4.0):** Eine neue Karte auf dem Hauptbildschirm zeigt das Datum des letzten abgeschlossenen Scans, sein Ergebnis (erkannte Bedrohungen oder keine) und die Anzahl der geprüften Dateien.
- **Optionen für automatische Updates (4.4.0):** Wählen Sie die Häufigkeit (alle 6 h, 12 h, einmal täglich, alle 2 Tage, einmal pro Woche) und das erlaubte Netzwerk (nur WLAN, WLAN + mobile Daten ohne Roaming oder beliebiges Netzwerk inklusive Roaming). Standard bleibt einmal täglich im WLAN. Das Aktivieren automatischer Updates plant jetzt sofort eine erste Prüfung.
- **Scan-Animation (4.4.1):** Das Asclépios-Schild dreht sich, während ein Scan läuft (eine leichte Frame-Animation von etwa 90 KB).
- **Startbildschirm (4.4.1):** Die App-Version steht unter dem Namen, die Kachel der letzten Aktualisierung zeigt auch die Uhrzeit, die Hauptkarte nutzt mehr der Bildschirmhöhe und das Protokoll verwendet dieselbe Schrift wie der Rest der App.
- **Datenbankdatum (4.3.1):** Der Hauptbildschirm zeigt Datum und Uhrzeit der letzten Datenbankaktualisierung unter der Signaturanzahl.
- **Manuelle Update-Prüfung (4.3.1):** Ein neuer Eintrag „Nach App-Update suchen“ (Einstellungen → Erweitert) fragt beim Antippen (nie automatisch) das neueste Release dieses Repositorys auf GitHub ab und bietet an, die Release-Seite zu öffnen.
- **Datenbankserver (4.3.1):** Der Standardserver ist jetzt [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) (Signaturschlüssel `B93D98077D1C`), die Server des Maintain Team (Codeberg und GitHub-Spiegel) bleiben verfügbar, und die README listet jeden Server mit seinem Signaturschlüssel auf.
- **Umbenennung und Identität:** Die App heißt jetzt **Asclépios AV** mit der Anwendungs-ID `fr.jd.asclepios`, sodass sie neben dem ursprünglichen Hypatia installiert werden kann und dessen Einstellungen nicht teilt. Sie hat ein neues Symbol, jede in der App angezeigte Bezeichnung „Hypatia“ wurde umbenannt, die in der App angezeigte Lizenz ist auf AGPL-3.0 korrigiert (wie in `LICENSE`) und eine Copyleft-Zeile für diesen Fork wurde hinzugefügt. Die ursprünglichen Urhebernennungen und Danksagungen bleiben erhalten.

- **Modernisierung:** Das veraltete `AsyncTask` wurde entfernt (Scans und Datenbank-Downloads laufen jetzt in einem eigenen Thread-Pool, Protokolle und Benachrichtigungen werden immer vom Hauptthread aus gesendet); eine Ausnahme während eines Scans wird jetzt protokolliert, statt die App abstürzen zu lassen.
- **Android-16-Ziel:** `targetSdk` von 34 auf 36 angehoben, mit Behandlung der Edge-to-Edge-Fenstereinsätze, Entfernung der Überschreibung von `onBackPressed()` (Predictive Back) und der Deklaration `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` bei beiden Vordergrunddiensten.
- **Drehung / große Bildschirme:** Die Hochformatsperre wurde entfernt, und Konfigurationsänderungen (Drehen, Größenänderung, Falten) erzeugen die Hauptaktivität nicht mehr neu, sodass das Protokoll erhalten bleibt.
- **Übersetzungen:** Vollständige französische Übersetzung (es fehlten der Haftungsausschluss, die Namen der Datenbankserver, der Link-Scanner und die Benachrichtigungstexte), Benachrichtigungstexte (`Domain:` / `File:`) und Dienstbezeichnungen in übersetzbare Ressourcen verschoben, und die Weblate-Updates aus dem Upstream-PR #98 (bg, de, et, fi, pl, ro, ru) eingearbeitet.
- **Link-Scanner:** Die Domain-Datenbank wird jetzt automatisch (nach GPG-Signaturprüfung) geladen, wenn der Link-Scanner sie braucht, statt vom Echtzeitscanner oder einem manuellen Scan abzuhängen (basierend auf dem Upstream-PR #94).
- **Datenbankverfügbarkeit nach einem Kaltstart:** Die App stellt beim Start jetzt ihre Datenbankliste wieder her, sodass manuelle Scans und der Link-Scanner nicht mehr „keine Datenbank“ melden, obwohl die Dateien bereits auf dem Gerät sind (basierend auf einer Korrektur aus dem Upstream-PR #101).
- **Root-Scan:** Eine neue Option „Tiefenscan (Root)“ (Einstellungen → Scans) berechnet die Hashes von /system, /vendor, /product, /data (einschließlich der privaten Daten anderer Apps) und der anderen Systempartitionen über eine Root-Shell (`su`) mit den eigenen `md5sum`, `sha1sum` und `sha256sum` des Geräts. Da Apps seit Android 11 in `/data/data` nur ihre eigenen Daten sehen, wird die Shell mit `su --mount-master` gestartet (globaler Mount-Namespace, wie bei SD Maid), mit Rückfall auf einfaches `su` samt Warnung. Es wird nichts installiert und keine Abhängigkeit hinzugefügt. Die Optionen System / Apps / interner Speicher funktionieren weiter eigenständig (ohne Root oder wenn Root verweigert wird); wenn der Root-Scan gelingt, werden sie übersprungen, da er sie bereits abdeckt. Treffer werden mit den üblichen Benachrichtigungen gemeldet, aber das Löschen einer Datei an einem geschützten Ort über die Benachrichtigung ist ohne Root nicht möglich.
- **Neue und aktualisierte Apps:** Solange der Echtzeitscanner läuft, werden die APKs von Apps, die installiert oder aktualisiert werden, automatisch gescannt.
- **Plausibilitätsprüfungen der Datenbank:** Downloads werden abgelehnt, wenn sie leer oder abgeschnitten sind (die vorherige funktionierende Datei bleibt erhalten), leere Datenbanken werden beim Laden verweigert, und eine Warnung erscheint, wenn die eingebauten Testsignaturen fehlen.
- **Release-Workflow:** Das Pushen eines `v*`-Tags (zum Beispiel `v4.5.1`) baut, signiert und veröffentlicht jetzt automatisch ein GitHub-Release aus diesem Repository statt aus dem von MaintainTeam.
- **Dokumentation:** Die französische README wurde neu geschrieben, damit sie der englischen entspricht.

Nicht übernommen aus dem Upstream: die UI-Neugestaltung des PR #101 (Scan-Fortschrittskarte und Bedrohungsliste), die die Maintainer getrennt einzureichen baten.

<a id="nsrl"></a>
NSRL-Whitelist importieren (optional)
-------------------------------------

Die [NSRL](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl) (National Software Reference Library des NIST) listet die Hashes einer riesigen Zahl bekannter Softwaredateien auf, darunter Android-Apps. Das Importieren der Hashes der bekannten **APK-Dateien** bewirkt, dass sie nie gemeldet werden. Es ist vollständig optional und manuell, weil der Datensatz viel zu groß ist, um ihn mitzuliefern oder auf einem Telefon zu lesen: Sie bereiten auf einem Computer eine kleine Textdatei vor und importieren sie dann.

„Bekannt“ in der NSRL bedeutet katalogisiert, nicht garantiert sicher, und eine vertrauenswürdige Datei hat Vorrang vor einem Signaturtreffer. Importieren Sie sie nur, wenn Sie das akzeptieren.

1. **Laden Sie** den Satz *android* (oder *android minimal*, kleiner) von der Seite [Current RDS Hash Sets](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds) herunter und entpacken Sie ihn auf einem Computer. Es ist eine SQLite-Datenbank, die entpackt **mehrere zehn Gigabyte** erreichen kann. Lesen Sie die `README` des Satzes und die [RDSv3-Dokumentation](https://s3.amazonaws.com/rds.nsrl.nist.gov/RDS/RDSv3_Docs/RDSv3.pdf).
2. **Installieren Sie** das Kommandozeilenwerkzeug [`sqlite3`](https://www.sqlite.org/download.html) und prüfen Sie die Tabelle: `sqlite3 -readonly RDS_android.db ".schema FILE"` sollte die Spalten `sha256` und `file_name` zeigen.
3. **Exportieren Sie** die SHA-256 nur der APK-Dateien (die App hasht ganze Dateien, daher sind nur Einträge nützlich, die APKs sind). Bei einer großen Datenbank kann das eine Weile dauern:

   ```
   sqlite3 -readonly RDS_android.db "SELECT DISTINCT lower(sha256) FROM FILE WHERE lower(file_name) LIKE '%.apk';" > nsrl-apk.sha256
   ```

4. **Prüfen Sie** das Ergebnis: ein Hash mit 64 Zeichen pro Zeile. Die App behält höchstens **3.000.000** Fingerabdrücke (je 8 Byte Speicher).
5. **Kopieren Sie** `nsrl-apk.sha256` auf das Telefon. Öffnen Sie in der App **Einstellungen → Erweitert → NSRL-Liste (manueller Import) → Importieren…** und wählen Sie die Datei. Ein neuer Import ersetzt den vorherigen, und **Entfernen** löscht ihn.

Jede Textdatei mit hexadezimalen Hashes aus 64 Zeichen funktioniert (einfache Listen, CSV, Exporte mit Anführungszeichen). Für eine eigene Liste verwenden Sie stattdessen **Einstellungen → Erweitert → Vertrauenswürdige Dateien → Importieren…**.

**Online-Abfrage statt Import (4.9.0).** Wenn Sie keine Datei vorbereiten möchten, nutzen Sie stattdessen **Einstellungen → Erweitert → NSRL-Online-Abfrage**: Geben Sie einen [HashScanner](https://www.hashscanner.com/register)-API-Schlüssel ein (kostenloses Konto), tippen Sie auf **Testen**, lesen Sie den Datenschutzhinweis und schalten Sie die Option ein. Wird eine Datei erkannt, wird ihr SHA-256 (nie die Datei) per https an `api.hashscanner.com` gesendet, das Ihre IP-Adresse und Ihren Schlüssel sieht; sonst wird nichts gesendet. Jeder Tarif hat eigene Grenzen (siehe [deren Preise](https://www.hashscanner.com/pricing)); da nur Erkennungen abgefragt und Antworten zwischengespeichert werden, bleibt die Zahl der Anfragen gering. Anders als beim manuellen Import verbirgt ein Treffer die Erkennung nicht, er fügt ihr nur einen Hinweis hinzu.

Funktionen
----------
- Nahezu keine Auswirkungen auf den Akku: Sie werden keinerlei Auswirkungen auf den Akku bemerken
- Extrem schnell: kleine Dateien (1 MB) werden in <20 ms gescannt, sogar große Dateien (40 MB) in 1000 ms.
- Speichereffizient: mit den standardmäßig aktivierten Datenbanken verbraucht sie weniger als 120 MB.
- Regulärer Scan: erlaubt die Auswahl von /system, internem Speicher, externem Speicher und installierten Apps
- Echtzeitscanner: erkennt Malware in Echtzeit beim Schreiben/Umbenennen im internen Speicher und scannt Apps bei Installation oder Update
- Standardmäßig vollständig offline: Das Internet wird nur zum Herunterladen von Signaturdatenbanken verwendet, Dateien verlassen niemals Ihr Gerät (die optionale, standardmäßig ausgeschaltete NSRL-Online-Abfrage sendet nur den SHA-256 einer soeben erkannten Datei, nie die Datei)
- Optionale automatische Datenbank-Updates: einstellbare Häufigkeit (6 h bis einmal pro Woche) und Netzwerk (standardmäßig nur WLAN, mobile Daten optional), lädt nur, wenn der Server eine neuere Datei hat (HTTP 304)
- Persistenz: startet automatisch nach Boot/Update neu
- Minimale Abhängigkeiten: Die App verwendet Bibliotheken nur, wenn es nötig ist
- Signaturdatenbanken lassen sich nach Wunsch des Nutzers aktivieren/deaktivieren


Datenbankserver und Signaturschlüssel
-------------------------------------
Standardmäßig lädt Asclépios AV seine Datenbanken von [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases). Um zu einem anderen Server zu wechseln, öffnen Sie die Einstellungen (Zahnradsymbol oben rechts auf dem Hauptbildschirm) und dann `Netzwerk` → `Datenbankserver überschreiben`. Der passende Signaturschlüssel wird automatisch angewendet; bei einem benutzerdefinierten Server muss der Schlüssel unter `Erweitert` → `Signaturschlüssel der Datenbank` manuell eingegeben werden.

| Server (Name in der App) | URL | Signaturschlüssel |
|---|---|---|
| **Primärserver** (Standard, Jdont9) | https://jdont9.github.io/HypatiaDatabases/ | `B93D98077D1C` |
| Maintain-Team-Server (Codeberg) | https://maintainteam.codeberg.page/HypatiaDatabases/ | `5298C0C0C3E73288` |
| Maintain-Team-Server (Spiegel, GitHub) | https://maintainteam.github.io/HypatiaDatabases/ | `5298C0C0C3E73288` |
| AXP.OS | https://lav.axpos.org/db/ | `14C17E7F99EABF3F` |

Quellen: [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) · [MaintainTeam/HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) · [Codeberg-Spiegel](https://codeberg.org/MaintainTeam/HypatiaDatabases)

Fehlerbehebung
--------------
- **Die App stürzt ab und ist sehr fehlerhaft:**
Prüfen Sie zuerst, ob die erweiterten Datenbanken aktiviert sind. Erweiterte Datenbanken benötigen mehr RAM (8 GB) und können gelegentlich dazu führen, dass die App sehr fehlerhaft läuft.
- **Datenbanken lassen sich nicht herunterladen:**
Öffnen Sie in diesem Fall die Einstellungen (Zahnradsymbol oben rechts auf dem Hauptbildschirm) und tippen Sie unter `Netzwerk` auf `Datenbankserver überschreiben`. Dadurch wird eine Spiegel-Datenbank verwendet, falls die Hauptdatenbank nicht erreichbar ist.
- **Es gibt Fehlalarme:**
Das kommt gelegentlich durch die Natur von Bloom-Filtern vor. Wenn Sie einen Fehlalarm vermuten, scannen Sie zuerst erneut. Das behebt ihn manchmal. Wenn weiterhin ein Fehlalarm erscheint, laden Sie die Datei zu [VirusTotal](https://www.virustotal.com/gui/home/upload) hoch; dort sehen Sie, ob es wirklich ein Fehlalarm oder doch Malware ist.
- **Die Datenbanken werden von Zeit zu Zeit neu geladen („Datenbanken werden geladen“ erscheint wieder):**
Die Datenbanken werden im Speicher gehalten und sind groß. Ist Android knapp an Speicher oder schränkt die App im Hintergrund ein, kann es den App-Prozess beenden, und die Datenbanken müssen beim nächsten Start des Echtzeitscanners, des Link-Scanners, eines automatischen Updates oder der App selbst erneut geladen werden. Das ist normal und lässt sich nicht ganz vermeiden. Um es zu verringern, deaktivieren Sie die Akkuoptimierung für die App (Android-Einstellungen → Apps → Asclépios AV → Akku → Uneingeschränkt / Nicht optimieren), lassen Sie den Echtzeitscanner laufen und vermeiden Sie die erweiterten Datenbanken auf Geräten mit wenig RAM. Ein erneutes Laden erfolgt auch nach einem echten Datenbank-Update. Seit 4.5.3 bleibt die App nach einem abgebrochenen oder fehlgeschlagenen Ladevorgang nicht mehr im Zustand „Laden“ hängen.

APK-Informationen und Sicherheit
--------------------------------

Debug-, Release- und Nightly-Versionen werden von GitHub Actions gebaut. Sie können den Prüfsummenhinweis in den Release-Actions und/oder die checksum.txt in den Releases mit der Prüfsumme der Anwendung vergleichen.

Releases dieses Forks (Asclépios AV) sind mit einem Schlüssel signiert, dessen SHA-256-Zertifikatsfingerabdruck lautet:
```
6D:D9:76:DD:3E:77:AF:FE:AB:CF:03:3B:B6:AC:3E:07:B8:53:31:D1:EC:60:1F:F0:27:78:CA:EF:73:EE:C1:B6
```
Prüfen Sie eine APK mit `apksigner verify --print-certs`. Diese Releases aktualisieren das ursprüngliche Hypatia nicht (andere Anwendungs-ID und anderer Signaturschlüssel).

Zum Vergleich: Dies ist der SHA-Fingerabdruck des Signaturschlüssels des ursprünglichen Hypatia, das von den offiziellen Releases von MaintainTeam verwendet wird:
```
1B:00:8D:64:BB:95:AB:47:74:D6:8B:87:F2:2B:8B:E9:A2:72:F4:92:4D:F5:20:29:D7:E6:18:38:35:D9:18:CC
```

Technische Details
------------------
- Signaturdatenbanken sind im serialisierten Guava-BloomFilter-Objektformat
- Signaturdatenbanken werden nicht erneut heruntergeladen, wenn sich die Datei auf dem Server nicht geändert hat (304 Not Modified)
- Optionaler JobScheduler-Task (alle 6 h bis einmal pro Woche, standardmäßig einmal täglich; standardmäßig nur WLAN, mobile Daten optional) sucht nach neueren Datenbanken und lädt sie herunter, wenn vorhanden
- Signaturen werden in BloomFiltern für Lookups in O(k) gespeichert
- Von Dateien werden die MD5/SHA-1/SHA-256-Hashes in einem Durchgang berechnet
- Der Echtzeitscanner ist multithreaded und nutzt die Hälfte der Kerne des Geräts, um mehrere Dateien asynchron zu scannen
- Echtzeit-Scannen auf Basis eines rekursiven FileObserver
- Scans und Downloads laufen in einem eigenen Thread-Pool (kein veraltetes `AsyncTask`); Protokolle und Benachrichtigungen werden immer vom Hauptthread aus gesendet

Berechtigungen
--------------
- `ACCESS_NETWORK_STATE`: Prüft, ob ein Netzwerk verfügbar ist, bevor Datenbanken aktualisiert werden.
- `FOREGROUND_SERVICE` und `FOREGROUND_SERVICE_SPECIAL_USE`: Für das Scannen in Echtzeit.
- `INTERNET`: Datenbanken herunterladen und aktualisieren sowie die optionale NSRL-Online-Abfrage.
- `MANAGE_EXTERNAL_STORAGE`: Zum Lesen bösartiger Dateien beim Scannen und zum Löschen infizierter Dateien.
- `WRITE_EXTERNAL_STORAGE` und `READ_EXTERNAL_STORAGE`: Zum Scannen und Entfernen infizierter Dateien unter älteren Android-Versionen.
- `QUERY_ALL_PACKAGES`: Zum Scannen bösartiger Apps.
- `RECEIVE_BOOT_COMPLETED`: Startet die App nach einem Neustart neu.
- `REQUEST_DELETE_PACKAGES`: Zum Entfernen infizierter Apps.
- `POST_NOTIFICATIONS`: Benachrichtigungen.
- `WAKE_LOCK`: Hält das Telefon während des Scannens wach, damit der Prozess nicht beendet wird.
- `ACCESIBILITY_SERVICE`: Erlaubt dem Link-Scanner, den Bildschirm zu lesen und nach bösartigen Domains zu suchen.
- `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`: Für Receiver-Deklarationen in Android erforderlich.

Bauen
-----
Das Bauen der App ist ähnlich wie bei den meisten Android-Apps, aber wenn Sie die App in Android Studio synchronisieren möchten, müssen Sie eventuell Folgendes in die [metadata-verification.xml](https://github.com/MaintainTeam/Hypatia/blob/stable/gradle/verification-metadata.xml) einfügen:
```xml
      <trusted-artifacts>
         <trust file=".*-javadoc[.]jar" regex="true"/>
         <trust file=".*-sources[.]jar" regex="true"/>
      </trusted-artifacts>
```

Ziele
-----
- Schnell sein
- Keinen Akku fressen
- Minimale Berechtigungen verwenden
- Bibliotheken nur verwenden, wenn nötig

Danksagungen
------------
- ClamAV für die Datenbanken (GPLv2)
- ESET für zusätzliche Datenbanken (BSD 2-Clause)
- Nex (@botherder) für zusätzliche Datenbanken (CC BY-SA 4.0)
- Amnesty International für zusätzliche Datenbanken (CC BY 2.0)
- Echap für zusätzliche Datenbanken (CC BY 4.0)
- MalwareBazaar für zusätzliche Datenbanken (CC0)
- HashScanner für die API der optionalen NSRL-Online-Abfrage
- RecursiveFileObserver.java (GPL-3.0-or-later): Daniel Gultsch, ownCloud Inc., Bartek Przybylski
- GPGDetachedSignatureVerifier.java (GPL-2.0-or-later): Federico Fissore, Arduino LLC
- Petra Mirelli für das App-Banner/die Feature-Grafik und verschiedene Anpassungen.
- @eloitor: Übersetzungsarbeit
- Symbole: Google/Android/AOSP, Lizenz: Apache 2.0, https://google.github.io/material-design-icons/

Übersetzungen
-------------
- Afrikaans: Oswald van Ginkel
- Arabisch: abdelbasset jabrane, ABDO GM
- Chinesisch (vereinfacht): Sdarfeesh, Crit, 大王叫我来巡山
- Chinesisch (traditionelle Han-Schrift): 張可揚
- Kroatisch: lukapiplica
- Tschechisch: Fjuro
- Estnisch: Priit Jõerüüt
- Finnisch: huuhaa, Ricky Tigg
- Französisch: cardpuncher, Jean-Luc Tibaux, Petra Mirelli, thraex
- Hebräisch: elid34
- Galicisch: ghose, josé m
- Deutsch: thereisnoanderson, Balthazar1234, Petra Mirelli, Ettore Atalan
- Griechisch: Dimitris Vagiakakos
- Indonesisch: Adrien N
- Italienisch: Tommaso Fonda, srccrow, Petra Mirelli, Dark Space
- Japanisch: honyaku
- Polnisch: Marcin Mikołajczak
- Portugiesisch (Brasilien): lucasmz
- Portugiesisch: jontaix, inkhorn, ssantos
- Rumänisch: Renko
- Russisch: yurtpage, q1011, Andrey
- Slowakisch: Pa Di
- Spanisch: gallegonovato, Manuel-Senpai, Petra Mirelli
- Türkisch: cardpuncher
- Ukrainisch: Fqwe1

Die vollständige Übersetzung der Zeichenketten, die in diesem Fork hinzugekommen sind (sowie der Sprachen Bulgarisch und Tamil), wurde mit Claude erstellt und kann Fehler enthalten: Korrekturen sind willkommen.

Hinweise
--------
- Divested Computing Group ist nicht mit Cisco oder ESET verbunden
- MaintainTeam ist nicht mit Cisco oder ESET verbunden
- Hypatia wird weder von Cisco noch von ESET gesponsert oder unterstützt

Das Projekt unterstützen
------------------------

Die App ist kostenlos und bleibt es. Wenn sie Ihnen gefällt und Sie dem Autor danken möchten, können Sie über [PayPal](https://www.paypal.me/jd02310) spenden. Das ist völlig freiwillig: Eine Spende begründet keinen besonderen Support-Anspruch.
