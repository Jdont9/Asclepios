> [!WARNING]
> ### Bu, DivestOS'un [özgün](https://github.com/Divested-Mobile/Hypatia) (terk edilmiş) uygulamasının bir çatalıdır (fork).
> ### Bu depo ([Jdont9/Asclepios](https://github.com/Jdont9/Asclepios)), [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia) projesinin kişisel çatalım olan **Asclépios AV**'dir, bkz. [Bu çataldaki değişiklikler](#bu-%C3%A7ataldaki-de%C4%9Fi%C5%9Fiklikler-490).

![Afiş](./fastlane/metadata/android/en-US/images/featureGraphic.png)

Asclépios AV
============
_Başlangıçta Divested Computing Group tarafından oluşturulan [Hypatia](https://github.com/MaintainTeam/Hypatia)'nın bir çatalı._

Genel bakış
-----------
Asclépios AV, Android için dünyanın ilk FOSS kötücül yazılım tarayıcısı olan Hypatia'nın bir çatalıdır. ClamAV tarzı imza veri tabanlarıyla çalışır.

<!-- [<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
     alt="Get it on F-Droid"
     height="80">](https://f-droid.org/packages/us.spotco.malwarescanner/) -->
[<img src="./graphics/translation-status.png"
     alt="Çeviri durumu: 323 dize, 28 dil, %100 çevrildi"
     height="66">](./app/src/main/res)

Diğer diller: [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Polski](README.pl.md)

Yapay zekâ desteği
------------------

Bu çatalın kodunu yazmak ve güncellemek, ayrıca dizelerini ve README dosyalarını çevirmek için [Claude](https://claude.ai) (Anthropic'in yapay zekâ asistanı) kullanıyorum. Bu şekilde yapılan çeviriler ana dili konuşanlarca gözden geçirilmemiş olabilir: düzeltmeler memnuniyetle karşılanır.

<a id="changes"></a>
Bu çataldaki değişiklikler (4.9.1)
----------------------------------
Asclépios AV (uygulama kimliği `fr.jd.asclepios`), kendisi de terk edilmiş [Divested-Mobile/Hypatia](https://github.com/Divested-Mobile/Hypatia) uygulamasının çatalı olan [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia) projesinin [kişisel çatalım](https://github.com/Jdont9/Asclepios)'dır. İmzalı APK'lar [sürümler sayfasındadır](https://github.com/Jdont9/Asclepios/releases). Özgün `stable` (3.18) ile karşılaştırıldığında:

- **Bağlantı denetimi ve elle güncelleme (4.9.1):** alan adını yerel veri tabanında denetlemek için bir bağlantıyı Asclépios ile paylaşın veya ana ekran menüsünden *Bağlantı tara* seçeneğini kullanın (erişilebilirlik izni gerekmez, hiçbir şey gönderilmez). Sonuç ekranından alan adının VirusTotal sayfası tarayıcınızda açılabilir. Yalnızca alan adı denetlenir; kısaltılmış bağlantılar ve yönlendirmeler izlenmez. Ana ekranda son güncelleme kutusunun simgesine dokunmak artık veri tabanlarını, güncelleme ayarlarında izin verilen ağlarda günceller.
- **Gizli kod belirtileri (4.9.1):** APK dosyaları ve bilinen bir mağazadan gelmeyen yüklü uygulamalar, resim veya veri dosyası gibi gizlenmiş kod ve bildirildiği hâlde DEX kodunda bulunmayan bileşenler (olası paketleyici) açısından incelenir. Meşru uygulamalar da paketleyici kullandığından bunlar yalnızca risk puanını artırır.
- **Çeviriler (tüm diller tamam):** uygulamanın tüm dizeleri artık 27 dilin tamamında çevrilmiştir (Afrikaanca, Arapça, Bulgarca, Basitleştirilmiş ve Geleneksel Çince, Hırvatça, Çekçe, Estonca, Fince, Fransızca, Galiçyaca, Almanca, Yunanca, İbranice, Endonezce, İtalyanca, Japonca, Lehçe, Portekizce ve Brezilya Portekizcesi, Romence, Rusça, Slovakça, İspanyolca, Tamilce, Türkçe, Ukraynaca); çoğunda 323 dizenin yalnızca 80 ile 95'i çevrilmişti. Çeviri rozeti artık özgün Hypatia'nın Weblate projesi yerine bu depodan üretilir (`graphics/translation-status.png`) ve IzzyOnDroid rozeti (özgün Hypatia) kaldırıldı. README Fransızca, Almanca, İspanyolca, İtalyanca, Lehçe ve Türkçe olarak mevcuttur ve bununla eşzamanlı tutulur.
- **Çevrimiçi NSRL sorgusu (4.9.0, isteğe bağlı, varsayılan olarak kapalı, ek pil tüketimi yok):** Ayarlar → Gelişmiş → *Çevrimiçi NSRL sorgusu*, az önce algılanan bir dosyanın NIST NSRL'de kayıtlı olup olmadığını (1,5 milyardan fazla bilinen dosya özeti) [HashScanner](https://www.hashscanner.com/api) API'sine sorar; içe aktarılacak bir şey yoktur. Kendi HashScanner API anahtarınız gerekir (ücretsiz hesap yeterlidir); anahtar Android Keystore ile şifrelenerek saklanır ve bir *Sına* düğmesi onu denetler. Https üzerinden yalnızca imza veri tabanlarının az önce işaretlediği dosyanın SHA-256 değeri gönderilir (dosyanın kendisi asla, hiçbir şey algılanmıyorsa da hiçbir şey gönderilmez). Yanıtlar sonraki taramalar için cihazda saklanır, 429 (istek sınırı veya aylık kota) sorguları bir süre durdurur ve Tor/Orbot ayarına uyulur. Bir eşleşme dosyayı beyaz listeye **almaz**, çünkü NSRL yalnızca “kayıtlı” der, “güvenli” demez: algılama listede ve bildirimde kalır; karar vermenize yardımcı olmak için “NIST NSRL'de biliniyor: …” satırı eklenir. Ayrıca uygulamadaki NSRL öğreticisi bağlantısı da düzeltildi; öğreticiyi açmıyordu.
- **Geçici indirme dosyaları (4.8.2):** APK izleyici, indirme sırasında `.pending-` ile başlayan Android dosyalarını atlayarak erken APK denetimi bildirimlerini önler. Son dosya, bir dosya olayı alındığında hâlâ denetlenebilir; gerçek zamanlı kötü amaçlı yazılım taraması değişmez. `.part` veya `.crdownload` ile biten dosyalar da yüklenebilir APK olarak değerlendirilmez.
- **İmza sayısı düzeltmesi (4.8.1):** ana ekrandaki imza sayısı sağdan kesiliyordu (son rakam eksikti). Metin artık kutucuğuna sığması için otomatik küçülür. Bağımlılıklar güncellendi (Android Gradle Plugin 9.5.3, Kotlin coroutines 1.11.0, Guava 33.8.0, BouncyCastle 1.87, commons-io 2.22.0).
- **Aygıt denetimi ve sağlamlaştırma (4.8.0, ek pil kullanımı yok):**
  - *Aygıt yapılandırma denetimi* (Ayarlar → Koruma, varsayılan olarak açık, kapatılabilir): tam taramanın sonunda ekran kilidi eksikliğini, USB veya kablosuz hata ayıklamayı, geliştirici seçeneklerini, şifrelenmemiş depolamayı, 6 aydan eski güvenlik yamasını ve kapalı özel DNS'i, her biri ilgili sistem ayarına giden bir düğmeyle bildirir. Yok sayılanlar yok sayılmış kalır.
  - *Etkin hassas hizmetler* (Ayarlar → Koruma): gerçekten bir erişilebilirlik hizmeti, bildirim erişimi, aygıt yöneticisi, etkin bir klavye, üstte gösterme izni veya «Bilinmeyen uygulamaları kur» izni açık olan üçüncü taraf uygulamaları listeler. Uygulama risk analizi de artık bunları dikkate alır (bildirilmiş **ve** etkinleştirilmiş), böylece yalnızca izni bildiren her uygulamayı işaretlemeden gerçek bankacılık truva atlarını yakalar.
  - *Güncelleme gözetimi* (uygulama risk analizinin parçası): kurulu her uygulamanın bildirdiklerinin küçük bir yerel anlık görüntüsünü tutar ve bir güncelleme bir uygulamaya daha önce sahip olmadığı bir erişilebilirlik hizmeti, aygıt yöneticisi, bildirim erişimi veya SMS, üstte gösterme ya da kurulum yetkileri verdiğinde uyarır. İlk seferde yalnızca başlangıç noktasını oluşturur.
  - *Yeni risk ölçütleri*: hata ayıklanabilir derleme, 8.0 öncesi Android için derlenmiş, açıkça izin verilen şifrelenmemiş ağ trafiği.
  - *Sağlamlaştırılmış uygulama*: verilerinin yedeklenmesi ve aygıtlar arası aktarımı yok (`allowBackup` kapalı, veri çıkarma kuralları), yalnızca https (http:// yalnızca `.onion` veri tabanı sunucuları için kabul edilir), son uygulamalardaki ekran görüntüleri ve önizleme engellendi (Gelişmiş'ten kapatılabilir) ve başka bir uygulama tehdit listesinin veya iletişim kutularının üzerine çizerken dokunuşlar yok sayılır (tapjacking karşıtı).
  - *Veri tabanları için geri alma koruması*: sunucu artık bir sıra numarası ve her dosyanın SHA-256 değerini içeren imzalı bir bildirim dosyası (`hypatia-manifest.txt`, genişletilmiş veri tabanı için ayrıca `hypatia-extended-manifest.txt`) yayımlar. Uygulama daha eski bir bildirimi ve eşleşmeyen her veri tabanı dosyasını reddeder, böylece eski ama geçerli imzalı bir dosya takımı yeniden sunulamaz. Bir sunucu bildirim yayımladıktan sonra eksik veya geçersiz bir bildirim artık kabul edilmez; hiç bildirimi olmayan sunucular (özel sunucular) çalışmaya devam eder.
- **Kimlik avı alan adları (4.7.1):** kötücül alan adları veri tabanı artık [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database)'in etkin kimlik avı alan adlarını da içerir; diğer ek kaynaklarla aynı izin listesi filtrelemesi uygulanır. Ayarlanacak bir şey yoktur: veri tabanları güncellenir güncellenmez bağlantı tarayıcısı ve dosyalarda URL taraması bunları kullanır. Uygulamanın kendisi bu sürümde değişmez; yalnızca veri tabanlarıyla uyumlu olması için 4.7.1'e geçer.
- **Casus yazılım (stalkerware) algılama (4.7.0, varsayılan olarak açık):** kurulu uygulamaların (ve APK dosyalarının) paket adını ve imza sertifikasını, [HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) tarafından Echap derneğinin [Stalkerware Indicators](https://github.com/AssoEchap/stalkerware-indicators) listesinden üretilen GPG imzalı `hypatia-stalkerware-bloom.bin` listesiyle karşılaştırır. Belirleyici olan sertifikadır; tek başına paket adı sistem uygulamalarında yok sayılır. Listeyi indirmek için veri tabanlarını bir kez güncelleyin. Kaldırmadan önce uygulama, casus yazılımı kuran kişinin kaldırıldığını fark edebileceği konusunda uyarır ve stopstalkerware.org adresine yönlendirir.
- **Uygulama risk analizi (4.7.0, varsayılan olarak açık, sezgisel):** bildirimin (manifest) bildirdikleri (erişilebilirlik hizmeti, aygıt yöneticisi, bildirim erişimi, SMS, üstte gösterme, uygulama kurma, mikrofon, arama kaydı, kişiler, arka planda konum, tüm dosyalara erişim), başlatıcı simgesinin olmaması, bilinmeyen bir kurulum kaynağı ve aynı adlı kurulu uygulamadan farklı bir imzalayıcıdan hesaplanan bir puan. Yalnızca birleşimler uyarı oluşturur (bankacılık truva atı, casus yazılım ve uzaktan kontrol profilleri) ve her neden tehdit ayrıntılarında belirtilir. Veriler, Android'in kendi kullandığı ayrıştırıcı olan PackageManager'dan gelir, bu yüzden gizlenmiş bir manifest hiçbir şeyi saklayamaz. Kurulum ve güncellemede, ayrıca elle yapılan tam taramada uygulama listesi üzerinde çalışır.
- **İndirilen APK'ların gözetimi (4.7.0, varsayılan olarak açık):** depolamaya düşen bir `.apk` (özel `Android/` klasörleri dışında), genellikle bir tarayıcı indirmesi, kurulumdan önce çözümlenir. Bir bildirim, tehlikeli mi yoksa yalnızca kurulabilir bir uygulama mı olduğunu söyler. `.apks`, `.xapk` ve `.apkm` paketleri bildirilir ancak çözümlenmez. Gerçek zamanlı tarayıcıyı gerektirir.
- **Bağlantılar (4.7.0):** bağlantı tarayıcısı (erişilebilirlik) ve dosyalarda URL taraması artık aynı kuralları kullanır: alan adı ve üst alan adları denetlenir (`a.b.evil.co.uk`, `evil.co.uk` ile eşleşir) ve hem Unicode hem punycode (`xn--`) yazımları aranır. Birkaç alfabeden benzer görünümlü harfleri karıştıran bir alan adı (örneğin Latin bir adın içinde Kiril bir «а»), hiçbir liste tanımasa bile aldatıcı olarak bildirilir. Ekran metni artık sabit bir yerel ayarla küçük harfe çevrilir: Türkçe yerel ayarda «I» harfi «ı» oluyor ve ASCII alan adları kaçıyordu.
- **Bir klasörü veya dosyayı tara (4.6.1):** ana ekran menüsünde iki yeni öğe vardır: «Bir klasörü tara…» ve «Bir dosyayı tara…». Sistem seçicisini açar ve ayarlardaki tarama seçenekleri olmadan yalnızca seçileni tarar. Klasörler dahili veya SD depolamada olmalıdır; gerçek yolu olmayan bir dosya (bulut sağlayıcı) sonradan silinen geçici bir kopyadan taranır.
- **Otomatik güncelleme saati (4.6.1):** Ayarlar → Güncellemeler → Otomatik güncelleme seçenekleri altındaki yeni «Güncelleme saati» ayarı denetimin günün hangi saatinde yapılacağını belirler (günlük, 2 günde bir ve haftalık güncellemeler için; «Herhangi bir zaman» sistem tarafından yönetilen davranışı korur). İş, izin verilen bir ağı bekler ve her çalışmadan sonra yeniden zamanlanır; Android onu biraz geç başlatabilir (pil, Doze). İş ayrıca başlarken seçilen ağ ilkesini yeniden denetler, bu yüzden süresi dolduğu için başlatılan bir iş «Yalnızca Wi-Fi» seçiliyken artık mobil veri veya dolaşım üzerinden indirmez. Hatırlatma: dolaşımdayken indirmek için «Dolaşım dahil herhangi bir ağ» seçin ve Veri Tasarrufu açıksa uygulamaya «Kısıtlanmamış veri» altında izin verin.
- **Paylaşma düzeltmesi ve birden çok dosya (4.6.1):** bir dosyayı paylaşmak yalnızca uygulamayı açıyor, taramıyordu. Tarama artık ana ekrandan başlar (ilerleme ve sonuç orada) ve soğuk başlangıçtan sonra imza veri tabanı hâlâ yükleniyorsa onu bekler. Paylaşma ayrıca aynı anda birden çok dosyayı kabul eder (önceden yalnızca bir tane): Paylaş → Asclépios AV. Paylaşılan dosyalar geçici kopyalardan taranır ve tarama sonunda hepsi silinir (önceden yalnızca ilki).
- **Veri tabanı yükleme (4.5.3):** bir yükleme iptal edildiğinde veya başarısız olduğunda «Yükleniyor» durumu her zaman serbest bırakılır ve yalnızca kısmen yüklenmiş bir veri tabanı artık yüklenmiş sayılmaz (yeniden yüklenir).
- **Bildirim (4.5.2):** kalıcı bildirim dokunulunca uygulamayı açar ve bağlantı tarayıcısı da gerçek zamanlı tarayıcı da çalışıyor olsa, imza sayısını (ve taranan dosyaları) yeniden gösterir.
- **Günlük kaydırma (4.5.1):** günlük, ana ekranda yeniden yukarı kaydırılabilir.
- **Dosyalarda kötücül URL taraması (4.5.0, isteğe bağlı):** APK'larda (DEX kodu ve metin varlıkları) ve metin benzeri dosyalarda web adreslerini arar ve ana bilgisayarlarını kötücül alan adları veri tabanında denetler. Bir eşleşme etkin tehditler arasında görünür. Bağlantı tarayıcısını gerektirir (alan adı veri tabanını indirir). Bir APK'nın ikili manifesti ve kaynakları okunmaz.
- **Güvenilen dosyalar listesi (4.5.0):** bir tehditte «Her zaman yok say», dosyanın SHA-256 değerini, dosyaları artık bildirilmeyen bir beyaz listeye ekler. Liste, satır başına bir SHA-256 içeren bir metin dosyasından içe aktarılabilir, Ayarlar → Gelişmiş'te görüntülenebilir ve temizlenebilir. Bilinen güvenli dosyaların çevrim içi beyaz listesi (`hypatia-whitelist-sha256-bloom.bin`, diğer veri tabanlarıyla aynı imzalı Bloom biçimi) imza veri tabanlarıyla birlikte indirilir ve yüklenir; Ayarlar → Güncellemeler'den kapatılabilir.
- **NSRL içe aktarma (4.5.0, isteğe bağlı, elle):** Ayarlar → Gelişmiş → NSRL listesi, NIST NSRL'den hazırlanan bilinen Android APK'larının SHA-256 değerlerini içe aktarır, böylece asla bildirilmezler. Bkz. [öğretici](#nsrl).
- **Etkin tehditler (4.5.0):** ana ekrandaki yeni bir «Etkin tehditler» satırı, hâlâ etkin olan tehditlerin listesini açar. Her tehdit neden işaretlendiğini gösterir (imza veri tabanı eşleşmesi ve özet türü, dosya, SHA-256, tarih); VirusTotal sorgusu ve Sil / Kaldır ile Yok say eylemleri vardır. Tehditler, dosya silinene, uygulama kaldırılana veya tehdit yok sayılana kadar listede kalır.
- **Fidye yazılımı tuzak dosyaları (4.5.0, isteğe bağlı):** Download, Documents, Pictures ve DCIM içinde tuzak dosyalar. Bir uygulama bunlardan birini değiştirir, yeniden adlandırır veya silerse uyarı alırsınız ve tuzak geri yüklenir. Yalnızca gerçek zamanlı tarayıcı çalışırken işler; yalnızca belirli uzantılara saldıran bir fidye yazılımı `.txt` tuzağını yok sayabilir.
- **Toplu yeniden adlandırma algılama (4.5.0, isteğe bağlı):** 10 saniye içinde en az 15 dosyanın adına bir sonek eklendiğinde uyarır; dosyaları yerinde şifreleyen fidye yazılımlarının tipik özelliğidir. Gerçek zamanlı tarayıcıyı gerektirir.
- **Yeniden tasarım (4.4.0):** kırmızı tema (açık ve koyu), imza ve son güncelleme kutucukları olan bir durum kartı, büyük bir Taramayı başlat / durdur düğmesi ve gerçek zamanlı korumanın etkin olup olmadığını gösteren bir rozet. Günlük, «Günlüğü göster»e dokunana kadar gizlidir.
- **Ayarlar sayfası (4.4.0):** kategorilere ayrılmış (Ağ, Güncellemeler, Koruma, Taramalar, Gelişmiş) ve dişli simgesiyle açılan bir ayarlar ekranı, taşma menüsünün yerini alır. Tarama seçenekleri (uygulamalar, harici depolama, çıkarılabilir depolama, derin tarama, /system) artık oturumlar arasında hatırlanır.
- **Son tarama (4.4.0):** ana ekrandaki yeni bir kart, son tamamlanan taramanın tarihini, sonucunu (algılanan tehditler veya hiç) ve denetlenen dosya sayısını gösterir.
- **Otomatik güncelleme seçenekleri (4.4.0):** sıklığı (6 saatte bir, 12 saatte bir, günde bir, 2 günde bir, haftada bir) ve izin verilen ağı (yalnızca Wi-Fi, dolaşımsız Wi-Fi + mobil veri veya dolaşım dahil herhangi bir ağ) seçin. Varsayılan hâlâ Wi-Fi üzerinden günde birdir. Otomatik güncellemeleri etkinleştirmek artık hemen ilk denetimi zamanlar.
- **Tarama animasyonu (4.4.1):** bir tarama çalışırken Asclépios kalkanı döner (yaklaşık 90 KB'lık hafif bir kare animasyonu).
- **Ana ekran (4.4.1):** uygulama sürümü adın altında görünür, son güncelleme kutucuğu saati de gösterir, ana kart ekran yüksekliğinden daha çok yararlanır ve günlük uygulamanın geri kalanıyla aynı yazı tipini kullanır.
- **Veri tabanı tarihi (4.3.1):** ana ekran, imza sayısının altında veri tabanlarının son güncellenme tarihini ve saatini gösterir.
- **Elle güncelleme denetimi (4.3.1):** yeni bir «Uygulama güncellemesini denetle» öğesi (Ayarlar → Gelişmiş), yalnızca dokunulduğunda (asla otomatik olarak) bu deponun GitHub'daki en son sürümünü sorgular ve sürüm sayfasını açmayı önerir.
- **Veri tabanı sunucuları (4.3.1):** varsayılan sunucu artık [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases)'tir (imza anahtarı `B93D98077D1C`), Maintain Team sunucuları (Codeberg ve GitHub yansısı) kullanılabilir kalır ve README her sunucuyu imza anahtarıyla listeler.
- **Yeniden adlandırma ve kimlik:** uygulamanın adı artık **Asclépios AV** ve uygulama kimliği `fr.jd.asclepios`'tur; böylece özgün Hypatia'nın yanında, ayarlarını paylaşmadan kurulabilir. Yeni bir simgesi vardır, uygulamada görünen her «Hypatia» yeniden adlandırılmış, uygulamada gösterilen lisans AGPL-3.0 olarak düzeltilmiş (`LICENSE` içindeki gibi) ve bu çatal için bir copyleft satırı eklenmiştir. Özgün atıflar ve teşekkürler korunmuştur.

- **Modernleştirme:** kullanımdan kaldırılmış `AsyncTask` kaldırıldı (taramalar ve veri tabanı indirmeleri artık ayrı bir iş parçacığı havuzunda çalışır, günlükler ve bildirimler her zaman ana iş parçacığından gönderilir); bir tarama sırasındaki istisna artık uygulamayı çökertmek yerine kaydedilir.
- **Android 16 hedefi:** `targetSdk` 34'ten 36'ya yükseltildi; kenardan kenara pencere boşlukları işlendi, `onBackPressed()` geçersiz kılması (Predictive Back) kaldırıldı ve iki ön plan hizmetinde `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` bildirildi.
- **Döndürme / büyük ekranlar:** dikey kilit kaldırıldı ve yapılandırma değişiklikleri (döndürme, yeniden boyutlandırma, katlama) artık ana etkinliği yeniden oluşturmaz, böylece günlük korunur.
- **Çeviriler:** tam Fransızca çeviri (sorumluluk reddi, veri tabanı sunucu adları, bağlantı tarayıcısı ve bildirim metinleri eksikti), bildirim metinleri (`Domain:` / `File:`) ve hizmet adları çevrilebilir kaynaklara taşındı ve özgün PR #98'deki Weblate güncellemeleri (bg, de, et, fi, pl, ro, ru) birleştirildi.
- **Bağlantı tarayıcısı:** alan adı veri tabanı, bağlantı tarayıcısının ihtiyacı olduğunda artık (GPG imza doğrulamasından sonra) otomatik yüklenir; gerçek zamanlı tarayıcıya veya elle taramaya bağlı değildir (özgün PR #94'e dayanır).
- **Soğuk başlangıçtan sonra veri tabanı kullanılabilirliği:** uygulama artık başlarken veri tabanı listesini geri yükler, böylece dosyalar aygıtta zaten varken elle taramalar ve bağlantı tarayıcısı «veri tabanı yok» demez (özgün PR #101'deki bir düzeltmeye dayanır).
- **Root taraması:** yeni bir «Derin tarama (root)» seçeneği (Ayarlar → Taramalar), aygıtın kendi `md5sum`, `sha1sum` ve `sha256sum` araçlarıyla bir root kabuğu (`su`) üzerinden /system, /vendor, /product, /data (diğer uygulamaların özel verileri dahil) ve diğer sistem bölümlerinin özetlerini hesaplar. Android 11'den beri uygulamalar `/data/data` içinde yalnızca kendi verilerini gördüğünden kabuk `su --mount-master` ile başlatılır (SD Maid gibi genel bağlama ad alanı), düz `su`'ya geri dönülür ve bir uyarı verilir. Hiçbir şey kurulmaz ve bağımlılık eklenmez. Sistem / Uygulamalar / dahili depolama seçenekleri tek başlarına çalışmaya devam eder (root olmadan veya reddedilirse); root taraması başarılı olduğunda bunlar zaten kapsandığı için atlanır. Eşleşmeler olağan bildirimlerle bildirilir, ancak korumalı bir konumdaki dosyanın bildirimden silinmesi root olmadan mümkün değildir.
- **Yeni ve güncellenen uygulamalar:** gerçek zamanlı tarayıcı çalışırken, kurulan veya güncellenen uygulamaların APK'ları otomatik taranır.
- **Veri tabanı tutarlılık denetimleri:** boş veya kesilmiş indirmeler reddedilir (önceki çalışan dosya korunur), boş veri tabanları yüklenirken reddedilir ve yerleşik test imzaları eksikse bir uyarı gösterilir.
- **Sürüm iş akışı:** bir `v*` etiketi (örneğin `v4.5.1`) göndermek artık MaintainTeam'inki yerine bu depodan otomatik olarak bir GitHub sürümü derler, imzalar ve yayımlar.
- **Belgeler:** Fransızca README, İngilizceyle eşleşmesi için yeniden yazıldı.

Özgünden alınmayanlar: PR #101'deki arayüz yeniden tasarımı (tarama ilerleme kartı ve tehdit listesi); bakımcılar bunun ayrı gönderilmesini istedi.

<a id="nsrl"></a>
NSRL beyaz listesini içe aktarma (isteğe bağlı)
-----------------------------------------------

[NSRL](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl) (NIST'in Ulusal Yazılım Başvuru Kütüphanesi), Android uygulamaları dahil çok sayıda bilinen yazılım dosyasının özetlerini listeler. Bilinen **APK dosyalarının** özetlerini içe aktarmak, bunların asla bildirilmemesini sağlar. Tamamen isteğe bağlı ve elle yapılır, çünkü veri kümesi gönderilemeyecek veya bir telefonda okunamayacak kadar büyüktür: küçük bir metin dosyasını bir bilgisayarda hazırlar, sonra içe aktarırsınız.

NSRL'de «bilinen», kataloglanmış demektir, garantili güvenli demek değildir ve güvenilen bir dosya imza eşleşmesine üstün gelir. Bunu yalnızca kabul ediyorsanız içe aktarın.

1. *android* kümesini (veya daha küçük *android minimal* kümesini) [Current RDS Hash Sets](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds) sayfasından **indirin** ve bir bilgisayarda açın. Açıldığında **onlarca gigabayta** ulaşabilen bir SQLite veri tabanıdır. Kümenin `README` dosyasını ve [RDSv3 belgelerini](https://s3.amazonaws.com/rds.nsrl.nist.gov/RDS/RDSv3_Docs/RDSv3.pdf) okuyun.
2. [`sqlite3`](https://www.sqlite.org/download.html) komut satırı aracını **kurun** ve tabloyu denetleyin: `sqlite3 -readonly RDS_android.db ".schema FILE"` komutu `sha256` ve `file_name` sütunlarını göstermelidir.
3. Yalnızca APK dosyalarının SHA-256 değerlerini **dışa aktarın** (uygulama dosyaların tamamını özetler, bu yüzden yalnızca APK olan girdiler işe yarar). Büyük bir veri tabanında biraz sürebilir:

   ```
   sqlite3 -readonly RDS_android.db "SELECT DISTINCT lower(sha256) FROM FILE WHERE lower(file_name) LIKE '%.apk';" > nsrl-apk.sha256
   ```

4. Sonucu **denetleyin**: satır başına 64 karakterlik bir özet. Uygulama en fazla **3.000.000** parmak izi tutar (her biri 8 bayt bellek).
5. `nsrl-apk.sha256` dosyasını telefona **kopyalayın**. Uygulamada **Ayarlar → Gelişmiş → NSRL listesi (elle içe aktarma) → İçe aktar…** yolunu açın ve dosyayı seçin. Yeni bir içe aktarma öncekinin yerini alır, **Kaldır** ise onu siler.

64 karakterlik onaltılık özetler içeren her metin dosyası çalışır (düz listeler, CSV, tırnaklı dışa aktarmalar). Kendi listeniz için bunun yerine **Ayarlar → Gelişmiş → Güvenilen dosyalar → İçe aktar…** yolunu kullanın.

**İçe aktarma yerine çevrimiçi sorgu (4.9.0).** Dosya hazırlamak istemiyorsanız bunun yerine **Ayarlar → Gelişmiş → Çevrimiçi NSRL sorgusu** seçeneğini kullanın: bir [HashScanner](https://www.hashscanner.com/register) API anahtarı girin (ücretsiz hesap), **Sına**'ya dokunun, gizlilik bildirimini okuyup seçeneği açın. Bir dosya algılandığında SHA-256 değeri (dosyanın kendisi asla) https ile IP adresinizi ve anahtarınızı gören `api.hashscanner.com`'a gönderilir; aksi halde hiçbir şey gönderilmez. Her planın kendi sınırları vardır ([fiyatlandırmalarına](https://www.hashscanner.com/pricing) bakın); yalnızca algılamalar sorgulandığı ve yanıtlar saklandığı için istek sayısı düşük kalır. Elle içe aktarmanın aksine bir eşleşme algılamayı gizlemez, yalnızca ona bir not ekler.

Özellikler
----------
- Neredeyse sıfır pil etkisi: pil üzerinde hiçbir etki fark etmezsiniz
- Son derece hızlı: küçük dosyaları (1 MB) <20 ms'de, büyük dosyaları (40 MB) bile 1000 ms'de tarayabilir.
- Bellek verimli: varsayılan veri tabanları açıkken 120 MB'tan azını kullanır.
- Normal tarama: /system, dahili depolama, harici depolama ve kurulu uygulamaların seçilmesine izin verir
- Gerçek zamanlı tarayıcı: dahili depolamada yazma/yeniden adlandırma sırasında kötücül yazılımı anında algılayabilir ve uygulamaları kurulurken veya güncellenirken tarar
- Varsayılan olarak tamamen çevrimdışı: internet yalnızca imza veri tabanlarını indirmek için kullanılır, dosyalar asla aygıtınızdan çıkmaz (isteğe bağlı, varsayılan olarak kapalı çevrimiçi NSRL sorgusu yalnızca az önce algılanan dosyanın SHA-256 değerini gönderir, dosyanın kendisini asla)
- İsteğe bağlı otomatik veri tabanı güncellemeleri: ayarlanabilir sıklık (6 saatten haftada bire) ve ağ (varsayılan olarak yalnızca Wi-Fi, mobil veri isteğe bağlı), yalnızca sunucuda daha yeni bir dosya varsa indirir (HTTP 304)
- Kalıcılık: açılışta/güncellemede otomatik olarak yeniden başlar
- Asgari bağımlılık: uygulama kitaplıkları yalnızca gerektiğinde kullanır
- İmza veri tabanları kullanıcının isteğine göre etkinleştirilebilir/devre dışı bırakılabilir


Veri tabanı sunucuları ve imza anahtarları
------------------------------------------
Asclépios AV varsayılan olarak veri tabanlarını [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) adresinden indirir. Başka bir sunucuya geçmek için Ayarlar'ı (ana ekranın sağ üstündeki dişli simgesi) açın, ardından `Ağ` → `Veri tabanı sunucusunu geçersiz kıl` seçeneğine gidin. Eşleşen imza anahtarı otomatik uygulanır; özel bir sunucu için anahtarın `Gelişmiş` → `Veri tabanı imza anahtarı` altına elle girilmesi gerekir.

| Sunucu (uygulamadaki ad) | URL | İmza anahtarı |
|---|---|---|
| **Birincil Sunucu** (varsayılan, Jdont9) | https://jdont9.github.io/HypatiaDatabases/ | `B93D98077D1C` |
| Maintain Team Sunucusu (Codeberg) | https://maintainteam.codeberg.page/HypatiaDatabases/ | `5298C0C0C3E73288` |
| Maintain Team Sunucusu Yansısı (GitHub) | https://maintainteam.github.io/HypatiaDatabases/ | `5298C0C0C3E73288` |
| AXP.OS | https://lav.axpos.org/db/ | `14C17E7F99EABF3F` |

Kaynaklar: [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) · [MaintainTeam/HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) · [Codeberg yansısı](https://codeberg.org/MaintainTeam/HypatiaDatabases)

Sorun giderme
-------------
- **Uygulama çöküyor ve çok hatalı çalışıyor:**
Denetlenecek ilk şey genişletilmiş veri tabanlarının açık olup olmadığıdır. Genişletilmiş veri tabanları daha fazla RAM (8 GB) gerektirir ve zaman zaman uygulamanın çok hatalı çalışmasına yol açabilir.
- **Veri tabanları indirilemiyor:**
Bu olursa Ayarlar'ı (ana ekranın sağ üstündeki dişli simgesi) açıp `Ağ` altındaki `Veri tabanı sunucusunu geçersiz kıl` seçeneğine dokunun. Ana veri tabanı çalışmıyorsa bir yansı veri tabanı kullanılır.
- **Yanlış pozitifler var:**
Bu, Bloom süzgeçlerinin doğası gereği ara sıra olur. Yanlış pozitif olduğunu düşünüyorsanız önce yeniden tarayın. Bu bazen sorunu giderir. Yine de yanlış pozitif çıkarsa dosyayı [VirusTotal](https://www.virustotal.com/gui/home/upload)'a yükleyin; gerçekten yanlış pozitif mi yoksa kötücül yazılım mı olduğunu size söyleyecektir.
- **Veri tabanları zaman zaman yeniden yükleniyor («Veri tabanları yükleniyor» yeniden görünüyor):**
Veri tabanları bellekte tutulur ve büyüktür. Android'in belleği azaldığında veya uygulamayı arka planda kısıtladığında uygulama işlemini durdurabilir ve veri tabanlarının, gerçek zamanlı tarayıcı, bağlantı tarayıcısı, otomatik güncelleme veya uygulamanın kendisi bir sonraki başladığında yeniden yüklenmesi gerekir. Bu normaldir ve tamamen önlenemez. Azaltmak için uygulamanın pil optimizasyonunu kapatın (Android ayarları → Uygulamalar → Asclépios AV → Pil → Kısıtlanmamış / Optimize etme), gerçek zamanlı tarayıcıyı çalışır durumda bırakın ve az RAM'li aygıtlarda genişletilmiş veri tabanlarından kaçının. Gerçek bir veri tabanı güncellemesinden sonra da yeniden yükleme olur. 4.5.3'ten beri uygulama, iptal edilen veya başarısız olan bir yüklemeden sonra «Yükleniyor» durumunda takılı kalmaz.

APK bilgisi ve güvenlik
-----------------------

Debug, release ve nightly sürümleri GitHub Actions tarafından derlenir. Uygulamanınkiyle karşılaştırmak için Release Actions içindeki sağlama toplamı bildirimine veya sürümlerdeki checksum.txt dosyasına bakabilirsiniz.

Bu çatalın (Asclépios AV) sürümleri, SHA-256 sertifika parmak izi aşağıdaki gibi olan bir anahtarla imzalanır:
```
6D:D9:76:DD:3E:77:AF:FE:AB:CF:03:3B:B6:AC:3E:07:B8:53:31:D1:EC:60:1F:F0:27:78:CA:EF:73:EE:C1:B6
```
Bir APK'yı `apksigner verify --print-certs` ile denetleyin. Bu sürümler özgün Hypatia'yı güncellemez (farklı uygulama kimliği ve imza anahtarı).

Karşılaştırma için, bu, MaintainTeam'in resmî sürümlerinde kullanılan özgün Hypatia'nın imza anahtarının SHA parmak izidir:
```
1B:00:8D:64:BB:95:AB:47:74:D6:8B:87:F2:2B:8B:E9:A2:72:F4:92:4D:F5:20:29:D7:E6:18:38:35:D9:18:CC
```

Teknik ayrıntılar
-----------------
- İmza veri tabanları serileştirilmiş Guava BloomFilter nesne biçimindedir
- Sunucuda dosya değişmediyse imza veri tabanları yeniden indirilmez (304 not modified)
- İsteğe bağlı bir JobScheduler görevi (6 saatten haftada bire, varsayılan olarak günde bir; varsayılan olarak yalnızca Wi-Fi, mobil veri isteğe bağlı) daha yeni veri tabanlarını denetler ve varsa indirir
- İmzalar, O(k) arama için BloomFilter'larda saklanır
- Dosyaların MD5/SHA-1/SHA-256 özetleri tek geçişte hesaplanır
- Gerçek zamanlı tarayıcı çok iş parçacıklıdır ve birden çok dosyayı eşzamansız taramak için aygıtın çekirdek sayısının yarısını kullanır
- Özyinelemeli bir FileObserver ile çalışan gerçek zamanlı tarama
- Taramalar ve indirmeler ayrı bir iş parçacığı havuzunda çalışır (kullanımdan kaldırılmış `AsyncTask` yok); günlükler ve bildirimler her zaman ana iş parçacığından gönderilir

İzinler
-------
- `ACCESS_NETWORK_STATE`: veri tabanları güncellenmeden önce bir ağın kullanılabilir olup olmadığını denetler.
- `FOREGROUND_SERVICE` ve `FOREGROUND_SERVICE_SPECIAL_USE`: gerçek zamanlı tarama için kullanılır.
- `INTERNET`: veri tabanlarını indirmek ve güncellemek, ayrıca isteğe bağlı çevrimiçi NSRL sorgusu.
- `MANAGE_EXTERNAL_STORAGE`: taramada kötücül dosyaları okumak ve enfekte dosyaları silmek için kullanılır.
- `WRITE_EXTERNAL_STORAGE` ve `READ_EXTERNAL_STORAGE`: eski Android sürümlerinde enfekte dosyaları taramak ve kaldırmak için kullanılır.
- `QUERY_ALL_PACKAGES`: kötücül uygulamaları taramak için kullanılır.
- `RECEIVE_BOOT_COMPLETED`: yeniden başlatmada uygulamayı yeniden başlatır.
- `REQUEST_DELETE_PACKAGES`: enfekte uygulamaları kaldırmak için kullanılır.
- `POST_NOTIFICATIONS`: bildirimler.
- `WAKE_LOCK`: işlemin öldürülmesini önlemek için tarama sırasında telefonu uyanık tutar.
- `ACCESIBILITY_SERVICE`: bağlantı tarayıcısının ekranı okumasına ve kötücül alan adlarını denetlemesine izin vermek için kullanılır.
- `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`: Android'de alıcı bildirimleri için gereklidir.

Derleme
-------
Uygulamayı derlemek çoğu Android uygulamasına benzer, ancak uygulamayı Android Studio'da eşitlemek isterseniz [metadata-verification.xml](https://github.com/MaintainTeam/Hypatia/blob/stable/gradle/verification-metadata.xml) dosyasına şunu eklemeniz gerekebilir:
```xml
      <trusted-artifacts>
         <trust file=".*-javadoc[.]jar" regex="true"/>
         <trust file=".*-sources[.]jar" regex="true"/>
      </trusted-artifacts>
```

Hedefler
--------
- Hızlı olmak
- Pili tüketmemek
- Asgari izin kullanmak
- Kitaplıkları yalnızca gerektiğinde kullanmak

Katkıda bulunanlar
------------------
- Veri tabanları için ClamAV (GPLv2)
- Ek veri tabanları için ESET (BSD 2-Clause)
- Ek veri tabanları için Nex (@botherder) (CC BY-SA 4.0)
- Ek veri tabanları için Uluslararası Af Örgütü (CC BY 2.0)
- Ek veri tabanları için Echap (CC BY 4.0)
- Ek veri tabanları için MalwareBazaar (CC0)
- İsteğe bağlı çevrimiçi NSRL sorgusunun API'si için HashScanner
- RecursiveFileObserver.java (GPL-3.0-or-later): Daniel Gultsch, ownCloud Inc., Bartek Przybylski
- GPGDetachedSignatureVerifier.java (GPL-2.0-or-later): Federico Fissore, Arduino LLC
- Uygulama afişi/öne çıkan grafik ve çeşitli ince ayarlar için Petra Mirelli.
- @eloitor: çeviri çalışmaları
- Simgeler: Google/Android/AOSP, Lisans: Apache 2.0, https://google.github.io/material-design-icons/

Çeviriler
---------
- Afrikaanca: Oswald van Ginkel
- Arapça: abdelbasset jabrane, ABDO GM
- Çince (Basitleştirilmiş): Sdarfeesh, Crit, 大王叫我来巡山
- Çince (Geleneksel Han yazısı): 張可揚
- Hırvatça: lukapiplica
- Çekçe: Fjuro
- Estonca: Priit Jõerüüt
- Fince: huuhaa, Ricky Tigg
- Fransızca: cardpuncher, Jean-Luc Tibaux, Petra Mirelli, thraex
- İbranice: elid34
- Galiçyaca: ghose, josé m
- Almanca: thereisnoanderson, Balthazar1234, Petra Mirelli, Ettore Atalan
- Yunanca: Dimitris Vagiakakos
- Endonezce: Adrien N
- İtalyanca: Tommaso Fonda, srccrow, Petra Mirelli, Dark Space
- Japonca: honyaku
- Lehçe: Marcin Mikołajczak
- Portekizce (Brezilya): lucasmz
- Portekizce: jontaix, inkhorn, ssantos
- Romence: Renko
- Rusça: yurtpage, q1011, Andrey
- Slovakça: Pa Di
- İspanyolca: gallegonovato, Manuel-Senpai, Petra Mirelli
- Türkçe: cardpuncher
- Ukraynaca: Fqwe1

Bu çatalda eklenen dizelerin (ve Bulgarca ile Tamilce dillerinin) tam çevirisi Claude ile yapılmıştır ve hata içerebilir: düzeltmeler memnuniyetle karşılanır.

Bildirimler
-----------
- Divested Computing Group, Cisco veya ESET ile bağlantılı değildir
- MaintainTeam, Cisco veya ESET ile bağlantılı değildir
- Hypatia, Cisco veya ESET tarafından desteklenmez veya onaylanmaz

Projeyi destekleyin
-------------------

Uygulama ücretsizdir ve ücretsiz kalacaktır. Beğendiyseniz ve yazarına teşekkür etmek isterseniz [PayPal](https://www.paypal.me/jd02310) ile bağış yapabilirsiniz. Bu tamamen isteğe bağlıdır: bağış, özel bir destek hakkı doğurmaz.
