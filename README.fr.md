> [!WARNING]
> ### Ceci est un fork de l'application [originale](https://github.com/Divested-Mobile/Hypatia) (abandonnée) de DivestOS.
> ### Ce dépôt ([Jdont9/Asclepios](https://github.com/Jdont9/Asclepios)) est **Asclépios AV**, mon fork personnel de [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), voir [Modifications de ce fork](#modifications-de-ce-fork-490).

![Bannière](./fastlane/metadata/android/en-US/images/featureGraphic.png)

Asclépios AV
============
_Un fork d'[Hypatia](https://github.com/MaintainTeam/Hypatia), créé à l'origine par Divested Computing Group._

Vue d'ensemble
--------------
Asclépios AV est un fork d'Hypatia, le premier scanner de logiciels malveillants FOSS (logiciel libre) au monde pour Android. Il est propulsé par des bases de données de signatures de style ClamAV.

[<img src="./graphics/translation-status.png"
     alt="État des traductions : 323 chaînes, 28 langues, 100 % traduit"
     height="66">](./app/src/main/res)

Autres langues : [English](README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Türkçe](README.tr.md)

Assistance par IA
-----------------

J'utilise [Claude](https://claude.ai) (l'assistant IA d'Anthropic) pour écrire et mettre à jour le code de ce fork, ainsi que pour traduire ses chaînes et ses fichiers README. Les traductions faites ainsi n'ont pas forcément été relues par des locuteurs natifs : les corrections sont les bienvenues.


