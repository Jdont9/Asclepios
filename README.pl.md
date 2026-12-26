> [!WARNING]
> ### To jest fork [oryginalnej](https://github.com/Divested-Mobile/Hypatia) (porzuconej) aplikacji DivestOS.
> ### To repozytorium ([Jdont9/Asclepios](https://github.com/Jdont9/Asclepios)) to **Asclépios AV**, mój osobisty fork [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), zobacz [Zmiany w tym forku](#zmiany-w-tym-forku-490).

![Baner](./fastlane/metadata/android/en-US/images/featureGraphic.png)

Asclépios AV
============
_Fork [Hypatii](https://github.com/MaintainTeam/Hypatia), pierwotnie stworzonej przez Divested Computing Group._

Przegląd
--------
Asclépios AV to fork Hypatii, pierwszego na świecie skanera złośliwego oprogramowania FOSS dla Androida. Działa w oparciu o bazy sygnatur w stylu ClamAV.

<!-- [<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
     alt="Get it on F-Droid"
     height="80">](https://f-droid.org/packages/us.spotco.malwarescanner/) -->
[<img src="./graphics/translation-status.png"
     alt="Stan tłumaczeń: 323 ciągi, 28 języków, 100% przetłumaczone"
     height="66">](./app/src/main/res)

Inne języki: [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Türkçe](README.tr.md)

Pomoc sztucznej inteligencji
----------------------------

Używam [Claude](https://claude.ai) (asystenta AI firmy Anthropic) do pisania i aktualizowania kodu tego forka oraz do tłumaczenia jego ciągów i plików README. Tak wykonane tłumaczenia mogły nie zostać sprawdzone przez rodzimych użytkowników języka: poprawki są mile widziane.

<a id="changes"></a>
Zmiany w tym forku (4.9.1)
--------------------------
Asclépios AV (identyfikator aplikacji `fr.jd.asclepios`) to [mój osobisty fork](https://github.com/Jdont9/Asclepios) projektu [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), który sam jest forkiem porzuconej aplikacji [Divested-Mobile/Hypatia](https://github.com/Divested-Mobile/Hypatia). Podpisane pliki APK są na [stronie wydań](https://github.com/Jdont9/Asclepios/releases). W porównaniu z oryginalną gałęzią `stable` (3.18):

- **Sprawdzanie linków i ręczna aktualizacja (4.9.1):** udostępnij link do Asclépios lub wybierz *Sprawdź link* w menu ekranu głównego, aby sprawdzić jego domenę w lokalnej bazie (bez uprawnienia ułatwień dostępu, nic nie jest wysyłane). Z wyniku można otworzyć w przeglądarce stronę domeny w VirusTotal. Sprawdzana jest tylko domena; skrócone linki i przekierowania nie są śledzone. Dotknięcie ikony na kafelku ostatniej aktualizacji aktualizuje teraz bazy danych, w sieciach dozwolonych w ustawieniach aktualizacji.
- **Oznaki ukrytego kodu (4.9.1):** pliki APK oraz zainstalowane aplikacje spoza znanych sklepów są sprawdzane pod kątem kodu udającego obraz lub plik danych oraz komponentów zadeklarowanych, lecz nieobecnych w kodzie DEX (możliwy packer). Zwiększają tylko ocenę ryzyka, bo z packerów korzystają też uczciwe aplikacje.
- **Tłumaczenia (wszystkie języki kompletne):** wszystkie ciągi aplikacji są teraz przetłumaczone na wszystkie 27 języków (afrikaans, arabski, bułgarski, chiński uproszczony i tradycyjny, chorwacki, czeski, estoński, fiński, francuski, galicyjski, niemiecki, grecki, hebrajski, indonezyjski, włoski, japoński, polski, portugalski i portugalski brazylijski, rumuński, rosyjski, słowacki, hiszpański, tamilski, turecki, ukraiński), zamiast 80–95 z 323 ciągów w większości z nich. Odznaka tłumaczeń jest teraz generowana z tego repozytorium (`graphics/translation-status.png`), a nie z projektu Weblate oryginalnej Hypatii, a odznakę IzzyOnDroid (oryginalna Hypatia) usunięto. README jest dostępne po francusku, niemiecku, hiszpańsku, włosku, polsku i turecku i jest synchronizowane z niniejszym.
- **Wyszukiwanie NSRL online (4.9.0, opcjonalne, domyślnie wyłączone, bez dodatkowego zużycia baterii):** Ustawienia → Zaawansowane → *Wyszukiwanie NSRL online* pyta API [HashScanner](https://www.hashscanner.com/api), czy świeżo wykryty plik jest skatalogowany w NSRL NIST (ponad 1,5 mld skrótów znanych plików), bez niczego do importowania. Potrzebny jest Twój własny klucz API HashScanner (wystarczy darmowe konto), przechowywany zaszyfrowany w Android Keystore; przycisk *Testuj* go sprawdza. Przez https wysyłany jest tylko SHA-256 pliku, który bazy sygnatur właśnie oznaczyły (nigdy sam plik, a dopóki nic nie zostanie wykryte, nie jest wysyłane nic). Odpowiedzi są zapamiętywane na urządzeniu na potrzeby kolejnych skanów, kod 429 (limit żądań lub miesięczny limit) wstrzymuje zapytania na pewien czas, a ustawienie Tor/Orbot jest respektowane. Dopasowanie **nie** dodaje pliku do białej listy, bo NSRL mówi tylko „skatalogowany”, a nie „bezpieczny”: wykrycie pozostaje na liście i w powiadomieniu, z linią „Znany w NSRL NIST: …”, która pomaga zdecydować. Poprawiono też link do samouczka NSRL w aplikacji, który nie otwierał samouczka.
- **Pliki tymczasowe pobierania (4.8.2):** monitorowanie APK pomija podczas pobierania pliki Androida zaczynające się od `.pending-`, co zapobiega przedwczesnym powiadomieniom o kontroli APK. Plik końcowy nadal może zostać sprawdzony po otrzymaniu zdarzenia pliku; skanowanie antywirusowe w czasie rzeczywistym pozostaje bez zmian. Pliki kończące się na `.part` lub `.crdownload` również nie są traktowane jako instalowalne pliki APK.
- **Poprawka liczby sygnatur (4.8.1):** liczba sygnatur na ekranie głównym była ucinana z prawej strony (brakowało ostatniej cyfry). Tekst automatycznie się teraz zmniejsza, aby zmieścić się w kafelku. Zaktualizowano zależności (Android Gradle Plugin 9.5.3, Kotlin coroutines 1.11.0, Guava 33.8.0, BouncyCastle 1.87, commons-io 2.22.0).
- **Audyt urządzenia i utwardzenie (4.8.0, bez dodatkowego zużycia baterii):**
  - *Kontrola konfiguracji urządzenia* (Ustawienia → Ochrona, domyślnie włączona, można wyłączyć): na końcu pełnego skanowania zgłasza brak blokady ekranu, debugowanie USB lub bezprzewodowe, opcje programisty, niezaszyfrowaną pamięć, poprawkę zabezpieczeń starszą niż 6 miesięcy i wyłączony prywatny DNS, każde z przyciskiem prowadzącym do odpowiedniego ustawienia systemu. To, co zignorowano, pozostaje zignorowane.
  - *Aktywne usługi wrażliwe* (Ustawienia → Ochrona): wymienia aplikacje zewnętrzne, które faktycznie mają włączoną usługę ułatwień dostępu, dostęp do powiadomień, administratora urządzenia, włączoną klawiaturę, uprawnienie do wyświetlania nad innymi aplikacjami lub „Instalowanie nieznanych aplikacji”. Analiza ryzyka aplikacji uwzględnia je teraz również (zadeklarowane **i** włączone), co wykrywa prawdziwe trojany bankowe, nie oznaczając każdej aplikacji, która jedynie deklaruje uprawnienie.
  - *Nadzór aktualizacji* (część analizy ryzyka aplikacji): przechowuje małą lokalną migawkę tego, co deklaruje każda zainstalowana aplikacja, i ostrzega, gdy aktualizacja daje aplikacji usługę ułatwień dostępu, administratora urządzenia, dostęp do powiadomień albo uprawnienia SMS, nakładki lub instalacji, których wcześniej nie miała. Za pierwszym razem tworzy tylko punkt odniesienia.
  - *Nowe kryteria ryzyka*: kompilacja z możliwością debugowania, zbudowana dla Androida starszego niż 8.0, jawnie dozwolony niezaszyfrowany ruch sieciowy.
  - *Utwardzona aplikacja*: brak kopii zapasowej i przenoszenia jej danych między urządzeniami (`allowBackup` wyłączone, reguły wyodrębniania danych), tylko https (http:// jest akceptowane wyłącznie dla serwerów baz `.onion`), zrzuty ekranu i podgląd w ostatnich aplikacjach zablokowane (można wyłączyć w Zaawansowanych), a dotknięcia są odrzucane, gdy inna aplikacja rysuje nad listą zagrożeń lub jej oknami dialogowymi (anty-tapjacking).
  - *Ochrona baz danych przed cofnięciem*: serwer publikuje teraz podpisany manifest (`hypatia-manifest.txt`, a dla bazy rozszerzonej `hypatia-extended-manifest.txt`) z numerem sekwencyjnym i SHA-256 każdego pliku. Aplikacja odrzuca starszy manifest oraz każdy niezgodny plik bazy, więc nie da się ponownie podsunąć starego, lecz prawidłowo podpisanego zestawu. Gdy serwer opublikował manifest, brak lub nieprawidłowy manifest nie jest już akceptowany; serwery, które nigdy go nie miały (serwery niestandardowe), nadal działają.
- **Domeny phishingowe (4.7.1):** baza złośliwych domen zawiera teraz także aktywne domeny phishingowe z [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database), z tym samym filtrowaniem listą dozwolonych co pozostałe źródła dodatkowe. Nie ma nic do ustawiania: skaner linków i skanowanie URL w plikach używają ich, gdy tylko bazy zostaną zaktualizowane. Sama aplikacja w tej wersji się nie zmienia; przechodzi tylko na 4.7.1, aby pasować do baz.
- **Wykrywanie stalkerware (4.7.0, domyślnie włączone):** porównuje nazwę pakietu i certyfikat podpisu zainstalowanych aplikacji (oraz plików APK) z listą podpisaną GPG, `hypatia-stalkerware-bloom.bin`, tworzoną przez [HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) na podstawie [Stalkerware Indicators](https://github.com/AssoEchap/stalkerware-indicators) stowarzyszenia Echap. Decydujący jest certyfikat; sama nazwa pakietu jest ignorowana dla aplikacji systemowych. Zaktualizuj bazy raz, aby pobrać listę. Przed odinstalowaniem aplikacja ostrzega, że osoba, która zainstalowała stalkerware, może zauważyć jego zniknięcie, i odsyła do stopstalkerware.org.
- **Analiza ryzyka aplikacji (4.7.0, domyślnie włączona, heurystyczna):** wynik obliczany na podstawie tego, co deklaruje manifest (usługa ułatwień dostępu, administrator urządzenia, dostęp do powiadomień, SMS, nakładka, instalowanie aplikacji, mikrofon, rejestr połączeń, kontakty, lokalizacja w tle, dostęp do wszystkich plików), braku ikony w menu aplikacji, nieznanego źródła instalacji oraz sygnatariusza innego niż w zainstalowanej aplikacji o tej samej nazwie. Alarm powodują tylko kombinacje (profile trojana bankowego, oprogramowania szpiegującego i zdalnego sterowania), a każdy powód jest podany w szczegółach zagrożenia. Dane pochodzą z PackageManagera, parsera używanego przez samego Androida, więc zaciemniony manifest niczego nie ukryje. Działa przy instalacji i aktualizacji oraz na liście aplikacji podczas ręcznego pełnego skanowania.
- **Nadzór pobranych APK (4.7.0, domyślnie włączony):** plik `.apk`, który trafia do pamięci (poza prywatnymi folderami `Android/`), zwykle pobranie z przeglądarki, jest analizowany przed instalacją. Powiadomienie informuje, czy jest niebezpieczny, czy to po prostu aplikacja do zainstalowania. Pakiety `.apks`, `.xapk` i `.apkm` są zgłaszane, ale nie analizowane. Wymaga skanera w czasie rzeczywistym.
- **Linki (4.7.0):** skaner linków (ułatwienia dostępu) i skanowanie URL w plikach używają teraz tych samych reguł: sprawdzana jest domena i jej domeny nadrzędne (`a.b.evil.co.uk` pasuje do `evil.co.uk`), a wyszukiwane są zarówno zapisy Unicode, jak i punycode (`xn--`). Domena mieszająca podobnie wyglądające litery z kilku alfabetów (na przykład cyrylickie „а” w łacińskiej nazwie) jest zgłaszana jako zwodnicza, nawet jeśli żadna lista jej nie zna. Tekst ekranu jest teraz zamieniany na małe litery ze stałymi ustawieniami regionalnymi: w tureckich ustawieniach „I” zamieniało się w „ı” i pomijano domeny ASCII.
- **Skanowanie folderu lub pliku (4.6.1):** menu ekranu głównego ma dwie nowe pozycje, „Skanuj folder…” i „Skanuj plik…”. Otwierają systemowy wybieracz i skanują tylko wybrany element, bez opcji skanowania z ustawień. Foldery muszą znajdować się w pamięci wewnętrznej lub na karcie SD; plik bez prawdziwej ścieżki (dostawca w chmurze) jest skanowany z tymczasowej kopii, która potem jest usuwana.
- **Godzina automatycznej aktualizacji (4.6.1):** w Ustawienia → Aktualizacje → Opcje automatycznej aktualizacji nowe ustawienie „Godzina aktualizacji” określa porę dnia kontroli (dla aktualizacji codziennych, co 2 dni i cotygodniowych; „Dowolna” zachowuje działanie zarządzane przez system). Zadanie czeka na dozwoloną sieć i jest planowane ponownie po każdym uruchomieniu; Android może uruchomić je nieco później (bateria, Doze). Zadanie sprawdza też przy starcie wybraną politykę sieci, więc zadanie uruchomione przez swój termin nie pobiera już przez dane komórkowe ani roaming przy „Tylko Wi-Fi”. Przypominamy: aby pobierać w roamingu, wybierz „Dowolna sieć, także w roamingu”, a jeśli Oszczędzanie danych jest włączone, zezwól aplikacji w „Dane bez ograniczeń”.
- **Poprawka udostępniania i wiele plików (4.6.1):** udostępnienie pliku tylko otwierało aplikację bez skanowania. Skanowanie jest teraz uruchamiane z ekranu głównego (postęp i wynik tam) i czeka na bazę sygnatur, jeśli po zimnym starcie wciąż się wczytuje. Udostępnianie przyjmuje też wiele plików naraz (wcześniej tylko jeden): Udostępnij → Asclépios AV. Udostępnione pliki są skanowane z kopii tymczasowych, które po skanowaniu są wszystkie usuwane (wcześniej tylko pierwsza).
- **Wczytywanie bazy danych (4.5.3):** stan „Wczytywanie” jest zawsze zwalniany, gdy wczytywanie zostanie anulowane lub się nie powiedzie, a baza wczytana tylko częściowo nie liczy się już jako wczytana (zostanie wczytana ponownie).
- **Powiadomienie (4.5.2):** stałe powiadomienie otwiera aplikację po dotknięciu i znów pokazuje liczbę sygnatur (oraz zeskanowanych plików), niezależnie od tego, czy działa skaner linków, czy skaner w czasie rzeczywistym.
- **Przewijanie dziennika (4.5.1):** dziennik znów można przewijać w górę na ekranie głównym.
- **Skanowanie złośliwych adresów URL w plikach (4.5.0, opcjonalne):** wyszukuje adresy internetowe w plikach APK (kod DEX i zasoby tekstowe) oraz w plikach tekstopodobnych i sprawdza ich host w bazie złośliwych domen. Trafienie pojawia się wśród aktywnych zagrożeń. Wymaga skanera linków (pobiera bazę domen). Binarny manifest i zasoby APK nie są odczytywane.
- **Lista zaufanych plików (4.5.0):** „Zawsze ignoruj” przy zagrożeniu dodaje SHA-256 pliku do białej listy, której pliki nie są już zgłaszane. Listę można zaimportować z pliku tekstowego z jednym SHA-256 w wierszu, przeglądać i czyścić w Ustawienia → Zaawansowane. Internetowa biała lista znanych, bezpiecznych plików (`hypatia-whitelist-sha256-bloom.bin`, ten sam podpisany format Blooma co pozostałe bazy) jest pobierana i wczytywana razem z bazami sygnatur; można ją wyłączyć w Ustawienia → Aktualizacje.
- **Import NSRL (4.5.0, opcjonalny, ręczny):** Ustawienia → Zaawansowane → Lista NSRL importuje SHA-256 znanych plików APK Androida, przygotowane z NSRL organizacji NIST, aby nigdy nie były zgłaszane. Zobacz [samouczek](#nsrl).
- **Aktywne zagrożenia (4.5.0):** nowy wiersz „Aktywne zagrożenia” na ekranie głównym otwiera listę wciąż aktywnych zagrożeń. Każde zagrożenie pokazuje, dlaczego zostało oznaczone (trafienie w bazie sygnatur i typ skrótu, plik, SHA-256, data), z zapytaniem do VirusTotal oraz akcjami Usuń / Odinstaluj i Ignoruj. Zagrożenia pozostają na liście, dopóki plik nie zostanie usunięty, aplikacja odinstalowana lub zagrożenie zignorowane.
- **Pliki-przynęty ransomware (4.5.0, opcjonalne):** pliki-przynęty w Download, Documents, Pictures i DCIM. Jeśli aplikacja zmodyfikuje, przemianuje lub usunie jeden z nich, dostajesz alarm, a przynęta zostaje przywrócona. Działa tylko, gdy skaner w czasie rzeczywistym jest uruchomiony; ransomware atakujące tylko wybrane rozszerzenia może zignorować przynętę `.txt`.
- **Wykrywanie masowej zmiany nazw (4.5.0, opcjonalne):** ostrzega, gdy do nazw co najmniej 15 plików w ciągu 10 sekund zostaje dodany przyrostek, co jest cechą ransomware szyfrującego pliki w miejscu. Wymaga skanera w czasie rzeczywistym.
- **Nowy wygląd (4.4.0):** czerwony motyw (jasny i ciemny), karta stanu z kafelkami sygnatur i ostatniej aktualizacji, duży przycisk Rozpocznij / Zatrzymaj skanowanie oraz odznaka pokazująca, czy ochrona w czasie rzeczywistym jest aktywna. Dziennik jest ukryty, dopóki nie dotkniesz „Pokaż dziennik”.
- **Strona ustawień (4.4.0):** ekran ustawień podzielony na kategorie (Sieć, Aktualizacje, Ochrona, Skanowanie, Zaawansowane), otwierany ikoną koła zębatego, zastępuje menu rozwijane. Opcje skanowania (aplikacje, pamięć zewnętrzna, pamięć wymienna, głębokie skanowanie, /system) są teraz zapamiętywane między uruchomieniami.
- **Ostatnie skanowanie (4.4.0):** nowa karta na ekranie głównym pokazuje datę ostatniego ukończonego skanowania, jego wynik (wykryte zagrożenia lub brak) i liczbę sprawdzonych plików.
- **Opcje automatycznej aktualizacji (4.4.0):** wybierz częstotliwość (co 6 h, 12 h, raz dziennie, co 2 dni, raz w tygodniu) i dozwoloną sieć (tylko Wi-Fi, Wi-Fi + dane komórkowe bez roamingu lub dowolna sieć z roamingiem). Domyślnie nadal raz dziennie przez Wi-Fi. Włączenie automatycznych aktualizacji planuje teraz od razu pierwszą kontrolę.
- **Animacja skanowania (4.4.1):** tarcza Asclépios obraca się podczas skanowania (lekka animacja klatkowa około 90 KB).
- **Ekran główny (4.4.1):** wersja aplikacji jest pod nazwą, kafelek ostatniej aktualizacji pokazuje także godzinę, karta główna wykorzystuje więcej wysokości ekranu, a dziennik używa tej samej czcionki co reszta aplikacji.
- **Data bazy danych (4.3.1):** ekran główny pokazuje datę i godzinę ostatniej aktualizacji baz pod liczbą sygnatur.
- **Ręczne sprawdzanie aktualizacji (4.3.1):** nowa pozycja „Sprawdź aktualizację aplikacji” (Ustawienia → Zaawansowane) pyta, tylko po dotknięciu (nigdy automatycznie), o najnowsze wydanie tego repozytorium na GitHubie i proponuje otwarcie strony wydania.
- **Serwery baz danych (4.3.1):** domyślnym serwerem jest teraz [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) (klucz podpisu `B93D98077D1C`), serwery Maintain Team (Codeberg i lustro GitHub) pozostają dostępne, a README wymienia każdy serwer z jego kluczem podpisu.
- **Zmiana nazwy i tożsamości:** aplikacja nazywa się teraz **Asclépios AV** z identyfikatorem aplikacji `fr.jd.asclepios`, więc można ją zainstalować obok oryginalnej Hypatii bez współdzielenia jej ustawień. Ma nową ikonę, każde widoczne w aplikacji „Hypatia” zostało przemianowane, licencja wyświetlana w aplikacji została poprawiona na AGPL-3.0 (jak w `LICENSE`) i dodano wiersz copyleft dla tego forka. Oryginalne atrybucje i podziękowania zostały zachowane.

- **Modernizacja:** usunięto przestarzały `AsyncTask` (skanowania i pobieranie baz działają teraz w dedykowanej puli wątków, a dzienniki i powiadomienia są zawsze wysyłane z głównego wątku); wyjątek podczas skanowania jest teraz rejestrowany zamiast powodować awarię aplikacji.
- **Docelowy Android 16:** `targetSdk` podniesiono z 34 do 36, z obsługą marginesów okna edge-to-edge, usunięciem nadpisania `onBackPressed()` (Predictive Back) i deklaracją `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` w obu usługach pierwszoplanowych.
- **Obracanie / duże ekrany:** usunięto blokadę w pionie, a zmiany konfiguracji (obrót, zmiana rozmiaru, składanie) nie tworzą już od nowa głównej aktywności, więc dziennik jest zachowany.
- **Tłumaczenia:** pełne tłumaczenie francuskie (brakowało zastrzeżenia, nazw serwerów baz, skanera linków i tekstów powiadomień), teksty powiadomień (`Domain:` / `File:`) i nazwy usług przeniesione do tłumaczalnych zasobów oraz włączone aktualizacje Weblate z oryginalnego PR #98 (bg, de, et, fi, pl, ro, ru).
- **Skaner linków:** baza domen jest teraz wczytywana automatycznie (po weryfikacji podpisu GPG), gdy skaner linków jej potrzebuje, zamiast zależeć od skanera w czasie rzeczywistym lub ręcznego skanowania (na podstawie oryginalnego PR #94).
- **Dostępność baz po zimnym starcie:** aplikacja przywraca teraz przy starcie listę baz, więc skanowania ręczne i skaner linków nie zgłaszają już „brak bazy”, gdy pliki są już na urządzeniu (na podstawie poprawki z oryginalnego PR #101).
- **Skanowanie root:** nowa opcja „Głębokie skanowanie (root)” (Ustawienia → Skanowanie) oblicza skróty /system, /vendor, /product, /data (w tym prywatnych danych innych aplikacji) i innych partycji systemowych przez powłokę root (`su`), za pomocą własnych `md5sum`, `sha1sum` i `sha256sum` urządzenia. Ponieważ od Androida 11 aplikacje widzą w `/data/data` tylko własne dane, powłoka jest uruchamiana z `su --mount-master` (globalna przestrzeń nazw montowania, jak w SD Maid), z awaryjnym użyciem zwykłego `su` i ostrzeżeniem. Nic nie jest instalowane ani nie dodaje się żadnej zależności. Opcje System / Aplikacje / pamięć wewnętrzna nadal działają samodzielnie (bez root lub gdy odmówiono); gdy skanowanie root się powiedzie, są pomijane, bo już je obejmuje. Trafienia są zgłaszane zwykłymi powiadomieniami, ale usunięcie z powiadomienia pliku w chronionym miejscu nie jest możliwe bez root.
- **Nowe i zaktualizowane aplikacje:** gdy skaner w czasie rzeczywistym działa, pliki APK instalowanych lub aktualizowanych aplikacji są skanowane automatycznie.
- **Kontrole poprawności baz danych:** puste lub obcięte pobrania są odrzucane (zachowywany jest poprzedni działający plik), puste bazy są odrzucane przy wczytywaniu, a ostrzeżenie pojawia się, gdy brakuje wbudowanych sygnatur testowych.
- **Proces wydań:** wypchnięcie tagu `v*` (na przykład `v4.5.1`) automatycznie buduje, podpisuje i publikuje wydanie GitHub z tego repozytorium zamiast z repozytorium MaintainTeam.
- **Dokumentacja:** francuskie README zostało przepisane, aby odpowiadało angielskiemu.

Nie przeniesiono z oryginału: przeprojektowania interfejsu z PR #101 (karta postępu skanowania i lista zagrożeń), które opiekunowie poprosili o zgłoszenie osobno.

<a id="nsrl"></a>
Import białej listy NSRL (opcjonalnie)
--------------------------------------

[NSRL](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl) (National Software Reference Library organizacji NIST) zawiera skróty ogromnej liczby znanych plików oprogramowania, w tym aplikacji na Androida. Zaimportowanie skrótów znanych **plików APK** sprawia, że nigdy nie są zgłaszane. Jest to całkowicie opcjonalne i ręczne, ponieważ zbiór danych jest zbyt duży, by go dołączyć lub odczytać na telefonie: mały plik tekstowy przygotowujesz na komputerze, a potem go importujesz.

„Znany” w NSRL oznacza skatalogowany, a nie gwarantowanie bezpieczny, a plik zaufany ma pierwszeństwo przed trafieniem sygnatury. Importuj ją tylko, jeśli to akceptujesz.

1. **Pobierz** zestaw *android* (lub *android minimal*, mniejszy) ze strony [Current RDS Hash Sets](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds) i rozpakuj go na komputerze. To baza SQLite, która po rozpakowaniu może mieć **dziesiątki gigabajtów**. Przeczytaj `README` zestawu i [dokumentację RDSv3](https://s3.amazonaws.com/rds.nsrl.nist.gov/RDS/RDSv3_Docs/RDSv3.pdf).
2. **Zainstaluj** narzędzie wiersza poleceń [`sqlite3`](https://www.sqlite.org/download.html) i sprawdź tabelę: `sqlite3 -readonly RDS_android.db ".schema FILE"` powinno pokazać kolumny `sha256` i `file_name`.
3. **Wyeksportuj** SHA-256 tylko plików APK (aplikacja liczy skróty całych plików, więc przydatne są tylko wpisy będące APK). W dużej bazie może to chwilę potrwać:

   ```
   sqlite3 -readonly RDS_android.db "SELECT DISTINCT lower(sha256) FROM FILE WHERE lower(file_name) LIKE '%.apk';" > nsrl-apk.sha256
   ```

4. **Sprawdź** wynik: jeden 64-znakowy skrót w wierszu. Aplikacja zachowuje co najwyżej **3 000 000** odcisków (po 8 bajtów pamięci każdy).
5. **Skopiuj** `nsrl-apk.sha256` na telefon. W aplikacji otwórz **Ustawienia → Zaawansowane → Lista NSRL (import ręczny) → Importuj…** i wybierz plik. Nowy import zastępuje poprzedni, a **Usuń** go kasuje.

Działa każdy plik tekstowy z 64-znakowymi szesnastkowymi skrótami (zwykłe listy, CSV, eksporty w cudzysłowach). Dla własnej listy użyj zamiast tego **Ustawienia → Zaawansowane → Zaufane pliki → Importuj…**.

**Wyszukiwanie online zamiast importu (4.9.0).** Jeśli wolisz nie przygotowywać pliku, użyj zamiast tego **Ustawienia → Zaawansowane → Wyszukiwanie NSRL online**: wpisz klucz API [HashScanner](https://www.hashscanner.com/register) (darmowe konto), dotknij **Testuj**, przeczytaj informację o prywatności i włącz opcję. Gdy plik zostanie wykryty, jego SHA-256 (nigdy sam plik) jest wysyłany przez https do `api.hashscanner.com`, który widzi Twój adres IP i klucz; poza tym nic nie jest wysyłane. Każdy plan ma własne limity (zobacz [ich cennik](https://www.hashscanner.com/pricing)); ponieważ sprawdzane są tylko wykrycia, a odpowiedzi są zapamiętywane, liczba żądań pozostaje niewielka. W przeciwieństwie do importu ręcznego dopasowanie nie ukrywa wykrycia, tylko dodaje do niego adnotację.

Funkcje
-------
- Niemal zerowy wpływ na baterię: nigdy nie zauważysz żadnego wpływu na baterię
- Niezwykle szybka: skanuje małe pliki (1 MB) w <20 ms, a nawet duże pliki (40 MB) w 1000 ms.
- Oszczędna pamięciowo: przy włączonych domyślnych bazach zużywa mniej niż 120 MB.
- Zwykłe skanowanie: pozwala wybrać /system, pamięć wewnętrzną, pamięć zewnętrzną i zainstalowane aplikacje
- Skaner w czasie rzeczywistym: wykrywa złośliwe oprogramowanie na bieżąco przy zapisie/zmianie nazwy w pamięci wewnętrznej i skanuje aplikacje podczas instalacji lub aktualizacji
- Domyślnie całkowicie offline: internet służy tylko do pobierania baz sygnatur, pliki nigdy nie opuszczają urządzenia (opcjonalne, domyślnie wyłączone wyszukiwanie NSRL online wysyła tylko SHA-256 świeżo wykrytego pliku, nigdy sam plik)
- Opcjonalne automatyczne aktualizacje baz danych: konfigurowalna częstotliwość (od 6 h do raz w tygodniu) i sieć (domyślnie tylko Wi-Fi, dane komórkowe opcjonalnie), pobiera tylko, jeśli serwer ma nowszy plik (HTTP 304)
- Trwałość: automatycznie uruchamia się ponownie po starcie/aktualizacji systemu
- Minimalne zależności: aplikacja używa bibliotek tylko wtedy, gdy to konieczne
- Bazy sygnatur można włączać/wyłączać według życzenia użytkownika


Serwery baz danych i klucze podpisu
-----------------------------------
Domyślnie Asclépios AV pobiera swoje bazy z [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases). Aby przełączyć się na inny serwer, otwórz Ustawienia (ikona koła zębatego w prawym górnym rogu ekranu głównego), a potem `Sieć` → `Zastąp serwer baz danych`. Odpowiedni klucz podpisu jest stosowany automatycznie; serwer niestandardowy wymaga ręcznego wpisania klucza w `Zaawansowane` → `Klucz podpisu bazy danych`.

| Serwer (nazwa w aplikacji) | URL | Klucz podpisu |
|---|---|---|
| **Serwer główny** (domyślny, Jdont9) | https://jdont9.github.io/HypatiaDatabases/ | `B93D98077D1C` |
| Serwer Maintain Team (Codeberg) | https://maintainteam.codeberg.page/HypatiaDatabases/ | `5298C0C0C3E73288` |
| Serwer lustrzany Maintain Team (GitHub) | https://maintainteam.github.io/HypatiaDatabases/ | `5298C0C0C3E73288` |
| AXP.OS | https://lav.axpos.org/db/ | `14C17E7F99EABF3F` |

Źródła: [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) · [MaintainTeam/HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) · [Lustro Codeberg](https://codeberg.org/MaintainTeam/HypatiaDatabases)

Rozwiązywanie problemów
-----------------------
- **Aplikacja się zawiesza i bardzo się psuje:**
Najpierw sprawdź, czy masz włączone rozszerzone bazy danych. Rozszerzone bazy wymagają więcej pamięci RAM (8 GB) i czasami mogą sprawiać, że aplikacja działa bardzo źle.
- **Nie można pobrać baz danych:**
W takim przypadku spróbuj otworzyć Ustawienia (ikona koła zębatego w prawym górnym rogu ekranu głównego) i dotknąć `Zastąp serwer baz danych` w `Sieć`. Używa to bazy lustrzanej na wypadek, gdyby główna nie działała.
- **Pojawiają się fałszywe alarmy:**
Zdarza się to czasami z powodu natury filtrów Blooma. Jeśli sądzisz, że to fałszywy alarm, najpierw zeskanuj ponownie. Czasem to go usuwa. A jeśli nadal pojawia się fałszywy alarm, wyślij plik do [VirusTotal](https://www.virustotal.com/gui/home/upload), który powie, czy naprawdę to fałszywy alarm, czy raczej złośliwe oprogramowanie.
- **Bazy danych co jakiś czas wczytują się ponownie (znów pojawia się „Wczytywanie baz danych”):**
Bazy danych są przechowywane w pamięci i są duże. Gdy Androidowi brakuje pamięci lub ogranicza aplikację w tle, może zatrzymać proces aplikacji, a bazy muszą zostać wczytane ponownie przy następnym uruchomieniu skanera w czasie rzeczywistym, skanera linków, automatycznej aktualizacji lub samej aplikacji. To normalne i nie da się tego całkowicie uniknąć. Aby to ograniczyć, wyłącz optymalizację baterii dla aplikacji (Ustawienia Androida → Aplikacje → Asclépios AV → Bateria → Bez ograniczeń / Nie optymalizuj), pozostaw włączony skaner w czasie rzeczywistym i unikaj rozszerzonych baz na urządzeniach z małą ilością RAM. Ponowne wczytanie następuje także po prawdziwej aktualizacji baz. Od wersji 4.5.3 aplikacja nie zostaje już w stanie „Wczytywanie” po anulowanym lub nieudanym wczytaniu.

Informacje o APK i bezpieczeństwo
---------------------------------

Wersje debug, release i nightly są budowane przez GitHub Actions. Możesz sprawdzić informację o sumie kontrolnej w Release Actions lub plik checksum.txt w wydaniach, aby porównać go z sumą aplikacji.

Wydania tego forka (Asclépios AV) są podpisane kluczem, którego odcisk certyfikatu SHA-256 to:
```
6D:D9:76:DD:3E:77:AF:FE:AB:CF:03:3B:B6:AC:3E:07:B8:53:31:D1:EC:60:1F:F0:27:78:CA:EF:73:EE:C1:B6
```
Sprawdź plik APK za pomocą `apksigner verify --print-certs`. Te wydania nie aktualizują oryginalnej Hypatii (inny identyfikator aplikacji i klucz podpisu).

Dla porównania, to odcisk SHA klucza podpisu oryginalnej Hypatii, używanego przez oficjalne wydania MaintainTeam:
```
1B:00:8D:64:BB:95:AB:47:74:D6:8B:87:F2:2B:8B:E9:A2:72:F4:92:4D:F5:20:29:D7:E6:18:38:35:D9:18:CC
```

Szczegóły techniczne
--------------------
- Bazy sygnatur mają format serializowanego obiektu BloomFilter z Guavy
- Bazy sygnatur nie są pobierane ponownie, jeśli plik na serwerze się nie zmienił (304 not modified)
- Opcjonalne zadanie JobScheduler (co 6 h do raz w tygodniu, domyślnie raz dziennie; domyślnie tylko Wi-Fi, dane komórkowe opcjonalnie) sprawdza, czy są nowsze bazy, i pobiera je, gdy są dostępne
- Sygnatury są przechowywane w filtrach Blooma, co daje wyszukiwanie w O(k)
- Dla plików skróty MD5/SHA-1/SHA-256 są obliczane w jednym przebiegu
- Skaner w czasie rzeczywistym jest wielowątkowy i używa połowy liczby rdzeni urządzenia do asynchronicznego skanowania wielu plików
- Skanowanie w czasie rzeczywistym oparte na rekurencyjnym FileObserver
- Skanowania i pobierania działają w dedykowanej puli wątków (bez przestarzałego `AsyncTask`); dzienniki i powiadomienia są zawsze wysyłane z głównego wątku

Uprawnienia
-----------
- `ACCESS_NETWORK_STATE`: sprawdza, czy sieć jest dostępna przed aktualizacją baz danych.
- `FOREGROUND_SERVICE` i `FOREGROUND_SERVICE_SPECIAL_USE`: używane do skanowania w czasie rzeczywistym.
- `INTERNET`: pobieranie i aktualizacja baz danych oraz opcjonalne wyszukiwanie NSRL online.
- `MANAGE_EXTERNAL_STORAGE`: używane do odczytu złośliwych plików podczas skanowania i do usuwania zainfekowanych plików.
- `WRITE_EXTERNAL_STORAGE` i `READ_EXTERNAL_STORAGE`: używane do skanowania i usuwania zainfekowanych plików w starszych wersjach Androida.
- `QUERY_ALL_PACKAGES`: używane do skanowania złośliwych aplikacji.
- `RECEIVE_BOOT_COMPLETED`: uruchamia aplikację ponownie po restarcie.
- `REQUEST_DELETE_PACKAGES`: używane do usuwania zainfekowanych aplikacji.
- `POST_NOTIFICATIONS`: powiadomienia.
- `WAKE_LOCK`: utrzymuje telefon w stanie aktywnym podczas skanowania, aby proces nie został zakończony.
- `ACCESIBILITY_SERVICE`: pozwala skanerowi linków czytać ekran i sprawdzać złośliwe domeny.
- `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`: wymagane w deklaracjach receiverów w Androidzie.

Budowanie
---------
Budowanie aplikacji jest podobne jak w większości aplikacji na Androida, ale jeśli chcesz zsynchronizować aplikację w Android Studio, może być konieczne dodanie poniższego do [metadata-verification.xml](https://github.com/MaintainTeam/Hypatia/blob/stable/gradle/verification-metadata.xml):
```xml
      <trusted-artifacts>
         <trust file=".*-javadoc[.]jar" regex="true"/>
         <trust file=".*-sources[.]jar" regex="true"/>
      </trusted-artifacts>
```

Cele
----
- Być szybką
- Nie zjadać baterii
- Używać minimalnych uprawnień
- Używać bibliotek tylko wtedy, gdy to konieczne

Podziękowania
-------------
- ClamAV za bazy danych (GPLv2)
- ESET za dodatkowe bazy danych (BSD 2-Clause)
- Nex (@botherder) za dodatkowe bazy danych (CC BY-SA 4.0)
- Amnesty International za dodatkowe bazy danych (CC BY 2.0)
- Echap za dodatkowe bazy danych (CC BY 4.0)
- MalwareBazaar za dodatkowe bazy danych (CC0)
- HashScanner za API opcjonalnego wyszukiwania NSRL online
- RecursiveFileObserver.java (GPL-3.0-or-later): Daniel Gultsch, ownCloud Inc., Bartek Przybylski
- GPGDetachedSignatureVerifier.java (GPL-2.0-or-later): Federico Fissore, Arduino LLC
- Petra Mirelli za baner aplikacji/grafikę funkcji i różne poprawki.
- @eloitor: praca nad tłumaczeniami
- Ikony: Google/Android/AOSP, licencja: Apache 2.0, https://google.github.io/material-design-icons/

Tłumaczenia
-----------
- Afrikaans: Oswald van Ginkel
- Arabski: abdelbasset jabrane, ABDO GM
- Chiński (uproszczony): Sdarfeesh, Crit, 大王叫我来巡山
- Chiński (pismo han tradycyjne): 張可揚
- Chorwacki: lukapiplica
- Czeski: Fjuro
- Estoński: Priit Jõerüüt
- Fiński: huuhaa, Ricky Tigg
- Francuski: cardpuncher, Jean-Luc Tibaux, Petra Mirelli, thraex
- Hebrajski: elid34
- Galicyjski: ghose, josé m
- Niemiecki: thereisnoanderson, Balthazar1234, Petra Mirelli, Ettore Atalan
- Grecki: Dimitris Vagiakakos
- Indonezyjski: Adrien N
- Włoski: Tommaso Fonda, srccrow, Petra Mirelli, Dark Space
- Japoński: honyaku
- Polski: Marcin Mikołajczak
- Portugalski (Brazylia): lucasmz
- Portugalski: jontaix, inkhorn, ssantos
- Rumuński: Renko
- Rosyjski: yurtpage, q1011, Andrey
- Słowacki: Pa Di
- Hiszpański: gallegonovato, Manuel-Senpai, Petra Mirelli
- Turecki: cardpuncher
- Ukraiński: Fqwe1

Pełne tłumaczenie ciągów dodanych w tym forku (oraz języków bułgarskiego i tamilskiego) wykonano przy pomocy Claude i może ono zawierać błędy: poprawki są mile widziane.

Informacje prawne
-----------------
- Divested Computing Group nie jest powiązana z Cisco ani ESET
- MaintainTeam nie jest powiązany z Cisco ani ESET
- Hypatia nie jest sponsorowana ani popierana przez Cisco ani ESET

Wesprzyj projekt
----------------

Aplikacja jest darmowa i taka pozostanie. Jeśli ci się podoba i chcesz podziękować jej autorowi, możesz przekazać darowiznę przez [PayPal](https://www.paypal.me/jd02310). Jest to całkowicie dobrowolne: darowizna nie daje prawa do żadnego szczególnego wsparcia.
