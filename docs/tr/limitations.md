# Bubble Level & Inclinometer sınırlamaları

Geliştirici tarafından güncel tutulur (lapnito.cz s.r.o.). Mağazalarla 2026-11-27 tarihinde doğrulandı.

## Bubble Level & Inclinometer ne kadar hassas?

Mağaza açıklamaları Bubble Level & Inclinometer için bir doğruluk değeri belirtmiyor. Depodaki README, modern telefonların (2020 ve sonrası) doğru kalibrasyondan sonra yaklaşık 0.1 ile 0.3 derece arasına ulaşabildiğini ve bunun pek çok tüketici sınıfı fiziksel su terazisiyle karşılaştırılabilir olduğunu belirtiyor. Bunu sertifikalı bir tolerans değil, geliştiricinin tahmini olarak değerlendirin.

## Profesyonel inşaat için yeterince hassas mı?

Çok dar toleranslar geçerliyse hayır. README, yaklaşık 0.02 derece hassasiyet gerektiren profesyonel inşaat için hâlâ ayrı bir lazer nivo önerildiğini söylüyor.

## Bir okuma ne zaman güvenilmezdir?

- Kalibrasyondan önce. İki açıklama da 180 derecelik kalibrasyon sihirbazını bir okumaya güvenmenin temeli olarak sunuyor.
- Profil değiştirmeden telefon kılıfı takıldıktan veya çıkarıldıktan sonra. Google Play açıklaması, kayıtlı profillerin bir kılıf doğruluğu düşürmesin diye var olduğunu söylüyor.
- Güven çubuğu düşükken. Çubuk sensör titreşiminden hesaplanır.
- Telefonun kendisi farklı olduğunda. README doğruluğu cihazın ivmeölçerine ve jiroskopuna bağlıyor.

## Ayarlayabileceğim en küçük tolerans nedir?

Bubble Level & Inclinometer'daki en küçük tolerans aralığı 0.1 derecedir. Google Play'de listelenen aralıklar 0.1, 0.2, 0.5 ve 1.0 derecedir. README 5 dereceye kadar bir aralıktan söz ediyor; mağaza açıklaması etmiyor, bu yüzden bu sayfalar mağazayı esas alıyor.

## Uygulama ne kadar geçmiş tutuyor?

Bubble Level & Inclinometer 500 ölçüm kaydı tutar. Daha uzun bir kayda ihtiyacınız varsa geçmişi CSV olarak dışa aktarın.

## Kamerayla eğim ölçümü bir arazi ölçümü müdür?

Hayır. Google Play açıklaması Camera modunu bir çatı, rampa veya yamaçta "the slope you can see" (gördüğünüz eğim) ölçümü olarak tanımlıyor. Kaynaklar bunun için bir doğruluk değeri vermiyor.

## Eğim hazır ayarı, rampamın veya merdivenimin yönetmeliğe uygun olduğu anlamına mı gelir?

Hayır. ADA rampası 1:12 ve merdiven 35 derece gibi hazır ayarlar bir hedef ve ne kadar saptığınızı gösteren bir okuma ("how far off") verir. Kaynaklar, uygulamanın herhangi bir standarda uygunluğu onayladığını iddia etmiyor.

## Kaynaklar neleri belirtmiyor?

- En düşük iOS ve Android sürümleri mağaza açıklamasında belirtilmemiş.
- İndirme boyutu mağaza açıklamasında belirtilmemiş.
- Arayüz dillerinin sayısı mağaza açıklamasında belirtilmemiş.

## Ne zaman başka bir araç daha iyi bir seçimdir?

README'nin de belirttiği gibi, iş bir telefon sensörünün verebileceğinden daha dar bir tolerans gerektirdiğinde fiziksel bir su terazisi veya ayrı bir lazer nivo daha iyi bir seçimdir.

Bkz. [özellikler](features.md) ve [gizlilik](privacy.md).
