# Proje 29 – QR prototip v3

## Nerede ne var
- `app/index.html`: telefonda çalışan web uygulaması v3 (QR okuma, 12 kart ekranı, kontrol soruları, karar özeti, geri çekme, yedek mod, sesli okuma, TR/EN, JSON log)
- `app/html5-qrcode.min.js`: QR okuma kütüphanesi (Apache 2.0, lisansı yanında)
- `prototip_app.zip`: GitHub Pages'e yüklenecek dosyalar (bu BENIOKU dahil)
- `../progress2/kartlar/`: senaryo A ve B için İngilizce kart setleri (`cards_A_en.pdf`, `cards_B_en.pdf`), önizlemeler ve üretim kaynağı (`kaynak/`)
- `../progress2/mockup/`: kart + telefon mockup görselleri
- `eski/`: v1/v2 uygulama ve eski (senaryosuz) kartlar. Kullanmayın, sadece arşiv.

## Telefonda çalıştırma (10 dk)
Kamera yalnızca HTTPS altında açılır. Claude artifact önizlemesinde kamera izni yok, orada sadece yedek mod çalışır. Bu yüzden çalışma için GitHub Pages:
1. GitHub'da yeni bir public repo açın (ör. `p29-prototip`).
2. `prototip_app.zip` içindeki dosyaları repoya yükleyin (Add file › Upload files).
3. Settings › Pages › Branch: `main`, klasör `/ (root)` › Save.
4. 1-2 dakika sonra `https://<kullanıcı-adı>.github.io/p29-prototip/` adresini telefonda açın.
5. Katılımcı kodu ve senaryoyu girin, "Scan a card"a basın, kamera iznini verin, basılı kartı okutun.

## Kart baskısı
- A4, **"Gerçek boyut / %100"** ile basın ("Sayfaya sığdır" kartları küçültür). Basılı QR kenarı 40 mm olmalı, cetvelle kontrol edin.
- Mat, 250–300 g/m² kartona; her A4'te 4 kart var, kesikli çizgilerden kesin.
- A ve B setlerini karıştırmayın: her kartın üstünde "Scenario A/B" yazıyor ve QR kodu da senaryo harfini taşıyor (ör. `A-TOPIC-RISKS`). Yanlış destedeki kart okutulursa uygulama uyarır.
- Baskıdan önce bir sayfa deneme basıp iki farklı telefonla 15–20 cm'den okutun.

## Doldurulacak yer tutucular (kart + uygulama + onam formu aynı olmalı)
- `[e-mail address]`: ekip iletişim adresi
- `[deletion date]`: verilerin en geç silineceği tarih
- `[analysis date]`: analizin başlayacağı, bundan sonra geri çekilen verinin grup sonuçlarından çıkarılamadığı tarih
Uygulamada bunlar `index.html` başındaki `CONTACT_EMAIL`, `DELETE_BY`, `WITHDRAW_DEADLINE` sabitleri. Kartlarda `kaynak/content.py` içinde; değiştirince `python3 build.py v3 <çıktı klasörü>` ile yeniden üretilir.

## Notlar
- QR kodlarda yalnızca senaryo + kart kimliği var; telefonun kendi kamera uygulaması bir siteye yönlendirmez, okutma uygulamanın içinden yapılır.
- 24 QR kodun hepsi hem OpenCV hem de uygulamanın kendi kütüphanesiyle test edildi.
- Hiçbir veri sunucuya gitmez; log yalnızca tarayıcıda tutulur ve "Researcher panel"den JSON olarak indirilir.
