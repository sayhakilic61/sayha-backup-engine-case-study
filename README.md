# Sayha Backup Engine — Vaka Çalışması

![Go](https://img.shields.io/badge/Go-1.22-00ADD8?logo=go&logoColor=white)
![restic](https://img.shields.io/badge/restic-şifreli%20%26%20dedup-902098)
![MinIO](https://img.shields.io/badge/MinIO-S3-C72E49?logo=minio&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-destekli-326CE5?logo=kubernetes&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift-destekli-EE0000?logo=redhatopenshift&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Lisans](https://img.shields.io/badge/Lisans-Özel%20%2F%20Proprietary-8A2BE2)

> **Bu bir vaka çalışmasıdır — kaynak kod özeldir (proprietary).**
> Bu depo, ürettiğim kurumsal yedekleme & felaket kurtarma platformunun
> mimarisini, tasarım kararlarını ve arayüzünü anlatır. Kaynak kod herkese
> açık değildir; ciddi ilgi durumunda mülakat/değerlendirme kapsamında
> gösterilebilir. © 2026 Sayha Kılıç · Tüm hakları saklıdır.

---

## Kısaca

**Sayha Backup Engine (SBE)**, altı farklı veritabanı motorunu, dosya
sistemlerini ve Kubernetes / OpenShift kaynaklarını tek bir motordan yedekleyen,
**restic** tabanlı (uçtan uca şifreli + tekilleştirilmiş) ve **3-2-1**
stratejisini uygulayan kendi geliştirdiğim bir yedekleme ve felaket kurtarma
platformu. Go ile yazıldı; web arayüzü, token tabanlı kimlik doğrulama,
**idempotent restore** otomasyonu ve tek tıkla felaket kurtarma içeriyor.

Öne çıkan yanı — yalnızca veriyi değil **çalışan mimariyi** yedekler: konteyner
volume'ları ile Kubernetes / OpenShift manifest'leri de yedeklenip geri yüklenir.
Böylece felaket sonrası "veri geldi ama uygulama ayağa kalkmıyor" durumuna
düşmezsin.

Ev laboratuvarımda **sürekli** çalışıyor ve gerçek verileri koruyor — bir
"demo" değil, günlük kullandığım bir sistem.

---

## Neden yazdım?

Hazır araçlar ya tek bir motora odaklı (sadece Postgres, sadece dosya) ya da
kurumsal lisansların arkasında. Bende ise Postgres, MySQL, MSSQL, MongoDB,
Redis ve Couchbase aynı anda çalışıyor; hepsini **tutarlı bir arayüzden**,
**şifreli** ve **offsite kopyayla** yedekleyip, gerektiğinde **hatasız geri
dönebilmek** istedim. En kritik ihtiyaç şuydu: yedeğin var olması yetmez —
felaket anında *geri yükleyebildiğini* kanıtlamış olman gerekir. SBE tam da bu
güveni veriyor.

---

## Mimari

```mermaid
flowchart LR
    subgraph SRC["Kaynaklar"]
        PG[(PostgreSQL)]
        MY[(MySQL)]
        MS[(MSSQL)]
        MG[(MongoDB)]
        RD[(Redis)]
        CB[(Couchbase)]
        FS[/Dosya Sistemi/]
        K8[/Kubernetes · OpenShift/]
        VOL[/"Container volume'ları"/]
        MAN[/"K8s · OpenShift manifest'leri"/]
    end

    ENG{{"Backup Engine · Go<br/>restic: şifreleme + dedup<br/>zamanlama + iş yönetimi"}}

    SRC --> ENG

    ENG --> R1[("Yerel restic repo<br/>birincil kopya")]
    R1 -->|restic copy| R2[("MinIO / S3<br/>ikincil kopya")]
    R1 -->|restic copy| R3[("QNAP NAS<br/>offsite kopya")]

    UI["Web Arayüzü · token auth<br/>iş formu · felaket kurtarma"] --> ENG
    ENG -. idempotent restore .-> SRC
    ENG -. bildirim .-> NT([ntfy])

    classDef store fill:#0B2E52,stroke:#0B2E52,color:#fff;
    class R1,R2,R3 store;
```

**Akış:** Kaynaklardan alınan yedekler önce yerel restic deposuna (birincil)
yazılır; buradan `restic copy` ile MinIO'ya (ikincil) ve offsite QNAP NAS'a
kopyalanır. Restore yolu aynı motordan, **idempotent** biçimde geri işler —
aynı restore iki kez çalıştırılsa da tutarlı sonuç verir. Tüm operasyon web
arayüzünden yönetilir; kritik olaylar **ntfy** ile bildirilir.

---

## Öne çıkan özellikler

- **6 veritabanı motoru:** PostgreSQL, MySQL, MSSQL, MongoDB, Redis, Couchbase — her biri için motora özgü tutarlı (consistent) yedek alma.
- **Dosya sistemi + Kubernetes / OpenShift** kaynak desteği.
- **Konteyner mimarisi yedekleme:** Docker volume'ları ve konteyner konfigürasyonu yedeklenir; restore'da yalnızca veri değil **çalışan ortam** geri gelir.
- **Kubernetes / OpenShift manifest yedekleme:** Kaynak tanımları (Deployment, Service, ConfigMap, PVC vb.) yedeklenip geri yüklenir — ortamı sıfırdan ayağa kaldırma.
- **restic altyapısı:** uçtan uca şifreleme, blok düzeyinde tekilleştirme (dedup), anlık görüntü (snapshot) geçmişi.
- **3-2-1 stratejisi:** 3 kopya (yerel + MinIO + QNAP), 2+ ortam, 1 offsite.
- **Idempotent restore otomasyonu:** 6 motorun tamamı için tek tıkla, tekrarlanabilir geri yükleme.
- **Tek tıkla felaket kurtarma:** arayüzde DR akışı; ayrıca yazılı kurtarma runbook'u (DISASTER-RECOVERY).
- **Web arayüzü + token tabanlı kimlik doğrulama.**
- **Bildirimler:** ntfy ile iş sonucu / hata uyarıları.
- **Konteynerize:** Docker Compose ile motor + MinIO; sağlık kontrollü (healthcheck).

---

## Neden farklı? — Yalnızca veri değil, çalışan mimari

Çoğu yedekleme çözümü **veriyi** yedekler: veritabanı satırları, dosyalar. Ama
felaket anında asıl ihtiyaç, **çalışan ortamı bir bütün olarak** geri
getirebilmektir — container volume'ları, Kubernetes / OpenShift manifest'leri ve
konfigürasyon dahil.

SBE bu ikisini **tek motorda** birleştirir: hem veritabanlarını, hem de altında
çalıştıkları konteyner / manifest topolojisini yedekler ve **idempotent** biçimde
geri yükler. Sonuç: "veriyi kurtardık ama uygulama ayağa kalkmıyor" tuzağına
düşmeden, ortamı sıfırdan yeniden ayağa kaldırabilme.

> Sektörde çoğu basit yedekleme aracının atladığı nokta budur: **veri kurtarma ≠
> ortam kurtarma.** SBE ikisini birlikte ele alır.

---

## 3-2-1 yedekleme stratejisi

| Kopya | Konum | Amaç |
|---|---|---|
| 1 — Birincil | Yerel restic deposu (Ugreen NAS) | Hızlı yedek & restore |
| 2 — İkincil | MinIO (S3 uyumlu nesne deposu) | Ayrı ortam, S3 semantiği |
| 3 — Offsite | QNAP NAS (fiziksel olarak ayrı) | Felaket senaryosu (cihaz kaybı) |

`restic copy` sayesinde ikincil ve offsite kopyalar **şifreli** aktarılır;
parolalar koda gömülü değil, ortam değişkeninden okunur.

---

## Restore & Felaket Kurtarma

- **Idempotent restore:** Geri yükleme akışı, hedefte tutarlı son durumu
  garanti eder; yarım kalan bir restore tekrar çalıştırıldığında bozulmaya yol
  açmaz.
- **6 motor için otomasyon:** Her veritabanı tipinin restore adımları motora
  özgü ele alınır (dump/replay, konteyner servisini yeniden başlatma vb.).
- **DR runbook:** Cihaz tamamen kaybolduğunda izlenecek adımlar yazılı olarak
  tutulur (mount, repo erişimi, restore sırası).

> Felaket kurtarmanın altın kuralı: *test edilmemiş yedek, yedek değildir.*
> SBE'de restore düzenli olarak çalıştırılabilir ve doğrulanabilir.

---

## Yasal & uyumluluk bağlamı

Kurumsal yedekleme yalnızca "kopya alma" değildir; birçok sektörde **yasal ve
düzenleyici bir zorunluluktur.** SBE, aşağıdaki standartların vurguladığı
kontrolleri mühendislik düzeyinde karşılamak üzere tasarlandı:

- **İş sürekliliği — ISO 22301:** Tanımlı RTO/RPO ile kurtarma, offsite kopya ve
  *test edilmiş* restore. Standart, yedeğin değil **kanıtlanmış geri dönüşün**
  esas olduğunu söyler.
- **Kişisel veri — KVKK / GDPR:** Yedekler restic ile uçtan uca **şifreli**
  saklanır ve aktarılır; erişim token tabanlı kimlik doğrulamayla sınırlanır.
- **Ödeme kartı verisi — PCI-DSS:** Şifreleme (Req. 3), yedek ortamlarına erişim
  denetimi ve saklama/imha politikalarına uygun snapshot yönetimi.
- **Bankacılık düzenlemeleri (ör. BDDK iş sürekliliği tebliğleri):** Finansal
  kurumların DR ve iş sürekliliği yükümlülüklerine uygun 3-2-1 mimarisi ve
  düzenli kurtarma tatbikatı yaklaşımı.
- **Saklama & imha:** restic snapshot geçmişi ve saklama politikalarıyla
  düzenleyici saklama sürelerine uyum; süresi dolan veri için kontrollü imha.

> Not: Bu proje bir uyumluluk aracı olarak **sertifikalandırılmış değildir;**
> yukarıdaki standartların vurguladığı kontrolleri (şifreleme, offsite, test
> edilmiş restore, erişim denetimi) karşılamak üzere tasarlanmıştır.

---

## Teknoloji

Go · restic · MinIO (S3) · Docker Compose · Kubernetes / OpenShift · ntfy ·
token tabanlı auth · sunucu tarafı render edilen web arayüzü.

---

## Ekran görüntüleri

> Görseller `docs/screenshots/` altına eklenir.

| Görünüm | Dosya |
|---|---|
| Kontrol paneli / iş listesi | `docs/screenshots/dashboard.png` |
| Yeni yedek işi formu (6 motor) | `docs/screenshots/job-form.png` |
| Felaket kurtarma / restore ekranı | `docs/screenshots/disaster-recovery.png` |

<!-- Görseller eklendikçe:
![Kontrol Paneli](docs/screenshots/dashboard.png)
![İş Formu](docs/screenshots/job-form.png)
![Felaket Kurtarma](docs/screenshots/disaster-recovery.png)
-->

---

## Kaynak kod

Bu platformun kaynak kodu **özeldir ve herkese açık değildir.** Bu depo yalnızca
mimariyi ve mühendislik yaklaşımını sergiler. Kod incelemesi gerektiren ciddi
görüşmelerde, kontrollü biçimde (ekran paylaşımı veya süreli özel erişim)
gösterilebilir.

İletişim: **sayha_61@hotmail.com** · [sayha.cloud](https://sayha.cloud) · [LinkedIn](https://www.linkedin.com/in/sayhakilic/)

---

## Lisans

© 2026 Sayha Kılıç. **Tüm hakları saklıdır.** Bu depodaki metin, diyagram ve
görseller izinsiz kopyalanamaz, çoğaltılamaz veya dağıtılamaz. Ayrıntılar için
[LICENSE](LICENSE).
