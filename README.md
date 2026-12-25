# NOVA AI

API anahtarı gerektirmez, geliştiriciye ücret çıkarmaz.

## İki çalışma şekli
- **Cihazda (varsayılan):** Model kullanıcının cihazında çalışır. Kota ve ücret yok. WebGPU destekli tarayıcı gerekir. İlk açılışta yüzlerce MB - 1 GB+ indirir (Wi-Fi kullanın). Küçük modeller Gemini/ChatGPT kadar iyi değildir; Türkçede hata yapabilir. Zayıf telefonlarda sekme kapanabilir.
- **Bulut (Puter.js):** Daha güçlü. Kullanıcı ilk seferde Puter'a giriş yapar; kendi aylık ücretsiz hakkını kullanır. SINIRSIZ DEĞİLDİR. Şartlar Puter tarafından değiştirilebilir.

## Yayınlama
index.html dosyasını HTTPS üzerinde yayınlayın (ör. GitHub Pages). file:// ile açmayın.

## Limitler ve ödeme
- 3 saatte 30 mesaj, 10 görsel, 5 video. Görsel/video Puter üzerinden çalışır.
- Sayaç tarayıcıda tutulur; bilgili bir kullanıcı sıfırlayabilir. Sağlam koruma sunucu ister.
- Ödeme BAĞLI DEĞİL. Android sarmalayıcı, Google Play Billing kullanan `window.NovaBilling` nesnesini sağlamalı:
  `isPremium()` (aktif abonelik varsa true) ve `buy()` (satın alır ve onaylar/acknowledge eder).
