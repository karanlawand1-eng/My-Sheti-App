# शेती मास्टर (Sheti Master) — मराठी शेती व पीक जीवनचक्र व्यवस्थापन ॲप

भाजीपाला, फुलपीक किंवा नगदी पिकांच्या लागवडीपासून ते मार्केटमधील पेमेंट हातात पडेपर्यंत संपूर्ण नियोजन, खर्च, मजूर, गोदाम स्टॉक, फवारणी डोस कॅल्क्युलेटर, पावसामुळे स्मार्ट रिशेड्यूल, फोटो डायरी आणि १-क्लिक WhatsApp रिमाइंडरसाठी पूर्णपणे ऑफलाईन-फर्स्ट (Offline-First) सिंगल-फाईल वेब ॲप व Android APK प्रोजेक्ट.

## या रिपॉझिटरीमधील फाईल्स
- `index.html` — संपूर्ण मराठी ॲप (HTML + CSS + JS, IndexedDB स्टोरेज)
- `manifest.json` — PWA वेब ॲप माहिती
- `sw.js` — ऑफलाईन कॅशे Service Worker (IndexedDB डेटा सुरक्षित राहतो)
- `icon-192.png`, `icon-512.png`, `icon.svg` — ॲपचे आयकॉन्स
- `package.json` व `capacitor.config.json` — Capacitor Android APK सेटिंग्ज
- `.github/workflows/build-apk.yml` — GitHub Actions वरून आपोआप Android APK बिल्ड करण्यासाठी
- `export/` — भविष्यातील रिलीज APK बॅकअपसाठी फोल्डर

## १. लाईव्ह वेब लिंक सुरू करणे (GitHub Pages)
1. GitHub वर नवीन रेपो तयार करा (उदा. `sheti-app`, Public निवडा).
2. या फोल्डरमधील सर्व फाईल्स **Add file → Upload files** ने अपलोड करा.
3. रेपोमध्ये **Settings → Pages** वर जा → **Source**: `Deploy from a branch`, **Branch**: `main`, फोल्डर: `/ (root)` → **Save**.
4. १–२ मिनिटांत तुमची HTTPS लिंक तयार होईल: `https://<username>.github.io/sheti-app/`

> **महत्त्वाचे:** मोबाईलवरून Upload करताना `.github` हा लपलेला (hidden) फोल्डर सुटल्यास GitHub मध्ये **Add file → Create new file** दाबून फाईलचे नाव `.github/workflows/build-apk.yml` असे टाका आणि त्यातील मजकूर पेस्ट करून Commit करा.

## २. लॅपटॉपशिवाय मोफत Android APK डाउनलोड करणे (GitHub Actions)
1. `.github/workflows/build-apk.yml` अपलोड/Commit होताच रेपोच्या **Actions** टॅबमध्ये जा.
2. **`Build Sheti Master Android APK`** वर क्लिक करा (किंवा **Run workflow** दाबा).
3. बिल्ड हिरवा (Success) झाल्यावर खाली **Artifacts** मधून **`sheti-master-debug-apk`** डाउनलोड करून Unzip करा आणि मोबाईलमध्ये `app-debug.apk` इन्स्टॉल करा.

## ३. डीफॉल्ट PIN लॉगिन
- **मालक (Super Admin):** `1234` (सेटिंग्जमधून बदलता येतो)
- **मुकादम / कामगार (Staff):** `0000` (फक्त आजची कामे, पाणी/फवारणी, डोस कॅल्क्युलेटर व मजूर हजेरी दिसते)

## ४. डेटा सुरक्षितता व अपडेट सूचना
- सर्व माहिती व कॉम्प्रेस केलेले फोटो मोबाईलच्या **IndexedDB (`ShetiMasterDB`)** मध्ये जतन होतात.
- नवीन APK किंवा वेब अपडेट करताना `appId` (`com.shetimaster.app`) बदलू नका; म्हणजे जुना डेटा सुरक्षित राहतो.
- दर आठवड्याला **अहवाल व सेटिंग्ज → JSON बॅकअप डाउनलोड करा** या बटणाने बॅकअप जतन करून ठेवा.
