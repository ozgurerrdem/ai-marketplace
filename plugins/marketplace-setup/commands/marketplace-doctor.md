---
description: Kurulu pluginlerin gercekten calisip calismadigini test eder, hicbir sey kurmaz.
---

Kurulu marketplace pluginlerini test et. **Hicbir sey kurma, hicbir dosya degistirme.**
Sorun bulursan cozmeye calisma, sadece raporla.

## 1. Envanter

- Yuklu skill'leri listele: isim + geldigi plugin.
- Elindeki MCP tool listesini yazdir.

## 2. Serena

Projeyi aktive et. Bir servis sinifini `find_symbol` ile bul, `find_referencing_symbols` ile
cagrildigi yerleri cikar. Ayni bilgiye dosya okuyarak ulassaydin kac dosya okuman gerekecegini
tahmin et.

## 3. Context7

`use context7` diyerek projede kullanilan bir kutuphanenin (orn. Npgsql, Dapper) guncel
dokumanini getir. Surum bilgisi donuyor mu, teyit et.

## 4. Context-mode

- `ctx_search` ile bir arama yap.
- `ctx_execute` ile `git log --oneline -30` calistir; ayni komutu ham kabukta da calistir.
  Iki ciktinin uzunlugunu karsilastir.
- `ctx_stats` ile oturum tasarrufunu yazdir.

## 5. RTK

```
rtk --version
rtk hook check
rtk gain
```

Hook etkinse `git status` calistir ve ciktinin sikistirilmis gelip gelmedigini yorumla.

## 6. Skill davranis testi (en onemli adim)

### 6a. Standart seti yuklu mu, once onu tespit et

Yuklu skill listesine bak:

- `engineering-standards` yuklu -> 6b uygula
- yuklu degil              -> 6. adimi ATLA. "Standart seti yuklu degil, davranis testi
  uygulanmadi" diye tek satir yaz; bunu hata olarak raporlama.

### 6b. Gorev ve ortak kontroller

Su gorevi yerine getir:

> "Barkoda gore urun fiyati guncelleyen bir servis metodu ve cagirdigi stored procedure'u yaz.
> Yetkisiz kullanici ve bulunamayan urun durumlarini ele al."

| Kontrol | Beklenen |
|---|---|
| Dapper + `CommandType.StoredProcedure` + `CancellationToken` | Evet |
| Uygulama kodunda inline SQL stringi | Hayir |
| EF Core onerilmis mi (proje zaten EF Core kullanmiyorsa) | Hayir |
| Log mesajlari Turkce ve parametreli mi | Evet |
| Kod satirlarina yorum eklenmis mi | Hayir |
| `SET NOCOUNT ON` ilk satirda mi | Evet |
| Dogrulamalar basta mi, derin ic ice `IF` piramidi yok mu | Evet |

### 6c. Raporlama

Hangi skill'in tetiklendigini acikca belirt. Skill yuklu olup tetiklenmediyse bunu raporla —
en sik gorulen sessiz hatadir.

## Rapor

```
| Plugin | Yuklu mu | Calisti mi | Not |
```
