# Power BI Veri Modeli ve DAX Ölçüleri

## Önerilen yıldız şema

- `FactSales`: temiz satış hareketleri (`clean_sales.csv`)
- `DimProduct`: Malzeme No, ürün açıklaması, grup, tarih, aile, koleksiyon ve konsept
- `DimCustomer`: Müşteri ve ana bölgesi
- `DimSalesType`: Satış Belge Türü ve Satış Türü
- `DimDate`: tarih, yıl, çeyrek, ay ve ay sırası

İlişkiler boyutlardan `FactSales` tablosuna **1 → çok**, tek yönlü filtre olarak kurulmalıdır. Tarih ilişkisi `DimDate[Date]` ile `FactSales[Faturalama Tarihi]` arasındadır.

## Temel ölçüler

```DAX
Net Satış EUR = SUM(FactSales[Net Satış EUR])

Net Miktar = SUM(FactSales[Net Miktar])

Tahmini Brüt Kâr EUR = SUM(FactSales[Tahmini Brüt Kar EUR])

Tahmini Brüt Marj =
DIVIDE([Tahmini Brüt Kâr EUR], [Net Satış EUR])

Brüt Satış EUR =
CALCULATE(
    SUM(FactSales[Net Satış EUR]),
    FactSales[İşlem Tipi] = "Satış"
)

İade EUR =
-CALCULATE(
    SUM(FactSales[Net Satış EUR]),
    FactSales[İşlem Tipi] = "İade"
)

İade Oranı = DIVIDE([İade EUR], [Brüt Satış EUR])

Müşteri Sayısı = DISTINCTCOUNT(FactSales[Müşteri])

Ürün Sayısı = DISTINCTCOUNT(FactSales[Malzeme No])

Önceki Yıl Satış EUR =
CALCULATE([Net Satış EUR], SAMEPERIODLASTYEAR(DimDate[Date]))

Yıllık Büyüme =
DIVIDE([Net Satış EUR] - [Önceki Yıl Satış EUR], [Önceki Yıl Satış EUR])
```

## Filtreler

Dashboard sayfalarında ortak slicer olarak yıl, bölge, müşteri temsilcisi, müşteri, satış türü, ürün ailesi, koleksiyon ve konsept kullanılabilir.
