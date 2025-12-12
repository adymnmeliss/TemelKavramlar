 # İŞLETİM SİSTEMİ TEMELLERİ

## KERNEL
Kernel (çekirdek), işletim sisteminin kalbidir ve donanım ile yazılım arasında köprü görevi görür.

Görevleri:
Bellek yönetimi
Süreç yönetimi
Dosya sistemi yönetimi
Aygıt sürücüleri yönetimi
Güvenlik ve erişim kontrolü

Türleri:
Monolitik kernel (ör. Linux)
Mikrokernel (ör. Minix)


## Süreç (Process) – İş Parçacığı (Thread) Farkı
Süreçler kendi bellek alanına sahiptir, iş parçacıkları ise bu belleği süreç ile paylaşır.
Süreçler daha ağırdır, iş parçacıkları daha hafiftir.
Süreç oluşturmak maliyetlidir, iş parçacığı oluşturmak daha az maliyetlidir.


## Bellek Yönetimi
İşletim sistemi, RAM’i programlar arasında verimli ve güvenli kullanmak için yönetir.

Sabit bölümleme (Fixed Partitioning): Bellek önceden belirlenmiş parçalara ayrılır; her programa bir parça tahsis edilir.
Dinamik bölümleme (Dynamic Partitioning): Bellek programın ihtiyacına göre tahsis edilir, boş alan verimli kullanılır.
Sayfalama (Paging): Bellek küçük eşit parçalara (sayfalara) ayrılır ve programlar bu sayfalara yerleştirilir.
Segmentasyon (Segmentation): Bellek mantıksal bölümlere ayrılır (ör. kod, veri, yığın).
Sanal bellek (Virtual Memory): Fiziksel RAM yetersizse, disk alanı geçici RAM gibi kullanılır; büyük programlar çalışabilir


## CPU Zamanlayıcıları
CPU zamanlayıcıları, işlemcinin hangi sürece ne kadar süre çalışacağını belirler.
Amaç, CPU’yu verimli ve adil kullanmaktır.

Temel zamanlama algoritmaları:
FCFS (First-Come, First-Served): İlk gelen süreç önce çalışır.
Round Robin: Her sürece eşit süre verilir ve döngüsel olarak ilerler.
Shortest Job Next: En kısa işlem süresine sahip süreç önce çalışır.
Priority Scheduling: Önceliği yüksek süreç önce çalışır.
