# AĞ TEMELLERİ (NETWORKING)

## IP Adresi Nedir?
- IP (Internet Protocol), bir cihazın ağ üzerindeki adresidir.
- Cihazların birbirini tanıması ve iletişim kurması için kullanılır.
- Örnek IP türleri:
  - IPv4: `192.168.1.10`
  - IPv6: `2001:db8::1`

## Port
- Port, bir cihazdaki uygulamaları ayırt etmek için kullanılan mantıksal numaradır.
- IP adresi cihazı, port ise cihazdaki ilgili servisi temsil eder.
- Örnek portlar:
  - 80 → HTTP
  - 443 → HTTPS
  - 22 → SSH

## DNS (Domain Name System)
Alan adlarını IP adreslerine çeviren sistemdir.
- Kullanıcıların IP adresleri yerine alan adlarıyla erişim sağlamasına olanak tanır.
- Örnek:
  - `google.com` → `142.250.185.78`

## TCP (Transmission Control Protocol)
- Güvenilir ve sıralı veri iletimi sağlar.
- Paket kaybolursa yeniden gönderilir.
- Veri bütünlüğü garanti edilir.
- Kullanım alanları:
  - Web trafiği (HTTP/HTTPS)
  - E-posta (SMTP)
  - Dosya transferi (FTP)

##  UDP (User Datagram Protocol)
- Hızlı ancak güvenilirlik garantisi olmayan bir iletişim protokolüdür.
- Paketlerin alınıp alınmadığı kontrol edilmez.
- Kullanım alanları:
  - Gerçek zamanlı yayınlar
  - Online oyunlar
  - Sesli iletişim (VoIP)

## Paket Yapısı
Ağ üzerinden gönderilen veri, paketlere bölünerek iletilir. Bir paket genellikle iki bölümden oluşur:

 ### Header
 - Kaynak IP
 - Hedef IP
 - Kaynak Port
 - Hedef Port
 - Protokol (TCP/UDP)
 - Paket sırası gibi kontrol bilgileri

 ### Data
 - İletilen asıl veri (metin, dosya, istek vb.)


## Temel Ağ Komutları

 ### Ping
 - Bir hedefe erişimin sağlanıp sağlanamadığını test eder.
 - Gecikme süresini (ms) gösterir.

 ### Traceroute
 - Paketlerin hedefe ulaşana kadar geçtiği yönlendiricileri listeler.
 - Bağlantı sorunlarını ve gecikme noktalarını tespit etmek için kullanılır.

 ### Nslookup
 - DNS sorgulama aracıdır.
 - Bir alan adının IP adresini veya DNS kayıtlarını görüntüler.
  


