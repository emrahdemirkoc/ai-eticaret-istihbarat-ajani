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

---
*Bu proje n8n ile geliştirilmiştir.*
---
## 📞 İletişim & Destek
Bu proje veya benzer n8n otomasyonları hakkında danışmanlık almak isterseniz:
👉 **Web Sitemi Ziyaret Edin:** [emrahdemirkoc.com](https://emrahdemirkoc.com)
📧 **E-posta:** emrahdemirkoc@gmail.com
