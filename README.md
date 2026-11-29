# RF Survey — Android

تطبيق مسح تغطية داخلي للجوال: مخطط، خريطة حرارية، عربي وإنجليزي.
Indoor coverage survey app: floor plan, heatmap, Arabic and English.

## ماذا يقرأ / What it reads

| الوضع / Mode | المصدر / Source | القيم / Values |
|---|---|---|
| LTE (افتراضي) | مودم الجوال / phone modem (TelephonyManager) | Tech, RSRP, RSRQ, SINR, PCI, ARFCN, Band, Cell ID, neighbours |
| LTE | شريحة Wi‑Fi / Wi‑Fi chip | RSSI, SSID, BSSID, MHz, link speed |
| QoS | الشبكة الحقيقية / real network | Latency, Jitter, Packet loss, Download (Mbps) |
| TETRA | إدخال يدوي من جهاز TETRA / manual from a TETRA radio | RSSI, C1, Cell/LA, Channel |
| RF | إدخال يدوي أو محاكاة / manual or simulated | RSRP, SINR, RSSI, PCI |

الجوال لا يحتوي على راديو TETRA، لذلك قراءات TETRA تُدخل من جهاز TETRA في وضع الهندسة.
Phones have no TETRA radio, so TETRA readings are entered from a TETRA radio in engineering mode.

## البناء / Build

**الطريقة 1 — GitHub (بدون تثبيت شيء):**
1. أنشئ مستودعًا جديدًا على GitHub وارفع محتوى هذا المجلد.
2. افتح تبويب **Actions** ← **Build APK** ← انتظر انتهاء البناء (حوالي 5 دقائق).
3. نزّل `RFSurvey-apk` من أسفل صفحة البناء، وفيه `app-debug.apk`.
4. انقله للجوال وثبّته (اسمح بالتثبيت من مصادر غير معروفة).

**Option 1 — GitHub:** push this folder to a new repo → Actions → *Build APK* → download the `RFSurvey-apk` artifact → install `app-debug.apk`.

**الطريقة 2 — Android Studio:** File ← Open ← اختر هذا المجلد ← انتظر المزامنة ← Run.
**Option 2 — Android Studio:** File → Open this folder → let Gradle sync → Run on a connected phone.

## ملاحظات / Notes

- عند أول فتح، امنح صلاحية الموقع وفعّل خدمة الموقع؛ أندرويد يشترطها لقراءة الخلايا وWi‑Fi.
  Grant location permission and keep Location on; Android requires it for cell and Wi‑Fi info.
- القراءات تتحدث كل ثانيتين تقريبًا. استخدم الجوال نفسه في المسح كله، وثبّت طريقة الإمساك به.
  Readings refresh about every 2 s. Use the same phone for a whole survey and hold it the same way.
- قياس QoS يستخدم `gstatic.com/generate_204` للاستجابة و`speed.cloudflare.com` للتنزيل (حوالي 5 MB لكل قياس كامل).
  QoS uses `gstatic.com/generate_204` for latency and `speed.cloudflare.com` for download (~5 MB per full test).
- CSV ولقطة التقرير تُحفظ في `Downloads/RFSurvey` (Android 10+) وتفتح نافذة المشاركة.
  CSV and snapshots are saved to `Downloads/RFSurvey` (Android 10+) and open the share sheet.
- الواجهة في `app/src/main/assets/index.html`؛ نفس الملف يعمل في المتصفح بدون قراءات المودم.
  The UI lives in `app/src/main/assets/index.html`; the same file runs in a browser without modem readings.
