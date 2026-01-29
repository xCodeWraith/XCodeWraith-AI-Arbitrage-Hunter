# 🌏 XCodeWraith: AI Arbitrage Hunter
> **Yapay Zeka Destekli Gerçek Zamanlı Kripto Arbitraj Analiz Sistemi**

![n8n](https://img.shields.io/badge/Workflow-n8n-FF6B6B?style=for-the-badge&logo=n8n) ![AI](https://img.shields.io/badge/Zeka-GPT--4o-412991?style=for-the-badge&logo=openai) ![Durum](https://img.shields.io/badge/Durum-Aktif-success?style=for-the-badge)

Bitcoin'in Global piyasalar (Binance) ve Kore piyasaları (Upbit) arasındaki fiyat farkını izleyen kurumsal seviyede bir otomasyon sistemidir. Bu sistem sadece fiyatları takip etmekle kalmaz; işlem ücretleri ve döviz kurlarını hesaba katarak gerçek karlılığı hesaplayan bir AI Finans Analisti gibi çalışır.

---

## ✨ Öne Çıkan Özellikler

*   **⚡ Çift Borsa İzleme**: **Binance (Global)** ve **Upbit (Kore)** borsalarından eş zamanlı, saniyelik fiyat verisi çeker.
*   **💱 Canlı Forex Motoru**: Çapraz kur hesaplamalarının kusursuz olması için canlı **USD/KRW** döviz kurlarını entegre eder.
*   **🧠 AI Finans Analisti**: Fiyat makasını (**GPT-4o** kullanarak) sadece bir sayı olarak değil, işlem ücretleri ve piyasa koşullarını gözeterek gerçek bir ticaret fırsatı olarak analiz eder.
*   **📧 Akıllı Raporlama**: Sadece analiz tamamlandığında size temiz, formatlanmış bir yönetici özeti (Executive Summary) e-postası gönderir.

---

## 🛠️ Nasıl Çalışır?

1.  **Tetikleyici (⏱️ Zamanlama)**: Sistem otomatik olarak her 30 dakikada bir çalışır (özelleştirilebilir).
2.  **Veri Toplama (📡 API)**: 
    *   Binance'ten `BTC/USDT` verisini çeker.
    *   Upbit'ten `BTC/KRW` verisini çeker.
    *   Canlı `USD/KRW` forex kurunu çeker.
3.  **Veri Normalizasyonu (🔄 ETL)**: Farklı formatlardaki borsa verilerini AI'nın işleyebileceği ortak bir JSON yapısına dönüştürür.
4.  **AI Analizi (🤖 GPT-4o)**:
    *   Ham fiyat farkını (spread) hesaplar.
    *   "Gerçek Premium"u bulmak için Forex kurunu uygular.
    *   Tahmini işlem ücretlerini (Borsa + Ağ ücretleri) düşer.
    *   "AL / SAT / BEKLE" sinyali üretir.
5.  **Bildirim (📩 E-Posta)**: Analiz sonucunu içeren şık bir HTML raporu teslim eder.

---

## 📊 Mantık ve Zeka

Sistem sadece "Fark 500 Dolar" demez. Şunu sorar:
> *"Binance komisyonu %0.1, Upbit komisyonu %0.05 ve transfer limitleri düşüldükten sonra bu 500 dolarlık fark hala karlı mı?"*

AI Ajanının çıktısı şöyledir:

> **Arbitraj Değerlendirmesi:**
> Binance → Upbit USDT rotası **~64 USDT/BTC brüt kar** sunuyor, ancak karlı olması için toplam maliyetlerin %0.074'ün altında olması gerekiyor; bu çok dar bir marj.
> **Tavsiye:** Büyük transferlerden kaçının; marjlar çok riskli. ≥%0.3 spread (fark) oluşana kadar bekleyin.

---

## ⚙️ Kurulum Rehberi

1.  **İçe Aktar**: `XCodeWraith_Crypto_Arbitrage.json` dosyasını n8n panelinize import edin.
2.  **Kimlik Bilgilerini Girin**:
    *   **OpenAI**: API Anahtarınızı ilgili node'a ekleyin.
    *   **Gmail**: Raporları gönderebilmek için Google hesabınızı bağlayın.
3.  **Özelleştir**:
    *   "Send a Message" düğmesindeki `To:` (Kime) kısmına kendi e-posta adresinizi yazın.
    *   Daha sık güncelleme isterseniz "Schedule Trigger" süresini 30 dakika yerine 5 dakikaya düşürebilirsiniz.

---

## ⚠️ Yasal Uyarı

*Bu araç sadece bilgilendirme amaçlıdır. Arbitraj ticareti, transfer gecikmeleri, fiyat kaymaları (slippage) ve yasal kısıtlamalar (örneğin Kore sermaye kontrolleri) dahil olmak üzere önemli riskler içerir.*
