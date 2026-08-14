# Satış Geliştirme Case Study

Bu çalışma 2023-2025 satış verilerini yönetim karar desteği amacıyla analiz eder. Bölge adlarındaki yazım farklılıkları standartlaştırılmış, satış tablosu ürün ve fiyat boyutlarıyla birleştirilmiş ve iadeler negatif miktar/tutar üzerinden ayrıca tanımlanmıştır.

## Teslim içeriği

- `CD_Satis_Dashboard.xlsx`: Dört dashboard ve denetlenebilir analiz tabloları
- `clean_sales.csv`: Power BI'a doğrudan alınabilecek temiz ve zenginleştirilmiş satış tablosu
- `PowerBI_Model_ve_DAX.md`: Önerilen veri modeli, ilişkiler ve ölçüler
- PNG dosyaları: Dashboardların hızlı önizlemeleri

## Dashboardlar

1. **Yönetim Özeti:** Net satış, tahmini brüt kâr, brüt marj, müşteri sayısı, aylık trend ve bölge sıralaması.
2. **Müşteri Segmentasyonu:** RFM segmentleri, satış katkıları ve öncelikli müşteri listesi.
3. **Bölgesel Strateji:** Net satış, marj ve 2024-2025 büyüme karşılaştırması.
4. **Ürün Optimizasyonu:** Ürün bazında satış, tahmini marj, miktar ve iade sinyalleri.

## Temel yöntemler

- Net satış ve miktar hesaplarında negatif kayıtlar iade olarak korunmuştur.
- Tahmini brüt kâr, `Net Satış EUR - (Miktar × Birim Maliyet EUR)` şeklinde hesaplanmıştır.
- RFM segmentasyonu; son alışveriş tarihi, benzersiz satış belgesi ve net satış değerinin çeyreklik skorlarına dayanır.
- 2025 yılı verisi 31 Aralık 2025'e kadar kayıt içerdiği için yıllık karşılaştırma tam yıl bazındadır.

## Önemli not

Brüt kâr, veri setindeki liste maliyeti kullanılarak tahmin edilmiştir. Finansal raporlama öncesinde gerçek maliyet, kur ve iade muhasebesiyle mutabakat yapılmalıdır.
