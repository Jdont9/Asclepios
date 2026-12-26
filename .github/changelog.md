Asclépios AV (`fr.jd.asclepios`): personal fork of MaintainTeam/Hypatia, see the README for the full list of changes.

## New Features
- Scan a link: new entry in the home screen menu, next to folder and file scans. Type or paste the address.
- Share a link to Asclépios (browser, SMS, messaging app) to check it the same way.
- Links are checked against the local domain database (no accessibility permission, nothing is sent). From the result you can open the VirusTotal page of the domain in your browser.
- Tap the icon of the last-update tile to update the databases manually, on the networks allowed in the update settings.
- Hidden code hints in APK analysis: code disguised as a picture or data file, and declared components missing from the code (possible packer). Applies to APK files and to apps that do not come from a known store; it only adds to the risk score.

## Notes
- Only the domain is checked, not the page content; redirects and shortened links are not followed.
- New strings are translated into all 27 languages and have not necessarily been reviewed by native speakers.
