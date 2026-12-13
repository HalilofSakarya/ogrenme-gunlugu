# Sızma Testi nedir?

## Nerede karşılaştım?
Siber Güvenlik eğitimim ve yolculuğumda karşılaştım. En yatkın ve yetkin olduğum alan olduğuna karar kıldım.

## Ne öğrendim?
İleri saldırı senaryolarında çalıştım, web uygulama güvenliği, mobil uygulama güvenliği, tersine mühendislik, RCE elde edip root erişimi almak gibi alanlarda çalıştım.
Sistemlere yönelik sızma testleri yapabilmeyi öğrendim ayrıca güvenlik testi ve sızma testi arasındaki çok fark vardır; güvenlik testinde kişi sadece açıkları bulur.
Sızma testinde ise kişi sözleşme dahilinde yer alan varlıklarda ne kadar ileri gidilebileceğini ve neler elde edilebileceğini raporlar.

## Örnek (SQL Injection)
```
kullanici_adi = input("Kullanıcı Adı: ")
sifre = input("Şifre: ")

sorgu = f"SELECT * FROM kullanicilar WHERE ad = '{kullanici_adi}' AND sifre = '{sifre}'"

```
## Kaynak
[PortSwigger](https://portswigger.net/web-security/sql-injection)

