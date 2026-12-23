# ♞ Kaos Satrancı

**İnsan rakipleri en zor durumda bırakan psikolojik & taktik satranç analiz tahtası ve oyun motoru.**

> *Temel amacı her zaman objektif olarak "en doğru" hamleyi değil; karşındakinin bir **insan** olduğunu varsayarak onu en fazla hata yapmaya zorlayacak, en keskin ve savunması en zor hamleyi bulmaktır.*

🌐 **Canlı Demo (GitHub Pages):** [https://kayra2301.github.io/kaos-satranci/](https://kayra2301.github.io/kaos-satranci/)

![Kaos Satrancı Analiz Görünümü](assets/preview-analysis.png)

---

## ✨ Neden Kaos Satrancı?

Klasik satranç motorları rakibin de bir motor gibi kusursuz savunma yapacağını varsayar. Oysa insan rakipler:
- Açıkta veya cazip görünen taşlara (**zehirli yemlere**) atlamaya meyillidir,
- Pasif geri çekilmeleri ve tek-hamlelik şah manevralarını baskı altında kaçırır,
- Karmaşık, vezirlerin tahtada kaldığı ve şah güvenliğinin sarsıldığı pozisyonlarda çok daha fazla hata yapar.

**Kaos Satrancı**, tamamen tarayıcı içinde (sıfır kurulum, tek HTML dosyası, harici kütüphanesiz) çalışan özel bir **Kaos Motoru v2** ile hem analiz tahtası hem de süreli maç yapabileceğin bir rakip sunar.

---

## 🧠 Kaos Motoru v2 — Teknik Mimari

- **0x88 Tahta & Web Worker Motoru**: Ana iş parçacığını dondurmadan arka planda çalışır (modern tarayıcılarda **~1M+ düğüm/sn**, birkaç saniyede 12–15 derinlik).
- **SEE (Static Exchange Evaluation)**: X-ray destekli statik değişim analiziyle hem gerçek taş fedalarını hem de tahtanın başka yerinde bilinçli bırakılan **karşı saldırı / ihmal fedalarını** tespit eder.
- **Boltzmann İnsan Rakip Simülasyonu (`1200` / `1700` / `2200` ELO)**: Rakibin tüm yasal yanıtları için sığ/sezgisel insan algısı ile derin motor gerçeğini karşılaştırır ve beklenen insan hata kaybını hesaplar.
- **Somut Tuzak & 2 Hamle İleri Devam Çıkarımı**: Rakibin düşebileceği en cazip tuzağı, tahmini düşme olasılığını ve bizim ceza varyantımızı (`…Bxd8 → Bxf2+ Ke2 Bg4#`) doğrudan çıkarıp kartta ve tahtada oklarla gösterir.
- **Çamur (Swindle) Modu**: Kayıp pozisyonlarda oyunu karmaşıklaştıracak son şans tuzaklarına otomatik ağırlık verir; zorunlu mat varsa matı asla bozmaz.

### Kaos Stilleri

| Stil | Tolerans | Karakter |
| :--- | :---: | :--- |
| **Zehir** | `±0.68` piyon | Objektif çizgiden az sapar; sinsi, ince tek-hamle tuzaklarını seçer. |
| **Dengeli** | `±1.28` piyon | Feda, tuzak, şah baskısı ve pozisyon keskinliğini dengeler. |
| **Tal** | `±2.25` piyon | Mikhail Tal ruhu: vahşi fedalar, şah saldırıları ve maksimum karmaşa. |

---

## 🎮 Özellikler

- **Analiz Tahtası**: Top 3 Kaos önerisi, `0–100` İnsan Zorluk Endeksi, objektif en iyi hamle karşılaştırması, öneri kartı üzerine gelince tahtada tuzak + ceza okları önizlemesi, **⚡ Şimdi Karar Ver (`Space`)** tuşu ve **↗ Oklar (`A`)** gizleme/gösterme.
- **Bota Karşı Süreli Maçlar**: `∞ Sınırsız`, `1+0`, `1+1`, `2+1`, `3+0`, `3+2`, `5+0`, `5+3`, `10+0`, `10+5` ve **⚙ Özel** zaman kontrolleri; dijital saatler, <20 sn onda bir saniye gösterimi ve süreli maçlarda adil **otomatik bot süre yönetimi**.
- **Çoklu Premove & Karşı Yeme Premove'u**: Bot düşünürken 2–3+ hamle ileriye kadar (kendi taşının üstüne karşı yeme dahil) premove kuyruğu oluşturma; numaralı oklar, hayalet taş önizlemesi ve geçersiz hamlede otomatik durma (`Sağ tık` veya `Esc` ile iptal).
- **Tam Satranç Stüdyosu**: Etkileşimli değerlendirme grafiği, 2 sütunlu notasyon, **PGN & FEN İçe/Dışa Aktarma**, **Pozisyon Oluşturucu**, hazır **Ünlü Kaos Pozisyonları** (Legal Matı, Kızarmış Ciğer, Stafford Vezir Fedası, Yunan Hediyesi, Traxler, Najdorf, Şah Gambiti), sağ tık kare/ok çizimleri, Web Audio API hamle sesleri, Koyu/Açık tema ve 4 tahta paleti.

![Bota Karşı Süreli Maç ve Çoklu Premove](assets/preview-timed-premove.png)

---

## 🚀 Kurulum & Çalıştırma

Hiçbir derleme, paket yöneticisi veya sunucu gerekmez:

1. Canlı olarak oynamak için [GitHub Pages bağlantısını](https://kayra2301.github.io/kaos-satranci/) açın, **veya**
2. `index.html` dosyasını indirip doğrudan tarayıcınızda çift tıklayarak çalıştırın (tamamen çevrimdışı çalışır).

## ⌨️ Kısayollar

- `←` / `→` : Önceki / Sonraki hamle
- `Home` / `End` : Başlangıç / Son hamle
- `F` : Tahtayı çevir
- `A` : Tavsiye oklarını aç / kapat
- `Space` : Analiz modunda hemen karar ver / tekrar tara
- `Esc` / `Sağ Tık` : Sıradaki premove kuyruğunu iptal et (Analiz modunda sağ tık ile kare vurgula / ok çiz)

---

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
