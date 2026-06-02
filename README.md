# BLM308 Veri Madenciliği Final Projesi

Bu proje, BLM308 Veri Madenciliği dersi final projesi kapsamında hazırlanmıştır. Çalışmada Online Retail II veri seti kullanılarak perakende satış verileri üzerinde müşteri segmentasyonu, birliktelik kuralı analizi ve ek sınıflandırma deneyi gerçekleştirilmiştir.

## Proje Konusu

Projenin temel amacı, müşterileri satın alma davranışlarına göre anlamlı segmentlere ayırmak ve bu segmentlerde ürün birlikteliklerinin farklılaşıp farklılaşmadığını incelemektir.

Çalışma CRISP-DM yaklaşımına uygun olarak yürütülmüştür:

- Problem tanımı
- Veri anlayışı
- Veri hazırlığı
- Modelleme
- Değerlendirme
- İş değeri yorumu

## Kullanılan Veri Seti

Projede **Online Retail II** veri seti kullanılmıştır. Veri seti çevrim içi bir perakende işletmesine ait satış işlemlerini içermektedir.

Veri setinde temel olarak şu alanlar bulunmaktadır:

- Invoice
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

Veri dosyası büyük olduğu için repoya doğrudan eklenmemiş olabilir. Bu durumda veri seti `veri/README_data.txt` dosyasında açıklanan bağlantı veya kaynak üzerinden temin edilebilir.

## Kullanılan Yöntemler

Projede aşağıdaki veri madenciliği yöntemleri kullanılmıştır:

- KMeans müşteri segmentasyonu
- Apriori birliktelik kuralı analizi
- Segment bazlı market sepeti analizi
- Decision Tree sınıflandırıcı
- Random Forest sınıflandırıcı
- K-Nearest Neighbors sınıflandırıcı
- 10-fold stratified cross validation

## Proje Akışı

1. Veri seti yüklendi.
2. Eksik müşteri bilgileri, iptal faturaları, negatif miktarlar ve geçersiz fiyat değerleri temizlendi.
3. Müşteri bazında şu özellikler oluşturuldu:
   - Recency
   - Frequency
   - Monetary
   - TotalQuantity
   - UniqueProducts
4. KMeans algoritması ile müşteriler 4 segmente ayrıldı.
5. Segment etiketleri hedef değişken olarak kullanılarak 3 farklı sınıflandırıcı karşılaştırıldı.
6. Apriori algoritması ile genel ve segment bazlı ürün birliktelik kuralları çıkarıldı.
7. Sonuçlar iş değeri açısından yorumlandı.

## Müşteri Segmentleri

KMeans sonucunda müşteriler şu segmentlere ayrılmıştır:

- En Değerli Sadık Müşteriler
- Orta Değerli Aktif Müşteriler
- Pasif / Kaybedilmiş Müşteriler
- Düşük Hacimli Müşteriler

Segment isimleri, KMeans’in verdiği sayısal etiketlere göre değil; segmentlerin ortalama Frequency, Monetary, TotalQuantity, UniqueProducts ve Recency değerleri incelenerek verilmiştir.

## Sınıflandırma Deneyi

KMeans ile elde edilen segment etiketleri hedef değişken olarak kullanılmıştır. Bu bölümün amacı KMeans’i bağımsız olarak doğrulamak değil, segmentlerin müşteri davranış özellikleri üzerinden ne kadar ayırt edilebilir olduğunu incelemek ve yeni müşterilerin mevcut segment yapısına atanması için pratik bir model oluşturmaktır.

Karşılaştırılan modeller:

- Decision Tree
- Random Forest
- KNN

Değerlendirme metrikleri:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-score
- Confusion Matrix

