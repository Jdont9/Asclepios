Asclépios AV (`fr.jd.asclepios`): personal fork of MaintainTeam/Hypatia, see the README for the full list of changes.

## New Features
- Online NSRL lookup (optional, off by default, no extra battery use): Settings → Advanced → NSRL online lookup asks the HashScanner API whether a file that was just detected is cataloged in the NIST NSRL (1.5 billion+ known file hashes), with nothing to import.
- Needs your own HashScanner API key (a free account is enough). The key is stored encrypted with the Android Keystore and a Test button checks it.
- Only the SHA-256 of a file the signature databases have just flagged is sent over https (never the file, and nothing at all while nothing is detected). Answers are cached on the device, a rate limit or quota error (429) pauses the lookups for a while, and the Tor/Orbot setting is honoured.
- A match does not whitelist the file (the NSRL says "cataloged", not "safe"): the detection stays in the list and in the notification, with a "Known to the NIST NSRL: ..." line.

## Fixes
- The NSRL tutorial link in Settings → Advanced now opens the tutorial in the README (in French, German, Spanish, Italian, Polish and Turkish, English for the other languages). It pointed to the wrong repository.

## Notes
- The README now says that the app is offline by default and describes this optional lookup; the privacy notice is also shown in the app before the option can be switched on.
- Translations of the new strings are in all 27 languages and have not necessarily been reviewed by native speakers.