Modifications de ce fork (4.9.1)
--------------------------------
Asclépios AV (identifiant d'application `fr.jd.asclepios`) est [mon fork personnel](https://github.com/Jdont9/Asclepios) de [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), lui-même un fork de l'application abandonnée [Divested-Mobile/Hypatia](https://github.com/Divested-Mobile/Hypatia). Les APK signés sont sur la [page des Releases](https://github.com/Jdont9/Asclepios/releases). Par rapport à la branche `stable` d'origine (3.18) :

- **Analyse de lien et mise à jour manuelle (4.9.1) :** partagez un lien vers Asclépios, ou choisissez *Analyser un lien* dans le menu de l’accueil, pour vérifier son domaine dans la base locale (sans permission d’accessibilité, rien n’est envoyé). Le résultat permet d’ouvrir la page VirusTotal du domaine dans votre navigateur. Seul le domaine est vérifié ; les liens raccourcis et les redirections ne sont pas suivis. Sur l’accueil, toucher l’icône de la case de dernière mise à jour lance la mise à jour des bases, sur les réseaux autorisés dans les réglages de mise à jour.
- **Indices de code caché (4.9.1) :** les fichiers APK, et les applis installées qui ne viennent pas d’un magasin connu, sont examinés à la recherche de code déguisé en image ou fichier de données, et de composants déclarés mais absents du code DEX (packer possible). Ces indices ne font qu’augmenter le score de risque, car des applis légitimes utilisent aussi des packers.
- **Traductions (toutes les langues complètes) :** toutes les chaînes de l'application sont maintenant traduites dans les 27 langues (afrikaans, arabe, bulgare, chinois simplifié et traditionnel, croate, tchèque, estonien, finnois, français, galicien, allemand, grec, hébreu, indonésien, italien, japonais, polonais, portugais et portugais du Brésil, roumain, russe, slovaque, espagnol, tamoul, turc, ukrainien), au lieu de 80 à 95 chaînes sur 323 pour la plupart. Le badge des traductions est maintenant généré depuis ce dépôt (`graphics/translation-status.png`) au lieu du projet Weblate de l'Hypatia d'origine, et le badge IzzyOnDroid (Hypatia d'origine) a été retiré. Le README existe en français, allemand, espagnol, italien, polonais et turc, et reste synchronisé avec le README anglais.
- **Recherche NSRL en ligne (4.9.0, optionnelle, désactivée par défaut, sans consommation de batterie supplémentaire) :** Paramètres → Avancé → *Recherche NSRL en ligne* demande à l'API [HashScanner](https://www.hashscanner.com/api) si un fichier qui vient d'être détecté est répertorié dans le NSRL du NIST (plus de 1,5 milliard d'empreintes de fichiers connus), sans rien à importer. Elle nécessite votre propre clé API HashScanner (un compte gratuit suffit), stockée chiffrée avec le Keystore Android ; un bouton *Tester* la vérifie. Seul le SHA-256 d'un fichier que les bases de signatures viennent de signaler est envoyé en https (jamais le fichier, et rien du tout tant que rien n'est détecté). Les réponses sont conservées sur l'appareil pour les analyses suivantes, un code 429 (limite de débit ou quota mensuel) suspend les requêtes un moment, et le réglage Tor/Orbot est respecté. Une correspondance ne met **pas** le fichier en liste blanche, car le NSRL dit seulement « répertorié », pas « sûr » : la détection reste dans la liste et dans la notification, avec une ligne « Connu du NSRL du NIST : … » pour vous aider à décider. Correction aussi du lien du tutoriel NSRL dans l'application, qui n'ouvrait pas le tutoriel.
- **Téléchargements temporaires (4.8.2) :** la surveillance des APK ignore les fichiers Android commençant par `.pending-` pendant le téléchargement, ce qui évite les notifications d'audit APK prématurées. Le fichier final reste éligible à l'audit lors d'un événement de fichier ; l'analyse antivirus en temps réel reste inchangée. Les fichiers se terminant par `.part` ou `.crdownload` ne sont pas non plus considérés comme des APK installables.
- **Correction du nombre de signatures (4.8.1) :** le nombre de signatures de l'écran d'accueil était coupé à droite (le dernier chiffre manquait). Le texte se réduit maintenant automatiquement pour tenir dans sa tuile. Dépendances mises à jour (Android Gradle Plugin 9.5.3, coroutines Kotlin 1.11.0, Guava 33.8.0, BouncyCastle 1.87, commons-io 2.22.0).
- **Audit de l'appareil et durcissement (4.8.0, sans consommation de batterie supplémentaire) :**
  - *Vérification de la configuration de l'appareil* (Paramètres → Protection, activée par défaut, désactivable) : à la fin d'une analyse complète, signale l'absence de verrouillage d'écran, le débogage USB ou sans fil, les options pour les développeurs, un stockage non chiffré, un correctif de sécurité de plus de 6 mois et un DNS privé désactivé, chacun avec un bouton vers le réglage système correspondant. Ce que vous ignorez reste ignoré.
  - *Services sensibles actifs* (Paramètres → Protection) : liste les applications tierces qui ont réellement activé un service d'accessibilité, l'accès aux notifications, l'administration de l'appareil, un clavier, l'affichage par-dessus ou l'installation d'applications inconnues. L'analyse du risque des applications compte aussi ces éléments (déclarés **et** activés), ce qui fait basculer les vrais trojans bancaires sans signaler toute application qui déclare simplement la permission.
  - *Suivi des mises à jour* (inclus dans l'analyse du risque) : conserve en local un petit instantané de ce que chaque application installée déclare et alerte quand une mise à jour lui donne un service d'accessibilité, l'administration de l'appareil, l'accès aux notifications, les SMS, l'affichage par-dessus ou l'installation d'applications qu'elle n'avait pas. La première observation sert seulement de référence.
  - *Nouveaux critères de risque* : version débogable, conçue pour Android avant 8.0, trafic non chiffré explicitement autorisé.
  - *Application durcie* : aucune sauvegarde ni transfert d'appareil à appareil de ses données (`allowBackup` désactivé, règles d'extraction), https uniquement (http:// n'est accepté que pour les serveurs de bases `.onion`), captures d'écran et aperçu dans les applications récentes bloqués (désactivable dans Avancé), et touches ignorées quand une autre application s'affiche par-dessus la liste des menaces ou ses boîtes de dialogue (anti-tapjacking).
  - *Anti-rollback des bases* : le serveur publie désormais un manifeste signé (`hypatia-manifest.txt`, et `hypatia-extended-manifest.txt` pour la base étendue) avec un numéro de séquence et le SHA-256 de chaque fichier. L'application refuse un manifeste plus ancien et tout fichier de base qui ne correspond pas, donc un ancien jeu de fichiers pourtant signé ne peut plus être rejoué. Dès qu'un serveur a publié un manifeste, un manifeste absent ou invalide n'est plus accepté ; les serveurs qui n'en ont jamais eu (serveurs personnalisés) continuent de fonctionner.
- **Domaines de phishing (4.7.1) :** la base de domaines malveillants inclut maintenant aussi les domaines de phishing actifs de [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database), après le même filtrage par liste d'autorisation que les autres sources supplémentaires. Aucun réglage à changer : l'analyseur de liens et la recherche d'URL dans les fichiers les utilisent dès la mise à jour des bases. L'application elle-même ne change pas dans cette version ; elle passe en 4.7.1 pour rester alignée avec les bases.
- **Détection de stalkerwares (4.7.0, activée par défaut) :** compare le nom de paquet et le certificat de signature des applications installées (et des fichiers APK) à une liste signée GPG, `hypatia-stalkerware-bloom.bin`, générée par [HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) à partir des [Stalkerware Indicators](https://github.com/AssoEchap/stalkerware-indicators) de l'association Echap. Le certificat est décisif ; un nom de paquet seul est ignoré pour les applications système. Mettez à jour les bases une fois pour télécharger la liste. Avant une désinstallation, l'application prévient que la personne qui a installé le stalkerware peut remarquer sa suppression, et renvoie vers stopstalkerware.org.
- **Analyse du risque des applications (4.7.0, activée par défaut, heuristique) :** score calculé à partir de ce que déclare le manifeste (service d'accessibilité, administrateur de l'appareil, accès aux notifications, SMS, affichage par-dessus, installation d'applications, micro, journal d'appels, contacts, position en arrière-plan, accès à tous les fichiers), de l'absence d'icône de lancement, d'une source d'installation inconnue et d'un signataire différent de l'application de même nom déjà installée. Seules les combinaisons déclenchent une alerte (profils de trojan bancaire, de surveillance et de contrôle à distance) et chaque raison est détaillée. Les données viennent de PackageManager, l'analyseur qu'utilise Android lui-même : un manifeste obfusqué ne peut pas le tromper. L'analyse se fait à l'installation et à la mise à jour, et sur la liste des applications pendant une analyse complète manuelle.
- **Surveillance des APK téléchargés (4.7.0, activée par défaut) :** un fichier `.apk` qui arrive dans le stockage (hors dossiers privés `Android/`), typiquement un téléchargement du navigateur, est analysé avant son installation. Une notification indique s'il est dangereux ou simplement installable. Les lots `.apks`, `.xapk` et `.apkm` sont signalés mais pas analysés. Nécessite le scanner temps réel.
- **Liens (4.7.0) :** l'analyseur de liens (accessibilité) et la recherche d'URL dans les fichiers appliquent maintenant les mêmes règles : le domaine et ses domaines parents sont vérifiés (`a.b.evil.co.uk` correspond à `evil.co.uk`), et les écritures Unicode et punycode (`xn--`) sont toutes deux recherchées. Un domaine qui mélange des lettres semblables de plusieurs alphabets (par exemple un « а » cyrillique dans un nom latin) est signalé comme trompeur même si aucune liste ne le connaît. Le texte de l'écran est désormais mis en minuscules avec une locale fixe : en turc, « I » devenait « ı » et les domaines ASCII étaient manqués.
- **Analyse d'un dossier ou d'un fichier (4.6.1) :** le menu de l'écran d'accueil propose deux nouvelles entrées, « Analyser un dossier… » et « Analyser un fichier… ». Elles ouvrent le sélecteur système et n'analysent que ce que vous choisissez, sans tenir compte des options d'analyse des Paramètres. Les dossiers doivent être sur le stockage interne ou la carte SD ; un fichier sans chemin réel (fournisseur cloud) est analysé à partir d'une copie temporaire supprimée ensuite.
- **Heure de mise à jour automatique (4.6.1) :** dans Paramètres → Mises à jour → Options de mise à jour automatique, un nouveau réglage « Heure de mise à jour » permet de choisir l'heure de la vérification (pour les mises à jour quotidiennes, tous les 2 jours et hebdomadaires ; « À tout moment » garde le comportement géré par le système). La tâche attend un réseau autorisé et se réarme après chaque exécution ; Android peut la lancer un peu plus tard (batterie, Doze). La tâche revérifie aussi la politique réseau choisie au démarrage : une tâche déclenchée par son échéance ne télécharge plus en données mobiles ou en itinérance quand « Wi-Fi uniquement » est choisi. Rappel : pour télécharger en itinérance, choisissez « Tous réseaux, itinérance comprise » et, si l'économiseur de données est activé, autorisez l'app dans « Données sans restriction ».
- **Correction du partage et plusieurs fichiers (4.6.1) :** le partage d'un fichier ouvrait seulement l'app sans l'analyser. L'analyse se lance maintenant depuis l'écran principal (progression et résultat affichés) et attend la base de signatures si elle est encore en chargement après un démarrage à froid. Le partage accepte aussi plusieurs fichiers à la fois Partager → Asclépios AV accepte maintenant plusieurs fichiers à la fois (un seul auparavant). Les fichiers partagés sont analysés à partir de copies temporaires, toutes supprimées après l'analyse (seule la première l'était avant).
- **Chargement de la base (4.5.3) :** l'état « chargement en cours » est toujours libéré si un chargement est annulé ou échoue, et une base partiellement chargée n'est plus considérée comme chargée (elle est rechargée).
- **Notification (4.5.2) :** la notification persistante ouvre de nouveau l'application au clic et affiche le nombre de signatures (et de fichiers analysés), que l'analyseur de liens ou le scanner temps réel soit actif.
- **Défilement du journal (4.5.1) :** le journal peut de nouveau être remonté sur l'écran d'accueil.
- **Recherche d'URL malveillantes dans les fichiers (4.5.0, optionnel) :** cherche les adresses web contenues dans les APK (code DEX et assets texte) et les fichiers de type texte, et compare leur hôte à la base de domaines malveillants. Une correspondance rejoint les menaces actives. Nécessite l'analyseur de liens (il télécharge la base de domaines). Le manifeste et les ressources binaires d'un APK ne sont pas lus.
- **Liste de fichiers de confiance (4.5.0) :** « Toujours ignorer » sur une menace ajoute le SHA-256 du fichier à une liste blanche : il n'est plus jamais signalé. La liste peut être importée depuis un fichier texte (un SHA-256 par ligne), consultée et vidée dans Paramètres → Avancé. Une liste blanche en ligne de fichiers sains (`hypatia-whitelist-sha256-bloom.bin`, même format bloom signé que les autres bases) est téléchargée et chargée avec les bases de signatures ; elle se désactive dans Paramètres → Mises à jour.
- **Import NSRL (4.5.0, optionnel, manuel) :** Paramètres → Avancé → Liste NSRL importe les SHA-256 d'APK Android connus préparés à partir du NSRL du NIST, pour qu'ils ne soient jamais signalés. Voir [le tutoriel](#importer-la-liste-blanche-nsrl-optionnel).
- **Menaces actives (4.5.0) :** une nouvelle ligne « Menaces actives » sur l'écran d'accueil ouvre la liste des menaces encore actives. Chaque menace indique pourquoi elle a été signalée (correspondance dans la base de signatures et type d'empreinte, fichier, SHA-256, date), avec recherche VirusTotal, suppression / désinstallation et ignorer. Une menace reste listée jusqu'à la suppression du fichier, la désinstallation de l'application ou son abandon par l'utilisateur.
- **Fichiers leurres anti-rançongiciel (4.5.0, optionnel) :** fichiers appâts dans Download, Documents, Pictures et DCIM. Si une application en modifie, renomme ou supprime un, vous recevez une alerte et l'appât est remis en place. Fonctionne uniquement quand le scanner temps réel tourne ; un rançongiciel qui ne cible que certaines extensions peut ignorer un appât `.txt`.
- **Détection de renommage en masse (4.5.0, optionnel) :** alerte quand au moins 15 fichiers reçoivent un suffixe en 10 secondes, signature d'un rançongiciel qui chiffre les fichiers sur place. Nécessite le scanner temps réel.
- **Refonte graphique (4.4.0) :** thème rouge (clair et sombre), carte d'état avec tuiles signatures et dernière mise à jour, gros bouton Lancer / Arrêter l'analyse et badge indiquant si la protection en temps réel est active. Le journal reste masqué tant qu'on n'appuie pas sur « Afficher le journal ».
- **Page de paramètres (4.4.0) :** un écran de paramètres par catégories (Réseau, Mises à jour, Protection, Analyses, Avancé), ouvert par l'icône d'engrenage, remplace le menu à trois points. Les options d'analyse (applications, stockage externe, stockage amovible, analyse approfondie, /system) sont désormais conservées d'un lancement à l'autre.
- **Dernière analyse (4.4.0) :** une nouvelle carte de l'écran principal affiche la date de la dernière analyse terminée, son résultat (menaces détectées ou aucune) et le nombre de fichiers vérifiés.
- **Options de mise à jour automatique (4.4.0) :** choix de la fréquence (toutes les 6 h, 12 h, une fois par jour, tous les 2 jours, une fois par semaine) et du réseau autorisé (Wi-Fi uniquement, Wi-Fi + données mobiles hors itinérance, ou tous réseaux itinérance comprise). Le réglage par défaut reste une fois par jour en Wi-Fi. Activer les mises à jour automatiques planifie désormais une première vérification immédiate.
- **Animation d'analyse (4.4.1) :** le bouclier d'Asclépios tourne pendant une analyse (animation par images légère, environ 90 Ko).
- **Écran d'accueil (4.4.1) :** le numéro de version s'affiche sous le nom, la tuile de dernière mise à jour indique aussi l'heure, la carte principale occupe plus de hauteur d'écran et le journal utilise la même police que le reste de l'application.
- **Date des bases (4.3.1) :** l'écran principal affiche la date et l'heure de la dernière mise à jour des bases sous le nombre de signatures.
- **Vérification manuelle des mises à jour (4.3.1) :** une nouvelle entrée « Rechercher une mise à jour de l'application » (Paramètres → Avancé) interroge la dernière release de ce dépôt sur GitHub uniquement quand on la touche (jamais automatiquement) et propose d'ouvrir la page de la release.
- **Serveurs de bases (4.3.1) :** le serveur par défaut est désormais [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) (clé de signature `B93D98077D1C`), les serveurs Maintain Team (Codeberg et miroir GitHub) restent disponibles, et le README liste chaque serveur avec sa clé de signature.
- **Nom et identité :** l'application s'appelle désormais **Asclépios AV** avec l'identifiant `fr.jd.asclepios` : elle s'installe à côté d'Hypatia et ne partage pas ses réglages. Elle a une nouvelle icône, tous les libellés « Hypatia » affichés dans l'application ont été renommés, la licence affichée dans l'application est corrigée en AGPL-3.0 (comme dans `LICENSE`) et une ligne de copyleft pour ce fork a été ajoutée. Les attributions et crédits d'origine sont conservés.

- **Modernisation :** suppression d'`AsyncTask` (déprécié) : les analyses et les téléchargements de bases tournent sur un pool de threads dédié, et les journaux et notifications partent toujours du thread principal ; une exception pendant une analyse est désormais journalisée au lieu de faire planter l'application.
- **Cible Android 16 :** `targetSdk` passé de 34 à 36, avec gestion de l'affichage bord à bord, suppression de la surcharge de `onBackPressed()` (geste retour prédictif) et déclaration de `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` sur les deux services de premier plan.
- **Rotation / grands écrans :** le verrouillage en portrait est retiré et les changements de configuration (rotation, redimensionnement, pliage) ne recréent plus l'activité principale, ce qui conserve le journal.
- **Traductions :** traduction française complète (avertissement, noms des serveurs de bases, analyseur de liens et notifications manquaient), textes des notifications (`Domaine :` / `Fichier :`) et libellés des services déplacés dans des ressources traduisibles, et intégration des mises à jour Weblate de la PR amont #98 (bg, de, et, fi, pl, ro, ru).
- **Analyseur de liens :** la base de domaines est désormais chargée automatiquement (après vérification de sa signature GPG) quand l'analyseur en a besoin, sans dépendre du scanner temps réel ni d'une analyse manuelle (d'après la PR amont #94).
- **Bases disponibles après un démarrage à froid :** l'application restaure sa liste de bases au lancement, donc l'analyse manuelle et l'analyseur de liens n'affichent plus « aucune base » alors que les fichiers sont déjà sur l'appareil (d'après un correctif de la PR amont #101).
- **Analyse root :** une nouvelle option « Analyse approfondie (root) » (Paramètres → Analyses) calcule les empreintes de /system, /vendor, /product, /data (y compris les données privées des autres applications) et des autres partitions système via un shell root (`su`), avec les commandes `md5sum`, `sha1sum` et `sha256sum` de l'appareil. Depuis Android 11, une application ne voit que ses propres données dans `/data/data` : le shell est donc lancé avec `su --mount-master` (espace de montage global, comme le fait SD Maid), avec un retour à `su` simple et un avertissement. Rien n'est installé et aucune dépendance n'est ajoutée. Les cases système / applications / stockage interne continuent de fonctionner seules (sans root, ou si le root est refusé) ; quand l'analyse root réussit, elles sont ignorées car déjà couvertes. Les détections s'affichent avec les notifications habituelles, mais supprimer un fichier situé dans un emplacement protégé depuis la notification est impossible sans root.
- **Applications installées ou mises à jour :** tant que le scanner en temps réel tourne, les APK des applications en cours d'installation ou de mise à jour sont analysés automatiquement.
- **Vérifications de cohérence des bases :** les téléchargements vides ou tronqués sont rejetés (le fichier précédent est conservé), les bases vides sont refusées au chargement, et un avertissement s'affiche si les signatures de test intégrées sont absentes.
- **Workflow de publication :** pousser un tag `v*` (par exemple `v4.5.1`) compile, signe et publie désormais automatiquement une release GitHub depuis ce dépôt, au lieu de celui de MaintainTeam.
- **Documentation :** le README français a été réécrit pour correspondre à la version anglaise.

Non repris de l'amont : la refonte de l'interface de la PR #101 (carte de progression et liste des menaces), que les mainteneurs ont demandé de proposer séparément.

Importer la liste blanche NSRL (optionnel)
------------------------------------------

Le [NSRL](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl) (National Software Reference Library du NIST) recense les empreintes d'un très grand nombre de fichiers logiciels connus, dont des applications Android. Importer les empreintes des **fichiers APK** connus évite qu'ils soient signalés. C'est entièrement optionnel et manuel, car la base est bien trop grosse pour être fournie ou lue sur un téléphone : on prépare un petit fichier texte sur un ordinateur, puis on l'importe.

« Connu » dans le NSRL veut dire répertorié, pas sûr à coup sûr, et un fichier de confiance l'emporte sur une signature. N'importez la liste que si vous l'acceptez.

1. **Téléchargez** le jeu *android* (ou *android minimal*, plus petit) depuis la page [Current RDS Hash Sets](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds) et décompressez-le sur un ordinateur. C'est une base SQLite qui peut atteindre **plusieurs dizaines de gigaoctets** décompressée. Lisez le `README` du jeu et la [documentation RDSv3](https://s3.amazonaws.com/rds.nsrl.nist.gov/RDS/RDSv3_Docs/RDSv3.pdf).
2. **Installez** l'outil en ligne de commande [`sqlite3`](https://www.sqlite.org/download.html) et vérifiez la table : `sqlite3 -readonly RDS_android.db ".schema FILE"` doit montrer les colonnes `sha256` et `file_name`.
3. **Exportez** les SHA-256 des seuls fichiers APK (l'appli hashe des fichiers entiers, seules les entrées qui sont des APK servent). Cela peut être long sur une grosse base :

   ```
   sqlite3 -readonly RDS_android.db "SELECT DISTINCT lower(sha256) FROM FILE WHERE lower(file_name) LIKE '%.apk';" > nsrl-apk.sha256
   ```

4. **Vérifiez** le résultat : une empreinte de 64 caractères par ligne. L'appli conserve au plus **3 000 000** empreintes (8 octets de mémoire chacune).
5. **Copiez** `nsrl-apk.sha256` sur le téléphone. Dans l'appli, ouvrez **Paramètres → Avancé → Liste NSRL (import manuel) → Importer…** et choisissez le fichier. Un nouvel import remplace le précédent, et **Retirer** le supprime.

Tout fichier texte contenant des empreintes hexadécimales de 64 caractères convient (listes simples, CSV, exports entre guillemets). Pour utiliser votre propre liste, passez plutôt par **Paramètres → Avancé → Fichiers de confiance → Importer…**.

**Recherche en ligne plutôt qu'un import (4.9.0).** Si vous préférez ne pas préparer de fichier, utilisez plutôt **Paramètres → Avancé → Recherche NSRL en ligne** : saisissez une clé API [HashScanner](https://www.hashscanner.com/register) (compte gratuit), touchez **Tester**, puis activez l'option après avoir lu l'avis de confidentialité. Quand un fichier est détecté, son SHA-256 (jamais le fichier) est envoyé en https à `api.hashscanner.com`, qui voit votre adresse IP et votre clé ; rien n'est envoyé sinon. Chaque offre a ses propres limites (voir [leurs tarifs](https://www.hashscanner.com/pricing)) ; comme seules les détections sont interrogées et que les réponses sont conservées, le nombre de requêtes reste faible. Contrairement à l'import manuel, une correspondance ne masque pas la détection : elle y ajoute seulement une note.

Caractéristiques
----------------
- Impact quasi nul sur la batterie : vous ne remarquerez aucun effet sur l'autonomie
- Extrêmement rapide : il peut analyser de petits fichiers (1 Mo) en moins de 20 ms, et même de gros fichiers (40 Mo) en 1000 ms
- Économe en mémoire : avec les bases de données par défaut, il utilise moins de 120 Mo
- Analyse manuelle : permet de sélectionner /system, le stockage interne, le stockage externe et les applications installées
- Scanner en temps réel : détecte les logiciels malveillants à l'écriture ou au renommage de fichiers dans le stockage interne, et analyse les applications lors de leur installation ou mise à jour
- Entièrement hors ligne par défaut : Internet n'est utilisé que pour télécharger les bases de signatures, les fichiers ne quittent jamais votre appareil (la recherche NSRL en ligne, optionnelle et désactivée par défaut, envoie uniquement le SHA-256 d'un fichier qui vient d'être détecté, jamais le fichier)
- Mises à jour automatiques optionnelles des bases : fréquence (de 6 h à une fois par semaine) et réseau configurables (Wi-Fi uniquement par défaut, données mobiles en option), avec téléchargement seulement si le serveur a un fichier plus récent (HTTP 304)
- Persistance : redémarre automatiquement au démarrage et après une mise à jour
- Code source minuscule : il peut être audité même par quelqu'un ayant une expérience de base en programmation
- Dépendances minimales : l'application n'utilise des bibliothèques que lorsque c'est nécessaire
- Les bases de signatures peuvent être activées ou désactivées à la demande de l'utilisateur


Serveurs de bases de données et clés de signature
-------------------------------------------------
Par défaut, Asclépios AV télécharge ses bases depuis [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases). Pour changer de serveur, ouvrez les Paramètres (icône d'engrenage en haut à droite de l'écran principal), puis `Réseau` → `Remplacer le serveur de base de données`. La clé de signature correspondante est appliquée automatiquement ; pour un serveur personnalisé, saisissez sa clé manuellement dans `Avancé` → `Signature utilisée pour signer la base de données`.

| Serveur (nom dans l'application) | URL | Clé de signature |
|---|---|---|
| **Serveur Principal** (par défaut, Jdont9) | https://jdont9.github.io/HypatiaDatabases/ | `B93D98077D1C` |
| Serveur Maintain Team (Codeberg) | https://maintainteam.codeberg.page/HypatiaDatabases/ | `5298C0C0C3E73288` |
| Serveur Maintain Team Miroir (GitHub) | https://maintainteam.github.io/HypatiaDatabases/ | `5298C0C0C3E73288` |
| AXP.OS | https://lav.axpos.org/db/ | `14C17E7F99EABF3F` |

Sources : [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) · [MaintainTeam/HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) · [miroir Codeberg](https://codeberg.org/MaintainTeam/HypatiaDatabases)

Dépannage
---------
- **L'application plante et est très instable :**
Vérifiez d'abord si les bases de données étendues sont activées. Elles nécessitent davantage de RAM (8 Go) et peuvent parfois rendre l'application très instable.
- **Impossible de télécharger les bases de données :**
Ouvrez les Paramètres (icône d'engrenage en haut à droite de l'écran principal), puis `Remplacer le serveur de base de données` dans `Réseau`. Cela permet d'utiliser un miroir si le serveur principal est indisponible.
- **Il y a des faux positifs :**
Cela arrive occasionnellement en raison de la nature des filtres de Bloom. Si vous pensez avoir un faux positif, relancez d'abord l'analyse, ce qui le corrige parfois. S'il persiste, envoyez le fichier à [VirusTotal](https://www.virustotal.com/gui/home/upload) : il vous dira s'il s'agit réellement d'un faux positif ou d'un logiciel malveillant.
- **Les bases se rechargent de temps en temps (« Chargement des bases » réapparaît) :**
Les bases sont conservées en mémoire et sont volumineuses. Quand Android manque de mémoire ou restreint l'application en arrière-plan, il peut arrêter son processus ; les bases doivent alors être rechargées au prochain démarrage du scanner temps réel, de l'analyseur de liens, d'une mise à jour automatique ou de l'application. C'est normal et impossible à éviter complètement. Pour réduire ce phénomène, désactivez l'optimisation de la batterie pour l'application (Paramètres Android → Applications → Asclépios AV → Batterie → Sans restriction / Ne pas optimiser), laissez le scanner temps réel actif et évitez les bases étendues sur un appareil avec peu de RAM. Un rechargement a aussi lieu après une vraie mise à jour des bases. Depuis la 4.5.3, un chargement annulé ou en échec ne laisse plus l'application bloquée en état « chargement ».

Informations sur l'APK et sécurité
----------------------------------

Les versions debug, release et nightly sont compilées par GitHub Actions. Vous pouvez comparer la somme de contrôle de l'application avec celle indiquée dans les Release Actions ou dans le fichier checksum.txt des publications.

Les versions de ce fork (Asclépios AV) sont signées avec une clé dont l'empreinte SHA-256 du certificat est :
```
6D:D9:76:DD:3E:77:AF:FE:AB:CF:03:3B:B6:AC:3E:07:B8:53:31:D1:EC:60:1F:F0:27:78:CA:EF:73:EE:C1:B6
```
Vérifiez un APK avec `apksigner verify --print-certs`. Ces versions ne mettent pas à jour l'Hypatia d'origine (identifiant d'application et clé de signature différents).

À titre indicatif, voici l'empreinte SHA de la clé de signature d'Hypatia d'origine, utilisée par les versions officielles de MaintainTeam :
```
1B:00:8D:64:BB:95:AB:47:74:D6:8B:87:F2:2B:8B:E9:A2:72:F4:92:4D:F5:20:29:D7:E6:18:38:35:D9:18:CC
```

Détails techniques
------------------
- Les bases de signatures sont au format de sérialisation d'objet BloomFilter de Guava
- Les bases de signatures ne sont pas retéléchargées si le fichier n'a pas changé sur le serveur (304 Not Modified)
- Une tâche JobScheduler optionnelle (de 6 h à une fois par semaine, une fois par jour par défaut ; Wi-Fi uniquement par défaut, données mobiles en option) vérifie la présence de bases plus récentes et les télécharge
- Les signatures sont stockées dans des BloomFilters pour une recherche en O(k)
- Les hachages MD5, SHA-1 et SHA-256 des fichiers sont calculés en un seul passage
- Le scanner en temps réel est multitâche et utilise la moitié du nombre de cœurs de l'appareil pour analyser plusieurs fichiers de manière asynchrone
- L'analyse en temps réel repose sur un FileObserver récursif
- Les analyses et les téléchargements s'exécutent sur un pool de threads dédié (sans `AsyncTask`, déprécié) ; les journaux et notifications sont toujours émis depuis le thread principal

Autorisations
-------------
- `ACCESS_NETWORK_STATE` : vérifie si un réseau est disponible avant de mettre à jour les bases.
- `FOREGROUND_SERVICE` et `FOREGROUND_SERVICE_SPECIAL_USE` : utilisées pour l'analyse en temps réel.
- `INTERNET` : télécharger et mettre à jour les bases de données, et la recherche NSRL en ligne optionnelle.
- `MANAGE_EXTERNAL_STORAGE` : lire les fichiers malveillants pour les analyser et supprimer les fichiers infectés.
- `WRITE_EXTERNAL_STORAGE` et `READ_EXTERNAL_STORAGE` : analyser et supprimer les fichiers infectés sur les anciennes versions d'Android.
- `QUERY_ALL_PACKAGES` : analyser les applications malveillantes.
- `RECEIVE_BOOT_COMPLETED` : relancer l'application au redémarrage.
- `REQUEST_DELETE_PACKAGES` : désinstaller les applications infectées.
- `POST_NOTIFICATIONS` : afficher les notifications.
- `WAKE_LOCK` : garde le téléphone éveillé pendant l'analyse pour éviter que le processus ne soit tué.
- `ACCESIBILITY_SERVICE` : permet à l'analyseur de liens de lire l'écran et de détecter les domaines malveillants.
- `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` : requise par Android pour la déclaration des récepteurs.

Compilation
-----------
Compiler l'application est similaire à la plupart des applications Android, mais pour synchroniser le projet dans Android Studio, vous devrez peut-être ajouter ce qui suit à [verification-metadata.xml](https://github.com/MaintainTeam/Hypatia/blob/stable/gradle/verification-metadata.xml) :
```xml
      <trusted-artifacts>
         <trust file=".*-javadoc[.]jar" regex="true"/>
         <trust file=".*-sources[.]jar" regex="true"/>
      </trusted-artifacts>
```

Objectifs
---------
- Être rapide
- Ne pas vider la batterie
- Utiliser un minimum d'autorisations
- N'utiliser des bibliothèques que lorsque c'est nécessaire

Crédits
-------
- ClamAV pour les bases de données (GPLv2)
- ESET pour des bases de données supplémentaires (BSD 2-Clause)
- Nex (@botherder) pour des bases de données supplémentaires (CC BY-SA 4.0)
- Amnesty International pour des bases de données supplémentaires (CC BY 2.0)
- Echap pour des bases de données supplémentaires (CC BY 4.0)
- MalwareBazaar pour des bases de données supplémentaires (CC0)
- HashScanner pour l'API de la recherche NSRL en ligne optionnelle
- RecursiveFileObserver.java (GPL-3.0-or-later) : Daniel Gultsch, ownCloud Inc., Bartek Przybylski
- GPGDetachedSignatureVerifier.java (GPL-2.0-or-later) : Federico Fissore, Arduino LLC
- Petra Mirelli pour la bannière / le graphique de présentation de l'application et divers ajustements
- @eloitor : travail sur les traductions
- Icônes : Google/Android/AOSP, licence : Apache 2.0, https://google.github.io/material-design-icons/

Traductions
-----------
- Afrikaans : Oswald van Ginkel
- Arabe : abdelbasset jabrane, ABDO GM
- Chinois (simplifié) : Sdarfeesh, Crit, 大王叫我来巡山
- Chinois (traditionnel) : 張可揚
- Croate : lukapiplica
- Tchèque : Fjuro
- Estonien : Priit Jõerüüt
- Finnois : huuhaa, Ricky Tigg
- Français : cardpuncher, Jean-Luc Tibaux, Petra Mirelli, thraex
- Hébreu : elid34
- Galicien : ghose, josé m
- Allemand : thereisnoanderson, Balthazar1234, Petra Mirelli, Ettore Atalan
- Grec : Dimitris Vagiakakos
- Indonésien : Adrien N
- Italien : Tommaso Fonda, srccrow, Petra Mirelli, Dark Space
- Japonais : honyaku
- Polonais : Marcin Mikołajczak
- Portugais (Brésil) : lucasmz
- Portugais : jontaix, inkhorn, ssantos
- Roumain : Renko
- Russe : yurtpage, q1011, Andrey
- Slovaque : Pa Di
- Espagnol : gallegonovato, Manuel-Senpai, Petra Mirelli
- Turc : cardpuncher
- Ukrainien : Fqwe1

Avis
----
- Divested Computing Group n'est pas affilié à Cisco ou à ESET
- MaintainTeam n'est pas affilié à Cisco ou à ESET
- Hypatia n'est pas sponsorisé ni approuvé par Cisco ou ESET

Soutenir le projet
------------------

L'application est gratuite et le restera. Si elle vous plaît et que vous voulez remercier son auteur, vous pouvez faire un don via [PayPal](https://www.paypal.me/jd02310). C'est entièrement facultatif : un don ne donne droit à aucun support particulier.
