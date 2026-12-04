# comitest

LGS 2027 hazırlığımın kayıt defteri. Çözdüğüm her soru ve girdiğim her deneme burada commit olarak duruyor. Amaç basit: ne kadar çalıştığımı tahmin etmek yerine görmek.

Her şey iki küçük bash betiğiyle yürüyor. Soru çözünce `./soru`, deneme bitince `./deneme` yazıyorum; gerisini betikler hallediyor: günlük dosyasına satır ekliyor, aşağıdaki aylık tabloyu güncelliyor, commit atıyor ve `ajanda` dalına gönderiyor.

## Aylık toplam

Bu tablo betik tarafından kendiliğinden güncellenir. Elle dokunmuyorum.

| Ay | Soru |
| --- | ---: |
| Aralık 2026 | 156 |
| Ocak 2027 | 0 |
| Şubat 2027 | 0 |
| Mart 2027 | 0 |
| Nisan 2027 | 0 |
| Mayıs 2027 | 0 |
| Haziran 2027 | 0 |
| Temmuz 2027 | 0 |
| Ağustos 2027 | 0 |
| Eylül 2027 | 0 |
| Ekim 2027 | 0 |
| Kasım 2027 | 0 |

## Soru kaydetmek

```
./soru <ders> [adet] [konu]
```

Ders zorunlu, adet ve konu isteğe bağlı. Adet verilmezse 1 sayılır.

```
./soru mat                      # 1 matematik sorusu
./soru fen 10                   # 10 fen sorusu
./soru turkce 5 paragraf        # 5 türkçe sorusu, konusu paragraf
```

Her soru ayrı bir commit olur ve mesajı şöyle görünür: `mat: soru #14 (üslü sayılar)`. Numara o günün sıra sayısıdır. Betik işini bitirince bugünkü toplamı yazar.

## Deneme kaydetmek

```
./deneme <ad> <ders:doğru/yanlış> ...
```

```
./deneme deneme-1 turkce:17/3 inkilap:9/1 din:10/0 ingilizce:8/2 mat:15/4 fen:18/2
```

Net hesabı klasik: doğru sayısından yanlışın üçte biri çıkarılır. Betik her dersin ve genel toplamın netini hesaplayıp `denemeler.md` dosyasına tablo olarak ekler, sonra `deneme: deneme-1 (net 68.00)` gibi bir commit atar.

## Klasör düzeni

```
comitest/
  soru            soru kayıt betiği
  deneme          deneme kayıt betiği
  denemeler.md    tüm denemelerin tabloları, en yenisi en altta
  log/            günlük kayıtlar, her gün için bir dosya
  README.md       bu dosya
```

Günlük dosyaları `log/2026-12-04.md` biçiminde adlandırılır ve içinde saat, ders ve varsa konu yazan tek satırlık kayıtlar bulunur:

```
# 2026-12-04

- 19:42 | mat | üslü sayılar
- 19:42 | mat | üslü sayılar
- 20:15 | fen
```

## Notlar

Betikler çalışırken `ajanda` dalında olmayı şart koşar. Başka bir daldaysam otomatik olarak oraya geçer, bu yüzden ana dal temiz kalır.

Uzak depo tanımlıysa her kayıttan sonra push denenir. İnternet yoksa ya da push başarısız olursa commitler yerelde bekler, bir sonraki başarılı push hepsini gönderir.

Aylık tablodaki satır biçimi (`| Ay Yıl | sayı |`) betiğin aradığı biçimle birebir aynı olmalı. Bir ayın satırı tabloda yoksa o ay sayılmaz, o yüzden yeni bir döneme geçerken satırı önceden eklemek gerekiyor.

## Lisans

Ayrıntılar `LICENSE` dosyasında.
