# IP Camera Grow (APK)

Build di [Android IP Camera](https://github.com/DigitallyRefined/android-ip-camera)
(licenza MIT, vedi `LICENSE`) con due modifiche:

- flash sempre spento;
- raddrizzamento prospettico: pulsante "Raddrizza" nella pagina web, si toccano
  i 4 angoli di un rettangolo; vale per MJPEG e foto, resta salvato nell'app.

Versioni:

- **0.21.0-grow2** (id `com.longcheertel.fasttest`): su alcuni Xiaomi/Redmi (MIUI) le
  fotocamere secondarie, come il grandangolo, sono date solo alle app di una lista
  (`vendor.camera.aux.packagelist.ext`); con questo id l'app vede anche quelle. Controlla
  prima con `adb shell getprop | grep aux` e `adb shell pm list packages` che il nome sia
  nella lista del tuo telefono e non sia già usato da un'app installata.
- **0.21.0-grow1** (id `…androidipcamera.grow`): per tutti gli altri telefoni.

Entrambe si installano accanto all'app originale. Dopo l'installazione controlla
l'impostazione *Enable Authentication*: accesa senza utente e password rifiuta tutte le connessioni.

L'APK è nelle [Release](../../releases). Build di debug, non firmata per il Play Store.
