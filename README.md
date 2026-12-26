> [!WARNING]
> ### This is a fork of the [original](https://github.com/Divested-Mobile/Hypatia) (and discontinued) app from DivestOS.
> ### This repository ([Jdont9/Asclepios](https://github.com/Jdont9/Asclepios)) is **Asclépios AV**, my personal fork of [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), see [Changes in this fork](#changes-in-this-fork-490).

![Banner](./fastlane/metadata/android/en-US/images/featureGraphic.png)

Asclépios AV
============
_A fork of [Hypatia](https://github.com/MaintainTeam/Hypatia), originally created by Divested Computing Group._

Overview
--------
Asclépios AV is a fork of Hypatia, the world's first FOSS malware scanner for Android. It is powered by ClamAV style signature databases.

<!-- [<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
     alt="Get it on F-Droid"
     height="80">](https://f-droid.org/packages/us.spotco.malwarescanner/) -->
[<img src="./graphics/translation-status.png"
     alt="Translation status: 323 strings, 28 languages, 100% translated"
     height="66">](./app/src/main/res)

Other languages: [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Türkçe](README.tr.md)

AI assistance
-------------

I use [Claude](https://claude.ai) (Anthropic's AI assistant) to write and update the code of this fork, and to translate its strings and README files. Translations written this way may not have been reviewed by native speakers: corrections are welcome.

Changes in this fork (4.9.1)
----------------------------
Asclépios AV (application id `fr.jd.asclepios`) is [my personal fork](https://github.com/Jdont9/Asclepios) of [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), itself a fork of the discontinued [Divested-Mobile/Hypatia](https://github.com/Divested-Mobile/Hypatia). Signed APKs are on the [Releases page](https://github.com/Jdont9/Asclepios/releases). Compared to upstream `stable` (3.18):

- **Link check and manual update (4.9.1):** share a link to Asclépios, or choose *Scan a link* in the home screen menu, to check its domain against the local database (no accessibility permission needed, nothing sent). The result can open the VirusTotal page of the domain in your browser. Only the domain is checked, and shortened links or redirects are not followed. On the home screen, tapping the icon of the last-update tile now updates the databases, on the networks allowed in the update settings.
- **Hidden code hints (4.9.1):** APK files, and installed apps that do not come from a known store, are checked for code disguised as a picture or data file, and for declared components missing from the DEX code (possible packer). Both only add to the risk score, since legitimate apps also use packers.
- **Translations (all languages complete):** every string of the app is now translated in all 27 languages (Afrikaans, Arabic, Bulgarian, Chinese Simplified and Traditional, Croatian, Czech, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Indonesian, Italian, Japanese, Polish, Portuguese and Brazilian Portuguese, Romanian, Russian, Slovak, Spanish, Tamil, Turkish, Ukrainian), instead of 80 to 95 of the 323 strings for most of them. The translation badge is now generated from this repository (`graphics/translation-status.png`) instead of the Weblate project of the original Hypatia, and the IzzyOnDroid badge (original Hypatia) was removed. The README is available in French, German, Spanish, Italian, Polish and Turkish and kept in sync with this one.
- **Online NSRL lookup (4.9.0, optional, off by default, no extra battery use):** Settings → Advanced → *NSRL online lookup* asks the [HashScanner](https://www.hashscanner.com/api) API whether a file that was just detected is cataloged in the NIST NSRL (1.5 billion+ known file hashes), with nothing to import. It needs your own HashScanner API key (a free account is enough), stored encrypted with the Android Keystore; a *Test* button checks it. Only the SHA-256 of a file the signature databases have just flagged is sent over https (never the file, and nothing at all while nothing is detected). Answers are cached on the device for later scans, a 429 (rate limit or monthly quota) pauses the lookups for a while, and the Tor/Orbot setting is honoured. A match does **not** whitelist the file, because the NSRL only says "cataloged", not "safe": the detection stays in the list and in the notification, with a "Known to the NIST NSRL: …" line to help you decide. Also fixed the NSRL tutorial link in the app, which did not open the tutorial.
- **Temporary downloads (4.8.2):** the downloaded APK watcher skips Android's `.pending-` files while a download is in progress, avoiding premature APK audit notifications. The final file remains eligible for the audit when a file event is received; realtime malware scanning is unchanged. Files ending in `.part` or `.crdownload` are not treated as installable APKs either.
- **Signature count fix (4.8.1):** the signature count on the home screen was cut off on the right (the last digit was missing). The text now shrinks automatically to fit its tile. Dependencies updated (Android Gradle Plugin 9.5.3, Kotlin coroutines 1.11.0, Guava 33.8.0, BouncyCastle 1.87, commons-io 2.22.0).
- **Device audit and hardening (4.8.0, no extra battery use):**
  - *Device configuration check* (Settings → Protection, on by default, can be switched off): at the end of a full scan, reports a missing screen lock, USB or wireless debugging, developer options, unencrypted storage, a security patch older than 6 months and disabled private DNS, each with a button to the matching system setting. Findings you ignore stay ignored.
  - *Active sensitive services* (Settings → Protection): lists the third-party apps that really have an accessibility service, notification access, device admin, an enabled keyboard, the overlay right or the "install unknown apps" right switched on. The app risk analysis now also counts these (declared **and** enabled), which tips real banking trojans without flagging every app that merely declares the permission.
  - *Update watch* (part of the app risk analysis): keeps a small local snapshot of what each installed app declares and alerts when an update gives an app an accessibility service, device admin, notification access, SMS, overlay or install rights it did not have. The first sighting only builds the baseline.
  - *New risk criteria*: debuggable build, built for Android before 8.0, explicit cleartext traffic.
  - *Hardened app*: no backup or device-to-device transfer of its data (`allowBackup` off, data extraction rules), https only (http:// is accepted only for `.onion` database servers), screenshots and recent-apps preview blocked (switchable in Advanced), and touches dropped while another app draws over the threat list or its dialogs (anti-tapjacking).
  - *Anti-rollback for the databases*: the server now publishes a signed manifest (`hypatia-manifest.txt`, plus `hypatia-extended-manifest.txt` for the extended database) with a sequence number and the SHA-256 of each file. The app refuses an older manifest and any database file that does not match, so an old but validly signed set of files cannot be replayed. Once a server has published a manifest, a missing or invalid one is no longer accepted; servers that never had one (custom servers) keep working.
- **Phishing domains (4.7.1):** the malicious-domain database now also includes the active phishing domains of [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database), after the same allowlist filtering as the other extra sources. No setting to change: the link scanner and the file URL scan use them as soon as the databases are updated. The app itself is unchanged in this version; it only moves to 4.7.1 to match the databases.
- **Stalkerware detection (4.7.0, on by default):** compares the package name and the signing certificate of installed apps (and of APK files) with a GPG-signed list, `hypatia-stalkerware-bloom.bin`, built by [HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) from the [Stalkerware Indicators](https://github.com/AssoEchap/stalkerware-indicators) of the Echap association. The certificate is decisive; a package name alone is ignored for system apps. Update the databases once to download the list. Before uninstalling, the app warns that whoever installed the stalkerware may notice its removal, and points to stopstalkerware.org.
- **App risk analysis (4.7.0, on by default, heuristic):** a score computed from what the manifest declares (accessibility service, device admin, notification access, SMS, overlay, app installation, microphone, call log, contacts, background location, all-files access), a missing launcher icon, an unknown install source and a signer different from the installed app of the same name. Only combinations raise an alert (banking-trojan, spyware and remote-control profiles) and every reason is listed in the threat details. The data comes from PackageManager, the parser Android itself uses, so an obfuscated manifest cannot hide it. Runs on install and update, and on the apps list during a full manual scan.
- **Downloaded APK watcher (4.7.0, on by default):** an `.apk` that lands in storage (outside the private `Android/` folders), typically a browser download, is analysed before you install it. A notification says whether it is dangerous or just an installable app. `.apks`, `.xapk` and `.apkm` bundles are reported but not analysed. Needs the realtime scanner.
- **Links (4.7.0):** the link scanner (accessibility) and the file URL scan now share the same rules: the domain and its parent domains are checked (`a.b.evil.co.uk` matches `evil.co.uk`), and Unicode and punycode (`xn--`) spellings are both looked up. A domain that mixes look-alike letters from several alphabets (for example a Cyrillic "а" inside a Latin name) is reported as deceptive even if no list knows it. The screen text is now lowercased with a fixed locale: in a Turkish locale, "I" became "ı" and ASCII domains were missed.
- **Scan a folder or a file (4.6.1):** the menu of the home screen has two new entries, "Scan a folder…" and "Scan a file…". They open the system picker and scan only what you choose, ignoring the scan options in Settings. Folders must be on internal or SD storage; a file without a real path (cloud provider) is scanned from a temporary copy that is deleted afterwards.
- **Auto-update time (4.6.1):** in Settings → Updates → Auto-update options, a new "Update time" setting lets you pick the time of day of the check (for daily, every-2-days and weekly updates; "Any time" keeps the system-timed behaviour). The job waits for an allowed network and is re-armed after each run; Android may start it slightly later (battery, Doze). The job also re-checks the chosen network policy when it starts, so a job fired by its deadline no longer downloads over mobile data or roaming when "Wi-Fi only" is selected. Reminder: to download in roaming, choose "Any network, roaming included" and, if Data Saver is on, allow the app under "Unrestricted data".
- **Share fix and several files (4.6.1):** sharing a file only opened the app without scanning it. The scan now runs from the main screen (progress and result shown there) and waits for the signature database if it is still loading after a cold start. Sharing also accepts several files at once Share → Asclépios AV now also accepts several files at once (they were limited to one). Shared files are scanned from temporary copies, all deleted after the scan (previously only the first copy was deleted).
- **Database loading (4.5.3):** the "loading" state is always released if a load is cancelled or fails, and a partially loaded database is no longer treated as loaded (it is reloaded).
- **Notification (4.5.2):** the persistent notification opens the app when tapped and shows the signature count (and files scanned) again, whether the link scanner or the realtime scanner is running.
- **Log scrolling (4.5.1):** the log can be scrolled back up again on the home screen.
- **Malicious URL scan in files (4.5.0, opt-in):** looks for web addresses inside APKs (DEX code and text assets) and text-like files, and checks their host against the malicious-domain database. A match joins the active threats. Needs the link scanner (it downloads the domain database). The binary manifest and resources of an APK are not read.
- **Trusted files list (4.5.0):** "Always ignore" on a threat adds the file's SHA-256 to a whitelist of files that are never reported again. The list can be imported from a text file with one SHA-256 per line, viewed and cleared in Settings → Advanced. An online whitelist of known-good files (`hypatia-whitelist-sha256-bloom.bin`, same signed bloom format as the other databases) is downloaded and loaded with the signature databases; it can be turned off in Settings → Updates.
- **NSRL import (4.5.0, optional, manual):** Settings → Advanced → NSRL list imports the SHA-256 of known Android APKs prepared from the NIST NSRL, so they are never reported. See [the tutorial](#import-the-nsrl-whitelist-optional).
- **Active threats (4.5.0):** a new "Active threats" line on the home screen opens the list of threats still active. Each threat shows why it was flagged (signature database match and hash type, file, SHA-256, date) with VirusTotal lookup, delete / uninstall and ignore actions. Threats stay listed until the file is deleted, the app is uninstalled or the threat is ignored.
- **Ransomware decoy files (4.5.0, opt-in):** bait files in Download, Documents, Pictures and DCIM. If an app modifies, renames or deletes one, you get an alert and the bait is put back. Only works while the realtime scanner is running; ransomware that only targets specific file extensions may ignore a `.txt` bait.
- **Mass rename detection (4.5.0, opt-in):** alerts when at least 15 files get a suffix added to their name within 10 seconds, the signature of ransomware encrypting files in place. Needs the realtime scanner.
- **Redesign (4.4.0):** red theme (light and dark), a status card with signature and last-update tiles, a large Start / Stop scan button and a badge showing whether realtime protection is active. The log is hidden until you tap "Show log".
- **Settings page (4.4.0):** a categorised Settings screen (Network, Updates, Protection, Scans, Advanced), opened with the gear icon, replaces the overflow menu. Scan options (apps, external storage, removable storage, deep scan, /system) are now remembered between launches.
- **Last scan (4.4.0):** a new card on the main screen shows the date of the last completed scan, its result (threats detected or none) and the number of files checked.
- **Automatic update options (4.4.0):** choose the frequency (every 6 h, 12 h, once a day, every 2 days, once a week) and the allowed network (Wi-Fi only, Wi-Fi + mobile data without roaming, or any network including roaming). The default stays once a day on Wi-Fi. Enabling automatic updates now schedules a first check right away.
- **Scan animation (4.4.1):** the Asclépios shield turns while a scan is running (a lightweight frame animation of about 90 KB).
- **Home screen (4.4.1):** the app version is shown under the name, the last-update tile also shows the time, the main card uses more of the screen height and the log uses the same font as the rest of the app.
- **Database date (4.3.1):** the main screen shows the date and time of the last database update under the signature count.
- **Manual update check (4.3.1):** a new "Check for app update" entry (Settings → Advanced) queries the latest release of this repository on GitHub when tapped (never automatically) and offers to open the release page.
- **Database servers (4.3.1):** the default server is now [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) (signing key `B93D98077D1C`), the Maintain Team servers (Codeberg and GitHub mirror) remain available, and the README lists every server with its signing key.
- **Rename and identity:** the app is now called **Asclépios AV** with the application id `fr.jd.asclepios`, so it installs next to the original Hypatia and does not share its settings. It has a new icon, every "Hypatia" label shown in the app was renamed, the license shown in the app is corrected to AGPL-3.0 (as in `LICENSE`) and a copyleft line for this fork was added. The original attributions and credits are kept.

- **Modernisation:** removed the deprecated `AsyncTask` (scans and database downloads now run on a dedicated thread pool, with logs and notifications always posted from the main thread); an exception during a scan is now logged instead of crashing the app.
- **Android 16 target:** `targetSdk` raised from 34 to 36, with edge-to-edge window insets handling, removal of the `onBackPressed()` override (predictive back) and the `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` declaration on both foreground services.
- **Rotation / large screens:** the portrait lock is removed and configuration changes (rotation, resizing, folding) no longer recreate the main activity, so the log is preserved.
- **Translations:** complete French translation (the disclaimer, database server names, link scanner and notification strings were missing), notification texts (`Domain:` / `File:`) and service labels moved to translatable resources, and the Weblate updates from upstream PR #98 (bg, de, et, fi, pl, ro, ru) merged.
- **Link scanner:** the domain database is now loaded automatically (after GPG signature verification) when the link scanner needs it, instead of depending on the realtime scanner or a manual scan (based on upstream PR #94).
- **Database availability after a cold start:** the app now restores its database list on startup, so manual scans and the link scanner no longer report "no database" while the files are already on the device (based on a fix from upstream PR #101).
- **Root scan:** a new "Deep scan (root)" option (Settings → Scans) hashes /system, /vendor, /product, /data (including other apps' private data) and the other system partitions through a root shell (`su`), using the device's own `md5sum`, `sha1sum` and `sha256sum`. Since Android 11 apps only see their own data in `/data/data`, so the shell is started with `su --mount-master` (global mount namespace, like SD Maid does), falling back to plain `su` with a warning. Nothing is installed, and no dependency is added. The system / apps / internal storage options keep working on their own (without root, or if root is refused); when the root scan succeeds they are skipped since it already covers them. Matches are reported with the usual notifications, but deleting a file in a protected location from the notification is not possible without root.
- **New and updated apps:** while the realtime scanner is running, the APKs of apps being installed or updated are scanned automatically.
- **Database sanity checks:** downloads are rejected when empty or truncated (the previous working file is kept), empty databases are refused at load time, and a warning is shown when the built-in test signatures are missing.
- **Release workflow:** pushing a `v*` tag (for example `v4.5.1`) now builds, signs and publishes a GitHub release automatically from this repository, instead of MaintainTeam's.
- **Documentation:** the French README was rewritten to match the English one.

Not merged from upstream: the UI redesign of PR #101 (scan progress card and threat list), which the maintainers asked to be submitted separately.

Import the NSRL whitelist (optional)
------------------------------------

The [NSRL](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl) (NIST National Software Reference Library) lists the hashes of a huge number of known software files, including Android apps. Importing the hashes of the known **APK files** means they are never reported. It is entirely optional and manual, because the data set is far too big to ship or to read on a phone: you prepare a small text file on a computer, then import it.

"Known" in the NSRL means catalogued, not guaranteed safe, and a trusted file overrides a signature match. Only import it if you accept that.

1. **Download** the *android* set (or *android minimal*, smaller) from the [Current RDS Hash Sets](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds) page and unzip it on a computer. It is a SQLite database that can reach **tens of gigabytes** once unzipped. Read the `README` of the set and the [RDSv3 documentation](https://s3.amazonaws.com/rds.nsrl.nist.gov/RDS/RDSv3_Docs/RDSv3.pdf).
2. **Install** the [`sqlite3`](https://www.sqlite.org/download.html) command-line tool and check the table: `sqlite3 -readonly RDS_android.db ".schema FILE"` should show `sha256` and `file_name` columns.
3. **Export** the SHA-256 of the APK files only (the app hashes whole files, so only entries that are APKs are useful). This can take a while on a large database:

   ```
   sqlite3 -readonly RDS_android.db "SELECT DISTINCT lower(sha256) FROM FILE WHERE lower(file_name) LIKE '%.apk';" > nsrl-apk.sha256
   ```

4. **Check** the result: one 64-character hash per line. The app keeps at most **3,000,000** fingerprints (8 bytes of memory each).
5. **Copy** `nsrl-apk.sha256` to the phone. In the app open **Settings → Advanced → NSRL list (manual import) → Import…** and pick the file. A new import replaces the previous one, and **Remove** deletes it.

Any text file containing 64-character hexadecimal hashes works (plain lists, CSV, quoted exports). To use a list of your own instead, use **Settings → Advanced → Trusted files → Import…**.

**Online lookup instead of an import (4.9.0).** If you would rather not prepare a file, use **Settings → Advanced → NSRL online lookup** instead: enter a [HashScanner](https://www.hashscanner.com/register) API key (free account), tap **Test**, then switch the option on after reading the privacy notice. When a file is detected, its SHA-256 (never the file) is sent over https to `api.hashscanner.com`, which sees your IP address and your key; nothing is sent otherwise. Each plan has its own limits (see [their pricing](https://www.hashscanner.com/pricing)); since only detections are looked up and answers are cached, the number of requests stays low. Unlike the manual import, a match does not hide the detection, it only adds a note to it.

Features
--------
- Near zero battery impact: you'll never notice any impact on battery at all
- Extremely fast: it can scan small files (1MB) in <20ms, and even large files (40MB) in 1000ms.
- Memory efficient: with the default databases enabled it uses under 120MB.
- Regular scan: allowing selection of /system, internal storage, external storage, and installed apps
- Realtime scanner: can detect malware in realtime on write/rename in internal storage, and scans apps as they are installed or updated
- Completely offline by default: Internet is only used to download signature databases, files will never ever leave your device (the optional online NSRL lookup, off by default, sends only the SHA-256 of a file that was just detected, never the file)
- Optional automatic database updates: configurable frequency (6 h to once a week) and network (Wi-Fi only by default, mobile data optional), downloads only if the server has a newer file (HTTP 304)
- Persistence: will automatically restart on boot/update
- Minimal dependencies: the app only uses libraries when necessary
- Signature databases can be enabled/disabled at the users demand


Database servers and signing keys
---------------------------------
By default, Asclépios AV downloads its databases from [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases). To switch to another server, open Settings (gear icon in the top right of the main screen), then `Network` → `Database server override`. The matching signing key is applied automatically; a custom server needs its key entered manually under `Advanced` → `Database signing key`.

| Server (name in the app) | URL | Signing key |
|---|---|---|
| **Primary Server** (default, Jdont9) | https://jdont9.github.io/HypatiaDatabases/ | `B93D98077D1C` |
| Maintain Team Server (Codeberg) | https://maintainteam.codeberg.page/HypatiaDatabases/ | `5298C0C0C3E73288` |
| Maintain Team Server Mirror (GitHub) | https://maintainteam.github.io/HypatiaDatabases/ | `5298C0C0C3E73288` |
| AXP.OS | https://lav.axpos.org/db/ | `14C17E7F99EABF3F` |

Sources: [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) · [MaintainTeam/HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) · [Codeberg mirror](https://codeberg.org/MaintainTeam/HypatiaDatabases)

Troubleshooting
------------------
- **The app crashes and is very buggy:**
The first thing to check is if you have extended databases enabled. Extended databases require more RAM (8 GB), and can occasionally cause the app to be very buggy.
- **Unable to download databases:**
If this occurs, try opening Settings (gear icon in the top right of the main screen) and tap `Database server override` under `Network`. This uses a mirror database in case the main database is down.
- **There are false positives:**
This occasionally occurs due to the nature of bloom filters. If you believe there is a false positive, first, rescan. This will sometimes fix the false positive. And if this still returns a false positive, scan the file to [VirusTotal](https://www.virustotal.com/gui/home/upload), and this will tell you if you truly have a false positive or rather some malware. 
- **The databases reload from time to time ("Loading databases" shows up again):**
The databases are kept in memory, and they are large. When Android is short on memory or restricts the app in the background, it can stop the app process, and the databases then have to be loaded again the next time the realtime scanner, the link scanner, an automatic update or the app itself starts. This is normal and cannot be avoided completely. To reduce it, disable battery optimization for the app (Android Settings → Apps → Asclépios AV → Battery → Unrestricted / Don't optimize), keep the realtime scanner running, and avoid the extended databases on devices with little RAM. A reload also happens after a real database update. Since 4.5.3, a load that is cancelled or fails no longer leaves the app stuck in the "loading" state.

APK Info & Security
--------------------

Both debug, release and nightly versions built by GitHub Actions. You can check checksum notice in Release Actions or/and checksum.txt in releases to compare with Application's

Releases of this fork (Asclépios AV) are signed with a key whose SHA-256 certificate fingerprint is:
```
6D:D9:76:DD:3E:77:AF:FE:AB:CF:03:3B:B6:AC:3E:07:B8:53:31:D1:EC:60:1F:F0:27:78:CA:EF:73:EE:C1:B6
```
Check an APK with `apksigner verify --print-certs`. These releases do not update the original Hypatia (different application id and signing key).

For reference, this is the SHA fingerprint of the signing key of the original Hypatia, used by MaintainTeam's official releases:
```
1B:00:8D:64:BB:95:AB:47:74:D6:8B:87:F2:2B:8B:E9:A2:72:F4:92:4D:F5:20:29:D7:E6:18:38:35:D9:18:CC
```

Technical Details
------------------
- Signature databases are serialized Guava BloomFilter object format
- Signature databases will not be redownloaded if the file hasn't changed on the server (304 not modified)
- Optional JobScheduler task (every 6 h to once a week, once a day by default; Wi-Fi only by default, mobile data optional) checks for newer databases and downloads them when present
- Signatures are stored using BloomFilters for O(k) lookup
- Files have their MD5/SHA-1/SHA-256 hashes calculated in one pass
- Realtime scanner is multithreaded and will use half of the device's core count for scanning multiple files asynchronously
- Realtime scanning powered by a recursive FileObserver
- Scans and downloads run on a dedicated thread pool (no deprecated `AsyncTask`); logs and notifications are always emitted from the main thread

Permissions
-----------------
- `ACCESS_NETWORK_STATE`: Checks if a network is available before updating databases.
- `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_SPECIAL_USE`: Used for realtime scanning.
- `INTERNET`: Download and update databases, and the optional online NSRL lookup.
- `MANAGE_EXTERNAL_STORAGE`: Used for reading malicious files for scanning, and deleting infected files.
- `WRITE_EXTERNAL_STORAGE` and `READ_EXTERNAL_STORAGE`: Used for scanning and removing infected files on older Android versions.
- `QUERY_ALL_PACKAGES`: Used for scanning malicious apps.
- `RECEIVE_BOOT_COMPLETED`: Restart the app on reboot.
- `REQUEST_DELETE_PACKAGES`: Used for removing infected apps.
- `POST_NOTIFICATIONS`: Notifications.
- `WAKE_LOCK`: Keeps phone awake while scanning to prevent the process from being killed.
- `ACCESIBILITY_SERVICE`: Used to allow the link scanner to read the screen and check for malicious domains.
- `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`: Required for receiver declarations in Android.

Building
-----
Building the app is simliar to most android apps, but if you would like to sync the app in Android Studio, you might need to add the following to [metadata-verification.xml](https://github.com/MaintainTeam/Hypatia/blob/stable/gradle/verification-metadata.xml):
```xml
      <trusted-artifacts>
         <trust file=".*-javadoc[.]jar" regex="true"/>
         <trust file=".*-sources[.]jar" regex="true"/>
      </trusted-artifacts>
```

Goals
-----
- Be fast
- Don't eat batteries
- Use minimal permissions
- Use libraries only when necessary

Credits
-------
- ClamAV for the databases (GPLv2)
- ESET for extra databases (BSD 2-Clause)
- Nex (@botherder) for extra databases (CC BY-SA 4.0)
- Amnesty International for extra databases (CC BY 2.0)
- Echap for extra databases (CC BY 4.0)
- MalwareBazaar for extra databases (CC0)
- HashScanner for the optional online NSRL lookup API
- RecursiveFileObserver.java (GPL-3.0-or-later): Daniel Gultsch, ownCloud Inc., Bartek Przybylski
- GPGDetachedSignatureVerifier.java (GPL-2.0-or-later): Federico Fissore, Arduino LLC
- Petra Mirelli for the app banner/feature graphic and various tweaks.
- @eloitor: Translations work
- Icons: Google/Android/AOSP, License: Apache 2.0, https://google.github.io/material-design-icons/

Translations
------------
- Afrikaans: Oswald van Ginkel
- Arabic: abdelbasset jabrane, ABDO GM
- Chinese (Simplified): Sdarfeesh, Crit, 大王叫我来巡山
- Chinese (Traditional Han script): 張可揚
- Croatian: lukapiplica
- Czech: Fjuro
- Estonian: Priit Jõerüüt
- Finnish: huuhaa, Ricky Tigg
- French: cardpuncher, Jean-Luc Tibaux, Petra Mirelli, thraex
- Hebrew: elid34
- Galician: ghose, josé m
- German: thereisnoanderson, Balthazar1234, Petra Mirelli, Ettore Atalan
- Greek: Dimitris Vagiakakos
- Indonesian: Adrien N
- Italian: Tommaso Fonda, srccrow, Petra Mirelli, Dark Space
- Japanese: honyaku
- Polish: Marcin Mikołajczak
- Portuguese (Brazil): lucasmz
- Portuguese: jontaix, inkhorn, ssantos
- Romanian: Renko
- Russian: yurtpage, q1011, Andrey
- Slovak: Pa Di
- Spanish: gallegonovato, Manuel-Senpai, Petra Mirelli
- Turkish: cardpuncher
- Ukrainian: Fqwe1

Notices
-------
- Divested Computing Group is not affiliated with Cisco or ESET
- MaintainTeam is not affiliated with Cisco or ESET
- Hypatia is not sponsored or endorsed by Cisco or ESET

Support the project
-------------------

The app is free and will stay free. If you like it and want to thank its author, you can donate through [PayPal](https://www.paypal.me/jd02310). It is entirely optional: a donation gives no particular support entitlement.
