# 🤖 Global AI & E-Ticaret İstihbarat Ajanı

> **"Trendi Kaçırma (FOMO) stresine ve stratejik körlüğe son."**

Bu proje, e-ticaret yöneticileri için geliştirilmiş otonom bir **Yapay Zeka İstihbarat Ajanıdır**. 5 teknoloji devinin güncellemelerini takip eder, ticari etkilerini analiz eder ve stratejik rapor sunar.

## 🚩 Problem
E-ticaret ve teknoloji dünyasında her gün binlerce yeni gelişme (AWS güncellemeleri, Google algoritmaları vb.) yaşanmaktadır. Bir yöneticinin tüm bu kaynakları tek tek taraması imkansızdır. Bu durum stratejik fırsatların kaçırılmasına neden olur.

## 💡 Çözüm
Bu otomasyon, **AWS, Google, Microsoft, OpenAI ve AI Trends** resmi RSS kaynaklarını anlık tarar. Haberleri **GPT-4o** ile analiz ederek teknik detaylardan arındırır ve **"Bunun e-ticarete etkisi nedir?"** sorusuna cevap veren hap bilgiler üretir.

## 🛠️ Kullanılan Teknolojiler
- **n8n:** Orkestrasyon ve iş akışı yönetimi.
- **OpenAI (GPT-4o):** Stratejik analiz ve eylem planı oluşturma.
- **RSS/XML Feeds:** Veri toplama (Google, AWS, Microsoft).
- **JavaScript (Code Node):** Veri temizleme ve standartlaştırma.
- **Telegram Bot API:** Mobil raporlama ve bildirim.

## 🔄 Sistem Nasıl Çalışıyor? (Akış Mimarisi)
Sistem tamamen otonom çalışır ve aşağıdaki döngüyü izler:

1.  **🔍 Çoklu Kaynak Tarama:** Belirlenen saatte 5 farklı RSS kaynağı (XML/JSON) aynı anda taranır.
2.  **🧬 Veri Füzyonu (Merge):** Farklı formatlardaki veriler n8n üzerinde tek bir standart veri setine dönüştürülür.
3.  **🧠 AI Analisti:** GPT-4o'ya özel `System Prompt` ile haberler analiz edilir.
    * *Girdi:* "AWS Lambda fiyatları düştü."
    * *AI Çıktısı:* "Sunucu maliyetleriniz %20 azalabilir, IT ekibiyle görüşün."
4.  **📱 Raporlama:** En kritik 5 haber, [Başlık] - [Etki] - [Eylem] formatında Telegram üzerinden yöneticiye iletilir.
5.  
## 📊 Örnek Analiz Çıktısı (Sample Report)
Sistem her sabah 09:00'da tarama yapar ve yöneticiye şu formatta stratejik rapor sunar:

| 📰 Kaynak | 🔔 Haber Özeti | 🧠 Yapay Zeka (Stratejik Yorum) | 🚀 Aksiyon Önerisi |
| :--- | :--- | :--- | :--- |
| **OpenAI Blog** | *GPT-4o mini modeli duyuruldu. Daha hızlı ve %60 daha ucuz.* | Bu gelişme, müşteri hizmetleri chatbot maliyetlerimizi yarıya düşürebilir. | Chatbot altyapısını GPT-3.5'ten GPT-4o-mini'ye geçiş için test et. |
| **Google Search** | *SEO Algoritma Güncellemesi: "Faydalı İçerik" öne çıkıyor.* | E-ticaret ürün açıklamalarında sadece teknik özellik yazanlar sıralama kaybedecek. | Ürün açıklamalarını "kullanıcı deneyimi" odaklı hikayeleştirerek revize et. |
| **AWS News** | *S3 Depolama fiyatlarında yeni indirim.* | Ürün görsellerini barındırdığımız sunucu maliyetlerinde tasarruf fırsatı. | IT ekibine fatura optimizasyonu için talimat ver. |

> *Not: Bu rapor GPT-4o tarafından %100 otonom olarak oluşturulmuştur.*
---
*Bu proje n8n ile geliştirilmiştir.*
---
## 📞 İletişim & Destek
Bu proje veya benzer n8n otomasyonları hakkında danışmanlık almak isterseniz:
👉 **Web Sitemi Ziyaret Edin:** [emrahdemirkoc.com](https://emrahdemirkoc.com)
📧 **E-posta:** emrahdemirkoc@gmail.com
