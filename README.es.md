> [!WARNING]
> ### Este es un fork de la aplicación [original](https://github.com/Divested-Mobile/Hypatia) (abandonada) de DivestOS.
> ### Este repositorio ([Jdont9/Asclepios](https://github.com/Jdont9/Asclepios)) es **Asclépios AV**, mi fork personal de [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), consulte [Cambios en este fork](#cambios-en-este-fork-490).

![Banner](./fastlane/metadata/android/en-US/images/featureGraphic.png)

Asclépios AV
============
_Un fork de [Hypatia](https://github.com/MaintainTeam/Hypatia), creado originalmente por Divested Computing Group._

Descripción general
-------------------
Asclépios AV es un fork de Hypatia, el primer escáner de malware FOSS del mundo para Android. Funciona con bases de datos de firmas al estilo de ClamAV.

<!-- [<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
     alt="Get it on F-Droid"
     height="80">](https://f-droid.org/packages/us.spotco.malwarescanner/) -->
[<img src="./graphics/translation-status.png"
     alt="Estado de las traducciones: 323 cadenas, 28 idiomas, 100 % traducido"
     height="66">](./app/src/main/res)

Otros idiomas: [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [Türkçe](README.tr.md)

Asistencia de IA
----------------

Uso [Claude](https://claude.ai) (el asistente de IA de Anthropic) para escribir y actualizar el código de este fork, y para traducir sus cadenas y sus archivos README. Las traducciones hechas así pueden no haber sido revisadas por hablantes nativos: las correcciones son bienvenidas.

<a id="changes"></a>
Cambios en este fork (4.9.1)
----------------------------
Asclépios AV (id de aplicación `fr.jd.asclepios`) es [mi fork personal](https://github.com/Jdont9/Asclepios) de [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), que a su vez es un fork de la aplicación abandonada [Divested-Mobile/Hypatia](https://github.com/Divested-Mobile/Hypatia). Los APK firmados están en la [página de versiones](https://github.com/Jdont9/Asclepios/releases). En comparación con el `stable` original (3.18):

- **Comprobación de enlaces y actualización manual (4.9.1):** comparta un enlace con Asclépios, o elija *Analizar un enlace* en el menú de la pantalla principal, para comprobar su dominio en la base local (sin permiso de accesibilidad, no se envía nada). Desde el resultado puede abrir la página de VirusTotal del dominio en su navegador. Solo se comprueba el dominio; no se siguen enlaces acortados ni redirecciones. En la pantalla principal, tocar el icono de la casilla de última actualización actualiza las bases de datos, en las redes permitidas en los ajustes de actualización.
- **Indicios de código oculto (4.9.1):** en los archivos APK y en las apps instaladas que no vienen de una tienda conocida se busca código disfrazado de imagen o archivo de datos, y componentes declarados pero ausentes del código DEX (posible empaquetador). Solo suman a la puntuación de riesgo, ya que apps legítimas también usan empaquetadores.
- **Traducciones (todos los idiomas completos):** todas las cadenas de la app están ahora traducidas a los 27 idiomas (afrikáans, árabe, búlgaro, chino simplificado y tradicional, croata, checo, estonio, finés, francés, gallego, alemán, griego, hebreo, indonesio, italiano, japonés, polaco, portugués y portugués de Brasil, rumano, ruso, eslovaco, español, tamil, turco, ucraniano), en lugar de entre 80 y 95 de las 323 cadenas en la mayoría. La insignia de traducciones se genera ahora desde este repositorio (`graphics/translation-status.png`) en lugar del proyecto Weblate del Hypatia original, y se eliminó la insignia de IzzyOnDroid (Hypatia original). El README está disponible en francés, alemán, español, italiano, polaco y turco y se mantiene sincronizado con este.
- **Consulta NSRL en línea (4.9.0, opcional, desactivada por defecto, sin consumo extra de batería):** Ajustes → Avanzado → *Consulta NSRL en línea* pregunta a la API de [HashScanner](https://www.hashscanner.com/api) si un archivo recién detectado figura en el NSRL del NIST (más de 1500 millones de hashes de archivos conocidos), sin nada que importar. Requiere su propia clave de API de HashScanner (basta una cuenta gratuita), guardada cifrada con el Keystore de Android; un botón *Probar* la comprueba. Solo se envía por https el SHA-256 de un archivo que las bases de firmas acaban de señalar (nunca el archivo, y nada en absoluto mientras no se detecte nada). Las respuestas se guardan en el dispositivo para análisis posteriores, un 429 (límite de peticiones o cuota mensual) pausa las consultas un tiempo, y se respeta el ajuste de Tor/Orbot. Una coincidencia **no** pone el archivo en la lista blanca, porque el NSRL solo dice «catalogado», no «seguro»: la detección permanece en la lista y en la notificación, con una línea «Conocido por el NSRL del NIST: …» para ayudarle a decidir. También se corrige el enlace del tutorial NSRL de la aplicación, que no abría el tutorial.
- **Descargas temporales (4.8.2):** la vigilancia de APK omite los archivos de Android que empiezan por `.pending-` durante la descarga, evitando notificaciones prematuras de auditoría APK. El archivo final sigue siendo apto para la auditoría cuando se recibe un evento de archivo; el análisis antivirus en tiempo real no cambia. Los archivos terminados en `.part` o `.crdownload` tampoco se consideran APK instalables.
- **Corrección del número de firmas (4.8.1):** el número de firmas de la pantalla de inicio se cortaba por la derecha (faltaba la última cifra). El texto ahora se reduce automáticamente para caber en su mosaico. Dependencias actualizadas (Android Gradle Plugin 9.5.3, Kotlin coroutines 1.11.0, Guava 33.8.0, BouncyCastle 1.87, commons-io 2.22.0).
- **Auditoría del dispositivo y refuerzo (4.8.0, sin consumo extra de batería):**
  - *Comprobación de la configuración del dispositivo* (Ajustes → Protección, activada por defecto, desactivable): al final de un análisis completo, señala la ausencia de bloqueo de pantalla, la depuración USB o inalámbrica, las opciones de desarrollador, el almacenamiento sin cifrar, un parche de seguridad de más de 6 meses y el DNS privado desactivado, cada uno con un botón hacia el ajuste correspondiente del sistema. Lo ignorado se queda ignorado.
  - *Servicios sensibles activos* (Ajustes → Protección): enumera las apps de terceros que tienen realmente activado un servicio de accesibilidad, el acceso a notificaciones, un administrador del dispositivo, un teclado habilitado, el permiso de superposición o el de «Instalar apps desconocidas». El análisis de riesgo de apps también los tiene en cuenta (declarado **y** activado), lo que detecta los verdaderos troyanos bancarios sin marcar cualquier app que solo declare el permiso.
  - *Vigilancia de actualizaciones* (parte del análisis de riesgo de apps): guarda una pequeña instantánea local de lo que declara cada app instalada y avisa cuando una actualización da a una app un servicio de accesibilidad, un administrador del dispositivo, el acceso a notificaciones, o poderes de SMS, superposición o instalación que no tenía antes. La primera vez solo crea la base de referencia.
  - *Nuevos criterios de riesgo*: compilación depurable, creada para Android anterior a 8.0, tráfico de red sin cifrar permitido explícitamente.
  - *App reforzada*: sin copia de seguridad ni transferencia de sus datos entre dispositivos (`allowBackup` desactivado, reglas de extracción de datos), solo https (http:// se acepta únicamente para servidores de bases `.onion`), capturas de pantalla y vista previa en las apps recientes bloqueadas (desactivable en Avanzado), y los toques se descartan mientras otra app dibuja sobre la lista de amenazas o sus diálogos (anti-tapjacking).
  - *Anti-retroceso de las bases de datos*: el servidor publica ahora un manifiesto firmado (`hypatia-manifest.txt`, más `hypatia-extended-manifest.txt` para la base extendida) con un número de secuencia y el SHA-256 de cada archivo. La app rechaza un manifiesto más antiguo y cualquier archivo de base que no coincida, de modo que no se puede reintroducir un conjunto antiguo pero con firma válida. Una vez que un servidor ha publicado un manifiesto, uno ausente o no válido deja de aceptarse; los servidores que nunca tuvieron uno (servidores personalizados) siguen funcionando.
- **Dominios de phishing (4.7.1):** la base de dominios maliciosos incluye ahora también los dominios de phishing activos de [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database), con el mismo filtrado por lista de permitidos que las demás fuentes adicionales. No hay nada que configurar: el escáner de enlaces y el análisis de URL en archivos los usan en cuanto se actualizan las bases de datos. La app en sí no cambia en esta versión; solo pasa a 4.7.1 para ir a la par con las bases de datos.
- **Detección de stalkerware (4.7.0, activada por defecto):** compara el nombre de paquete y el certificado de firma de las apps instaladas (y de los archivos APK) con una lista firmada con GPG, `hypatia-stalkerware-bloom.bin`, creada por [HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) a partir de los [Stalkerware Indicators](https://github.com/AssoEchap/stalkerware-indicators) de la asociación Echap. El certificado es lo decisivo; un nombre de paquete por sí solo se ignora en las apps del sistema. Actualice las bases de datos una vez para descargar la lista. Antes de desinstalar, la app avisa de que quien instaló el stalkerware podría notar su desaparición y remite a stopstalkerware.org.
- **Análisis de riesgo de apps (4.7.0, activado por defecto, heurístico):** una puntuación calculada a partir de lo que declara el manifiesto (servicio de accesibilidad, administrador del dispositivo, acceso a notificaciones, SMS, superposición, instalación de apps, micrófono, registro de llamadas, contactos, ubicación en segundo plano, acceso a todos los archivos), la ausencia de icono en el lanzador, un origen de instalación desconocido y un firmante distinto del de la app instalada con el mismo nombre. Solo las combinaciones generan una alerta (perfiles de troyano bancario, spyware y control remoto), y cada motivo se detalla en la amenaza. Los datos proceden del PackageManager, el analizador que usa el propio Android, de modo que un manifiesto ofuscado no puede ocultar nada. Se ejecuta al instalar y actualizar, y sobre la lista de apps durante un análisis completo manual.
- **Vigilancia de APK descargados (4.7.0, activada por defecto):** un `.apk` que llega al almacenamiento (fuera de las carpetas privadas `Android/`), normalmente una descarga del navegador, se analiza antes de instalarlo. Una notificación indica si es peligroso o simplemente una app instalable. Los paquetes `.apks`, `.xapk` y `.apkm` se señalan pero no se analizan. Requiere el escáner en tiempo real.
- **Enlaces (4.7.0):** el escáner de enlaces (accesibilidad) y el análisis de URL en archivos usan ahora las mismas reglas: se comprueban el dominio y sus dominios padre (`a.b.evil.co.uk` coincide con `evil.co.uk`), y se consultan las grafías Unicode y punycode (`xn--`). Un dominio que mezcla letras de apariencia similar de varios alfabetos (por ejemplo una «а» cirílica dentro de un nombre latino) se señala como engañoso aunque ninguna lista lo conozca. El texto de la pantalla se pasa ahora a minúsculas con una configuración regional fija: en una configuración turca, «I» pasaba a «ı» y se perdían dominios ASCII.
- **Analizar una carpeta o un archivo (4.6.1):** el menú de la pantalla de inicio tiene dos nuevas entradas, «Analizar una carpeta…» y «Analizar un archivo…». Abren el selector del sistema y analizan solo lo elegido, sin las opciones de análisis de los ajustes. Las carpetas deben estar en el almacenamiento interno o en la SD; un archivo sin ruta real (proveedor en la nube) se analiza desde una copia temporal que luego se elimina.
- **Hora de la actualización automática (4.6.1):** en Ajustes → Actualizaciones → Opciones de actualización automática, el nuevo ajuste «Hora de la actualización» fija la hora del día de la comprobación (para actualizaciones diarias, cada 2 días y semanales; «Cualquier hora» mantiene el comportamiento gestionado por el sistema). La tarea espera a una red permitida y se reprograma tras cada ejecución; Android puede lanzarla algo más tarde (batería, Doze). La tarea también vuelve a comprobar al iniciarse la política de red elegida, de modo que una tarea lanzada por su plazo ya no descarga por datos móviles o roaming en «Solo Wi-Fi». Como recordatorio, para descargar en roaming elija «Cualquier red, incluido el roaming» y, si el Ahorro de datos está activado, permita la app en «Datos sin restricciones».
- **Corrección de compartir y varios archivos (4.6.1):** compartir un archivo solo abría la app sin analizar. El análisis se ejecuta ahora desde la pantalla principal (progreso y resultado allí) y espera a la base de firmas si aún se está cargando tras un arranque en frío. Compartir también acepta varios archivos a la vez (antes solo uno): Compartir → Asclépios AV. Los archivos compartidos se analizan desde copias temporales, que se eliminan todas al terminar (antes solo la primera).
- **Carga de la base de datos (4.5.3):** el estado «Cargando» se libera siempre cuando una carga se cancela o falla, y una base cargada solo en parte ya no cuenta como cargada (se vuelve a cargar).
- **Notificación (4.5.2):** la notificación permanente abre la app al tocarla y vuelve a mostrar el número de firmas (y de archivos analizados), esté en marcha el escáner de enlaces o el escáner en tiempo real.
- **Desplazamiento del registro (4.5.1):** el registro vuelve a poder desplazarse hacia arriba en la pantalla de inicio.
- **Análisis de URL maliciosas en archivos (4.5.0, opcional):** busca direcciones web en los APK (código DEX y recursos de texto) y en archivos de tipo texto, y comprueba su host con la base de dominios maliciosos. Una coincidencia aparece entre las amenazas activas. Requiere el escáner de enlaces (descarga la base de dominios). El manifiesto binario y los recursos de un APK no se leen.
- **Lista de archivos de confianza (4.5.0):** «Ignorar siempre» en una amenaza añade el SHA-256 del archivo a una lista blanca cuyos archivos no se vuelven a señalar. La lista puede importarse desde un archivo de texto con un SHA-256 por línea, consultarse y vaciarse en Ajustes → Avanzado. Una lista blanca en línea de archivos conocidos y seguros (`hypatia-whitelist-sha256-bloom.bin`, el mismo formato Bloom firmado que las demás bases) se descarga y carga con las bases de firmas; puede desactivarse en Ajustes → Actualizaciones.
- **Importación NSRL (4.5.0, opcional, manual):** Ajustes → Avanzado → Lista NSRL importa los SHA-256 de APK de Android conocidos, preparados a partir de la NSRL del NIST, para que nunca se señalen. Consulte [el tutorial](#nsrl).
- **Amenazas activas (4.5.0):** una nueva fila «Amenazas activas» en la pantalla de inicio abre la lista de amenazas aún activas. Cada amenaza muestra por qué se marcó (coincidencia en la base de firmas y tipo de hash, archivo, SHA-256, fecha), con una consulta a VirusTotal y las acciones Eliminar / Desinstalar e Ignorar. Las amenazas siguen listadas hasta que se elimina el archivo, se desinstala la app o se ignora la amenaza.
- **Archivos señuelo anti-ransomware (4.5.0, opcional):** archivos señuelo en Download, Documents, Pictures y DCIM. Si una app modifica, renombra o elimina uno, recibe una alerta y el señuelo se restaura. Solo funciona mientras el escáner en tiempo real está en marcha; un ransomware que ataque solo ciertas extensiones puede ignorar un señuelo `.txt`.
- **Detección de renombrado masivo (4.5.0, opcional):** avisa cuando se añade un sufijo al nombre de al menos 15 archivos en 10 segundos, rasgo típico del ransomware que cifra los archivos en el sitio. Requiere el escáner en tiempo real.
- **Rediseño (4.4.0):** tema rojo (claro y oscuro), una tarjeta de estado con mosaicos de firmas y de última actualización, un botón grande de iniciar / detener análisis y una insignia que indica si la protección en tiempo real está activa. El registro permanece oculto hasta tocar «Mostrar registro».
- **Página de ajustes (4.4.0):** una pantalla de ajustes organizada por categorías (Red, Actualizaciones, Protección, Análisis, Avanzado), accesible con el icono de engranaje, sustituye al menú desplegable. Las opciones de análisis (apps, almacenamiento externo, almacenamiento extraíble, análisis profundo, /system) se conservan ahora entre ejecuciones.
- **Último análisis (4.4.0):** una nueva tarjeta en la pantalla principal muestra la fecha del último análisis completado, su resultado (amenazas detectadas o ninguna) y el número de archivos comprobados.
- **Opciones de actualización automática (4.4.0):** elija la frecuencia (cada 6 h, 12 h, una vez al día, cada 2 días, una vez a la semana) y la red permitida (solo Wi-Fi, Wi-Fi + datos móviles sin roaming, o cualquier red incluido el roaming). El valor por defecto sigue siendo una vez al día por Wi-Fi. Activar las actualizaciones automáticas programa ahora de inmediato una primera comprobación.
- **Animación del análisis (4.4.1):** el escudo de Asclépios gira mientras se ejecuta un análisis (una animación ligera por fotogramas de unos 90 KB).
- **Pantalla de inicio (4.4.1):** la versión de la app aparece bajo el nombre, el mosaico de la última actualización muestra también la hora, la tarjeta principal aprovecha más la altura de la pantalla y el registro usa la misma tipografía que el resto de la app.
- **Fecha de la base de datos (4.3.1):** la pantalla principal muestra la fecha y hora de la última actualización de las bases de datos bajo el número de firmas.
- **Comprobación manual de actualización (4.3.1):** una nueva entrada «Comprobar actualización de la app» (Ajustes → Avanzado) consulta, solo al tocarla (nunca automáticamente), la última versión de este repositorio en GitHub y ofrece abrir la página de la versión.
- **Servidores de bases de datos (4.3.1):** el servidor por defecto es ahora [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) (clave de firma `B93D98077D1C`), los servidores de Maintain Team (Codeberg y espejo de GitHub) siguen disponibles, y el README enumera cada servidor con su clave de firma.
- **Cambio de nombre e identidad:** la app se llama ahora **Asclépios AV**, con el id de aplicación `fr.jd.asclepios`, de modo que puede instalarse junto al Hypatia original sin compartir sus ajustes. Tiene un nuevo icono, se renombró cada «Hypatia» visible en la app, la licencia mostrada en la app se corrigió a AGPL-3.0 (como en `LICENSE`) y se añadió una línea de copyleft para este fork. Se conservan las atribuciones y los créditos originales.

- **Modernización:** se eliminó el obsoleto `AsyncTask` (los análisis y las descargas de bases se ejecutan ahora en un grupo de hilos propio, y los registros y notificaciones se emiten siempre desde el hilo principal); una excepción durante un análisis se registra ahora en lugar de bloquear la app.
- **Objetivo Android 16:** `targetSdk` pasa de 34 a 36, con gestión de los márgenes de ventana de borde a borde, eliminación de la sobrescritura de `onBackPressed()` (Predictive Back) y declaración de `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` en los dos servicios en primer plano.
- **Rotación / pantallas grandes:** se eliminó el bloqueo en vertical, y los cambios de configuración (rotación, cambio de tamaño, plegado) ya no recrean la actividad principal, de modo que el registro se conserva.
- **Traducciones:** traducción francesa completa (faltaban el aviso legal, los nombres de los servidores de bases, el escáner de enlaces y los textos de notificación), textos de notificación (`Domain:` / `File:`) y nombres de servicios movidos a recursos traducibles, e integradas las actualizaciones de Weblate del PR #98 original (bg, de, et, fi, pl, ro, ru).
- **Escáner de enlaces:** la base de dominios se carga ahora automáticamente (tras verificar la firma GPG) cuando el escáner de enlaces la necesita, en lugar de depender del escáner en tiempo real o de un análisis manual (basado en el PR #94 original).
- **Disponibilidad de las bases tras un arranque en frío:** la app restaura ahora su lista de bases al iniciarse, de modo que los análisis manuales y el escáner de enlaces ya no informan de «ninguna base» cuando los archivos ya están en el dispositivo (basado en una corrección del PR #101 original).
- **Análisis root:** una nueva opción «Análisis profundo (root)» (Ajustes → Análisis) calcula los hashes de /system, /vendor, /product, /data (incluidos los datos privados de otras apps) y las demás particiones del sistema mediante una shell root (`su`), con los propios `md5sum`, `sha1sum` y `sha256sum` del dispositivo. Como desde Android 11 las apps solo ven sus propios datos en `/data/data`, la shell se lanza con `su --mount-master` (espacio de nombres de montaje global, como SD Maid), con alternativa a `su` simple y una advertencia. No se instala nada ni se añade ninguna dependencia. Las opciones Sistema / Apps / almacenamiento interno siguen funcionando por su cuenta (sin root, o si se deniega); cuando el análisis root tiene éxito, se omiten porque ya las cubre. Las coincidencias se notifican con las notificaciones habituales, pero eliminar desde la notificación un archivo en una ubicación protegida no es posible sin root.
- **Apps nuevas y actualizadas:** mientras el escáner en tiempo real está en marcha, los APK de las apps que se instalan o actualizan se analizan automáticamente.
- **Comprobaciones de coherencia de las bases:** se rechazan las descargas vacías o truncadas (se conserva el último archivo que funcionaba), se rechazan las bases vacías al cargarlas, y se muestra una advertencia si faltan las firmas de prueba integradas.
- **Flujo de publicación:** al subir una etiqueta `v*` (por ejemplo `v4.5.1`), se compila, firma y publica automáticamente una versión de GitHub desde este repositorio en lugar del de MaintainTeam.
- **Documentación:** el README francés se reescribió para que coincida con el inglés.

No incluido del original: el rediseño de la interfaz del PR #101 (tarjeta de progreso del análisis y lista de amenazas), que los mantenedores pidieron enviar por separado.

<a id="nsrl"></a>
Importar la lista blanca NSRL (opcional)
----------------------------------------

La [NSRL](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl) (National Software Reference Library del NIST) enumera los hashes de una enorme cantidad de archivos de software conocidos, entre ellos apps de Android. Importar los hashes de los **archivos APK** conocidos hace que nunca se señalen. Es totalmente opcional y manual, porque el conjunto de datos es demasiado grande para incluirlo o leerlo en un teléfono: usted prepara un pequeño archivo de texto en un ordenador y luego lo importa.

«Conocido» en la NSRL significa catalogado, no seguro garantizado, y un archivo de confianza prevalece sobre una coincidencia de firma. Impórtela solo si lo acepta.

1. **Descargue** el conjunto *android* (o *android minimal*, más pequeño) desde la página [Current RDS Hash Sets](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds) y descomprímalo en un ordenador. Es una base de datos SQLite que puede alcanzar **decenas de gigabytes** descomprimida. Lea el `README` del conjunto y la [documentación RDSv3](https://s3.amazonaws.com/rds.nsrl.nist.gov/RDS/RDSv3_Docs/RDSv3.pdf).
2. **Instale** la herramienta de línea de comandos [`sqlite3`](https://www.sqlite.org/download.html) y compruebe la tabla: `sqlite3 -readonly RDS_android.db ".schema FILE"` debería mostrar las columnas `sha256` y `file_name`.
3. **Exporte** los SHA-256 de los archivos APK únicamente (la app calcula el hash de archivos completos, así que solo sirven las entradas que son APK). En una base grande puede tardar un rato:

   ```
   sqlite3 -readonly RDS_android.db "SELECT DISTINCT lower(sha256) FROM FILE WHERE lower(file_name) LIKE '%.apk';" > nsrl-apk.sha256
   ```

4. **Compruebe** el resultado: un hash de 64 caracteres por línea. La app conserva como máximo **3 000 000** de huellas (8 bytes de memoria cada una).
5. **Copie** `nsrl-apk.sha256` en el teléfono. En la app, abra **Ajustes → Avanzado → Lista NSRL (importación manual) → Importar…** y elija el archivo. Una nueva importación reemplaza la anterior, y **Quitar** la elimina.

Sirve cualquier archivo de texto con hashes hexadecimales de 64 caracteres (listas simples, CSV, exportaciones con comillas). Para una lista propia, use en su lugar **Ajustes → Avanzado → Archivos de confianza → Importar…**.

**Consulta en línea en lugar de importar (4.9.0).** Si prefiere no preparar un archivo, use en su lugar **Ajustes → Avanzado → Consulta NSRL en línea**: introduzca una clave de API de [HashScanner](https://www.hashscanner.com/register) (cuenta gratuita), toque **Probar**, lea el aviso de privacidad y active la opción. Cuando se detecta un archivo, su SHA-256 (nunca el archivo) se envía por https a `api.hashscanner.com`, que ve su dirección IP y su clave; en caso contrario no se envía nada. Cada plan tiene sus propios límites (vea [sus precios](https://www.hashscanner.com/pricing)); como solo se consultan las detecciones y las respuestas se guardan, el número de peticiones es bajo. A diferencia de la importación manual, una coincidencia no oculta la detección: solo le añade una nota.

Características
---------------
- Impacto casi nulo en la batería: nunca notará ningún impacto en la batería
- Extremadamente rápida: puede analizar archivos pequeños (1 MB) en <20 ms, e incluso archivos grandes (40 MB) en 1000 ms.
- Eficiente en memoria: con las bases de datos por defecto activadas usa menos de 120 MB.
- Análisis normal: permite elegir /system, almacenamiento interno, almacenamiento externo y apps instaladas
- Escáner en tiempo real: puede detectar malware en tiempo real al escribir/renombrar en el almacenamiento interno, y analiza las apps cuando se instalan o actualizan
- Totalmente sin conexión por defecto: Internet solo se usa para descargar las bases de firmas, los archivos nunca salen de su dispositivo (la consulta NSRL en línea, opcional y desactivada por defecto, envía solo el SHA-256 de un archivo recién detectado, nunca el archivo)
- Actualizaciones automáticas de bases de datos opcionales: frecuencia configurable (de 6 h a una vez por semana) y red (solo Wi-Fi por defecto, datos móviles opcionales), descarga solo si el servidor tiene un archivo más reciente (HTTP 304)
- Persistencia: se reinicia automáticamente al arrancar/actualizar
- Dependencias mínimas: la app solo usa bibliotecas cuando es necesario
- Las bases de firmas pueden activarse/desactivarse a petición del usuario


Servidores de bases de datos y claves de firma
----------------------------------------------
Por defecto, Asclépios AV descarga sus bases de datos de [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases). Para cambiar a otro servidor, abra Ajustes (icono de engranaje arriba a la derecha de la pantalla principal) y luego `Red` → `Reemplazar servidor de bases de datos`. La clave de firma correspondiente se aplica automáticamente; un servidor personalizado necesita que se introduzca su clave manualmente en `Avanzado` → `Clave de firma de la base de datos`.

| Servidor (nombre en la app) | URL | Clave de firma |
|---|---|---|
| **Servidor principal** (por defecto, Jdont9) | https://jdont9.github.io/HypatiaDatabases/ | `B93D98077D1C` |
| Servidor de Maintain Team (Codeberg) | https://maintainteam.codeberg.page/HypatiaDatabases/ | `5298C0C0C3E73288` |
| Espejo del servidor de Maintain Team (GitHub) | https://maintainteam.github.io/HypatiaDatabases/ | `5298C0C0C3E73288` |
| AXP.OS | https://lav.axpos.org/db/ | `14C17E7F99EABF3F` |

Fuentes: [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) · [MaintainTeam/HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) · [Espejo de Codeberg](https://codeberg.org/MaintainTeam/HypatiaDatabases)

Solución de problemas
---------------------
- **La app se cierra y falla mucho:**
Lo primero que hay que comprobar es si tiene activadas las bases de datos extendidas. Las bases extendidas requieren más RAM (8 GB) y, ocasionalmente, pueden hacer que la app falle mucho.
- **No se pueden descargar las bases de datos:**
Si ocurre, pruebe a abrir Ajustes (icono de engranaje arriba a la derecha de la pantalla principal) y toque `Reemplazar servidor de bases de datos` en `Red`. Esto usa una base espejo por si la principal no está disponible.
- **Hay falsos positivos:**
Esto ocurre ocasionalmente por la naturaleza de los filtros Bloom. Si cree que hay un falso positivo, primero vuelva a analizar. A veces eso lo corrige. Y si sigue apareciendo un falso positivo, suba el archivo a [VirusTotal](https://www.virustotal.com/gui/home/upload), que le dirá si realmente es un falso positivo o más bien un malware.
- **Las bases de datos se recargan de vez en cuando («Cargando bases de datos» vuelve a aparecer):**
Las bases de datos se mantienen en memoria y son grandes. Cuando Android tiene poca memoria o restringe la app en segundo plano, puede detener el proceso de la app, y las bases deben volver a cargarse la próxima vez que se inicie el escáner en tiempo real, el escáner de enlaces, una actualización automática o la propia app. Es normal y no se puede evitar del todo. Para reducirlo, desactive la optimización de batería para la app (Ajustes de Android → Apps → Asclépios AV → Batería → Sin restricciones / No optimizar), deje en marcha el escáner en tiempo real y evite las bases extendidas en dispositivos con poca RAM. También se recargan tras una actualización real de las bases. Desde 4.5.3, la app ya no se queda atascada en «Cargando» tras una carga cancelada o fallida.

Información del APK y seguridad
-------------------------------

Las versiones debug, release y nightly se compilan con GitHub Actions. Puede comprobar el aviso de suma de verificación en las Release Actions o el archivo checksum.txt de las versiones para compararlo con el de la aplicación.

Las versiones de este fork (Asclépios AV) están firmadas con una clave cuya huella de certificado SHA-256 es:
```
6D:D9:76:DD:3E:77:AF:FE:AB:CF:03:3B:B6:AC:3E:07:B8:53:31:D1:EC:60:1F:F0:27:78:CA:EF:73:EE:C1:B6
```
Compruebe un APK con `apksigner verify --print-certs`. Estas versiones no actualizan el Hypatia original (id de aplicación y clave de firma distintos).

A modo de referencia, esta es la huella SHA de la clave de firma del Hypatia original, usada por las versiones oficiales de MaintainTeam:
```
1B:00:8D:64:BB:95:AB:47:74:D6:8B:87:F2:2B:8B:E9:A2:72:F4:92:4D:F5:20:29:D7:E6:18:38:35:D9:18:CC
```

Detalles técnicos
-----------------
- Las bases de firmas tienen el formato de objeto BloomFilter serializado de Guava
- Las bases de firmas no se vuelven a descargar si el archivo no ha cambiado en el servidor (304 not modified)
- Una tarea opcional de JobScheduler (cada 6 h a una vez por semana, una vez al día por defecto; solo Wi-Fi por defecto, datos móviles opcionales) busca bases más recientes y las descarga cuando existen
- Las firmas se almacenan con BloomFilters para búsquedas en O(k)
- A los archivos se les calculan los hashes MD5/SHA-1/SHA-256 en una sola pasada
- El escáner en tiempo real es multihilo y usará la mitad del número de núcleos del dispositivo para analizar varios archivos de forma asíncrona
- El análisis en tiempo real se basa en un FileObserver recursivo
- Los análisis y las descargas se ejecutan en un grupo de hilos propio (sin el obsoleto `AsyncTask`); los registros y notificaciones se emiten siempre desde el hilo principal

Permisos
--------
- `ACCESS_NETWORK_STATE`: comprueba si hay una red disponible antes de actualizar las bases de datos.
- `FOREGROUND_SERVICE` y `FOREGROUND_SERVICE_SPECIAL_USE`: usados para el análisis en tiempo real.
- `INTERNET`: descargar y actualizar las bases de datos, y la consulta NSRL en línea opcional.
- `MANAGE_EXTERNAL_STORAGE`: usado para leer archivos maliciosos al analizar y para eliminar archivos infectados.
- `WRITE_EXTERNAL_STORAGE` y `READ_EXTERNAL_STORAGE`: usados para analizar y eliminar archivos infectados en versiones antiguas de Android.
- `QUERY_ALL_PACKAGES`: usado para analizar apps maliciosas.
- `RECEIVE_BOOT_COMPLETED`: reinicia la app al reiniciar el dispositivo.
- `REQUEST_DELETE_PACKAGES`: usado para eliminar apps infectadas.
- `POST_NOTIFICATIONS`: notificaciones.
- `WAKE_LOCK`: mantiene el teléfono despierto durante el análisis para evitar que el proceso se cierre.
- `ACCESIBILITY_SERVICE`: usado para que el escáner de enlaces lea la pantalla y busque dominios maliciosos.
- `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`: necesario para las declaraciones de receptores en Android.

Compilación
-----------
Compilar la app es similar a la mayoría de las apps de Android, pero si desea sincronizar la app en Android Studio, puede que tenga que añadir lo siguiente a [metadata-verification.xml](https://github.com/MaintainTeam/Hypatia/blob/stable/gradle/verification-metadata.xml):
```xml
      <trusted-artifacts>
         <trust file=".*-javadoc[.]jar" regex="true"/>
         <trust file=".*-sources[.]jar" regex="true"/>
      </trusted-artifacts>
```

Objetivos
---------
- Ser rápida
- No devorar la batería
- Usar los permisos mínimos
- Usar bibliotecas solo cuando sea necesario

Créditos
--------
- ClamAV por las bases de datos (GPLv2)
- ESET por bases de datos adicionales (BSD 2-Clause)
- Nex (@botherder) por bases de datos adicionales (CC BY-SA 4.0)
- Amnistía Internacional por bases de datos adicionales (CC BY 2.0)
- Echap por bases de datos adicionales (CC BY 4.0)
- MalwareBazaar por bases de datos adicionales (CC0)
- HashScanner por la API de la consulta NSRL en línea opcional
- RecursiveFileObserver.java (GPL-3.0-or-later): Daniel Gultsch, ownCloud Inc., Bartek Przybylski
- GPGDetachedSignatureVerifier.java (GPL-2.0-or-later): Federico Fissore, Arduino LLC
- Petra Mirelli por el banner de la app/gráfico de funciones y varios retoques.
- @eloitor: trabajo de traducciones
- Iconos: Google/Android/AOSP, licencia: Apache 2.0, https://google.github.io/material-design-icons/

Traducciones
------------
- Afrikáans: Oswald van Ginkel
- Árabe: abdelbasset jabrane, ABDO GM
- Chino (simplificado): Sdarfeesh, Crit, 大王叫我来巡山
- Chino (escritura han tradicional): 張可揚
- Croata: lukapiplica
- Checo: Fjuro
- Estonio: Priit Jõerüüt
- Finés: huuhaa, Ricky Tigg
- Francés: cardpuncher, Jean-Luc Tibaux, Petra Mirelli, thraex
- Hebreo: elid34
- Gallego: ghose, josé m
- Alemán: thereisnoanderson, Balthazar1234, Petra Mirelli, Ettore Atalan
- Griego: Dimitris Vagiakakos
- Indonesio: Adrien N
- Italiano: Tommaso Fonda, srccrow, Petra Mirelli, Dark Space
- Japonés: honyaku
- Polaco: Marcin Mikołajczak
- Portugués (Brasil): lucasmz
- Portugués: jontaix, inkhorn, ssantos
- Rumano: Renko
- Ruso: yurtpage, q1011, Andrey
- Eslovaco: Pa Di
- Español: gallegonovato, Manuel-Senpai, Petra Mirelli
- Turco: cardpuncher
- Ucraniano: Fqwe1

La traducción completa de las cadenas añadidas en este fork (y de los idiomas búlgaro y tamil) se hizo con Claude y puede contener errores: las correcciones son bienvenidas.

Avisos
------
- Divested Computing Group no está afiliado a Cisco ni a ESET
- MaintainTeam no está afiliado a Cisco ni a ESET
- Hypatia no está patrocinado ni respaldado por Cisco ni por ESET

Apoyar el proyecto
------------------

La app es gratuita y seguirá siéndolo. Si le gusta y quiere agradecérselo a su autor, puede donar a través de [PayPal](https://www.paypal.me/jd02310). Es totalmente opcional: una donación no da derecho a ningún soporte particular.
