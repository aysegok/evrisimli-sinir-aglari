# CNN ile Beton Çatlağı Tespiti

## Proje amacı
Beton yüzey görüntülerini evrişimli sinir ağı ile "çatlak var / yok" olarak sınıflandırmak.

## Veri kaynağı
- Özgenel, Ç. F., "Concrete Crack Images for Classification", Mendeley Data: https://data.mendeley.com/datasets/5y9wdsg2zt/2
- Kaggle kopyası: https://www.kaggle.com/datasets/arunrk7/surface-crack-detection
- Tam set: 40.000 görüntü, 227x227 RGB, iki dengeli sınıf. Bu projede her sınıftan 2.000 görüntü örneklendi; bozuk ve tekrar kontrolünden sonra 3.992 görüntü kaldı.

## Kurulum ve çalıştırma
1. `pip install -r requirements.txt`
2. Veriyi indirip `Positive` ve `Negative` klasörlerini `raw/` içine koyun.
3. `cnn_catlak_tespiti.ipynb` dosyasını açıp tüm hücreleri çalıştırın.

## Yöntem
Bozuk/tekrar kontrolü, EDA, %70/15/15 katmanlı ayrım, veri artırma, 3 evrişim bloklu CNN, erken durdurma.

## Sonuçlar (test seti: 599 görüntü)
| Metrik | Test değeri |
|---|---|
| Accuracy | 0,9816 |
| Precision (Positive) | 0,9932 |
| Recall (Positive) | 0,9700 |
| F1-Score (Positive) | 0,9814 |

Karışıklık matrisi: 297 doğru negatif, 291 doğru pozitif, 2 yanlış pozitif, 9 yanlış negatif.

Yorum: Model test görüntülerinin %98,16'sını doğru sınıflandırdı. Hataların çoğu kaçırılan çatlaklardır (9 adet); sağlam yüzeye çatlak deme sayısı ise 2'dir. Yapı denetiminde çatlağı kaçırmak daha riskli olduğundan, karar eşiği 0,5'in altına çekilerek recall artırılabilir; bunun bedeli daha fazla yanlış alarm olabilir. Eşik, test setine göre değil doğrulama setine göre seçilmelidir.

## Sınırlılık
Görüntüler 458 yüksek çözünürlüklü fotoğraftan kesilmiştir. Kaynak fotoğraf bilgisi kullanılmadığından, aynı fotoğrafın farklı parçaları hem eğitim hem test setine düşebilir; test sonucu iyimser olabilir.
