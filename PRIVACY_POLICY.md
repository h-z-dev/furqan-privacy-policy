# Privacy Policy — FURQAN | فرقان

**Developer:** HZ Dev (`com.hzdev.hzmuslim`)
**Last updated:** 2026-12-30

---

## العربية (Arabic)
- **لا إعلانات، لا تتبع، لا حسابات:** تطبيق **فرقان (FURQAN)** لا يجمع أي بيانات شخصية، ولا يرسل أي بيانات إلى خوادم المطور أو أي طرف ثالث للإعلانات أو التحليلات.
- **الموقع الجغرافي (`ACCESS_COARSE_LOCATION`):** اختياري تماماً، ويُطلب فقط عند الضغط على زر «استعمال موقعي». يُستخدم محلياً داخل الجهاز لحساب مواقيت الصلاة والقبلة ولا يُرسل أبداً عبر الإنترنت.
- **الإنترنت (`INTERNET`):** يُستخدم اختيارياً فقط عند تشغيل **بث تلاوات القرآن الكريم** مباشرة من `mp3quran.net`. كل باقي المزايا (القرآن، التفسير/الترجمات لحفص، الأذكار، المواقيت، القبلة، الأذان، رمضان، السبحة) تعمل أوفلاين 100%.
- **الأذونات الأخرى:**
  - `POST_NOTIFICATIONS`: اختياري، لتنبيهات الصلاة والسحور والإفطار (يُطلب فقط عند التفعيل).
  - `SCHEDULE_EXACT_ALARM`: اختياري، لدقة موعد الأذان.
  - `FOREGROUND_SERVICE_MEDIA_PLAYBACK` / `FOREGROUND_SERVICE` / `WAKE_LOCK`: لتشغيل الأذان المختار والتطبيق مغلق مع زر إيقاف واضح.
  - `RECEIVE_BOOT_COMPLETED`: لإعادة جدولة المنبهات بعد إعادة تشغيل الهاتف.
  - `VIBRATE`: لاهتزاز السبحة والتنبيهات.
  - `ACCESS_NETWORK_STATE`: تضاف تلقائياً من مكتبة AndroidX WorkManager.
- **الأذونات غير المستخدمة:** لا نستخدم `ACCESS_FINE_LOCATION`، ولا `READ_PHONE_STATE`، ولا `USE_FULL_SCREEN_INTENT`، ولا صلاحيات التخزين.
- **التواصل:** hzdev2005@gmail.com

---

## Français (French)
**FURQAN | فرقان** (`HZ Dev`) ne contient ni publicité, ni traqueur, ni compte utilisateur. Aucune donnée personnelle n’est collectée ni transmise.
- **Position approximative (`ACCESS_COARSE_LOCATION`)** : optionnelle, utilisée uniquement localement sur l’appareil pour calculer les horaires de prière et la Qibla.
- **Internet (`INTERNET`)** : utilisé uniquement sur demande pour le streaming audio du Coran via `mp3quran.net`. Toutes les autres fonctions sont 100 % hors ligne.
- **Notifications, alarme exacte, service premier plan `mediaPlayback`, vibration** : utilisés exclusivement pour les alertes de prière, l’adhan choisi et le Tasbih.
- Contact : hzdev2005@gmail.com

---

## English
**FURQAN | فرقان** (`HZ Dev`, `com.hzdev.hzmuslim`) has **no ads, no trackers, no analytics, and no accounts**. We do not collect, store on servers, or share any personal data.
- **Coarse Location (`ACCESS_COARSE_LOCATION`)**: optional, requested only on tap, processed strictly on-device for prayer times and Qibla direction.
- **Internet (`INTERNET`)**: used solely when you stream Quran recitations from `mp3quran.net`. All other features work completely offline.
- **Notifications / Exact Alarm / `mediaPlayback` Foreground Service / Boot / Wake Lock / Vibrate**: used strictly for user-enabled prayer/ramadan alerts, adhan playback with a Stop action, and Tasbih haptics. `ACCESS_NETWORK_STATE` and base `FOREGROUND_SERVICE` are merged automatically by AndroidX WorkManager.
- Contact: hzdev2005@gmail.com
