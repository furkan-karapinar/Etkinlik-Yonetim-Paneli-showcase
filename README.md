# Etkinlik Yönetim Paneli

**Bir organizasyon firmasının rezervasyon, ekip, taksit ve kasa takibini Excel'den tek web paneline taşıyan uygulama.**

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![Filament](https://img.shields.io/badge/Filament-5-FDAE4B)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

https://github.com/user-attachments/assets/c75a9841-2053-490f-84b1-845e96c853f3

Tanıtım filmi: 58 sn, sesli · [filmi indir](assets/tanitim.mp4?raw=true) · [altyazı](assets/tanitim-altyazi.srt)

**Durum:** Firma paneli deniyor ve yeni sezona hazırlanıyor. Kaynak kodu kapalı, bu sayfa projeyi anlatıyor.

## Sorun

Firma işlerini Excel'de tutuyordu. Tablolar büyüdükçe bir işi bulmak ve durumunu görmek zorlaşmıştı. İlk hazırladığım paneller de fazla karmaşık kalmıştı.

## Çözüm

Paneli Laravel ile baştan, daha sade kurdum.

- **Tek sayfada kayıt:** Tarih, müşteri, paket, ekip ve ödeme aynı rezervasyon sayfasında giriliyor.
- **Taksit planı:** Kapora düşüldükten sonra kalan tutar taksitlere bölünüyor.
- **Ana ekran:** Yaklaşan işler ve geciken taksitler açılışta görünüyor.
- **Takvim ve arama:** İşler takvimden ya da müşteri adıyla bulunuyor.

## Firmaya ne katacak

- Bir işin tarihi, ekibi ve ödemesi tek yerden izleniyor.
- Geciken taksiti bulmak için tablolara bakmak gerekmiyor.
- Bir ödeme girilince taksit, kalan borç ve kasa birlikte güncelleniyor.

## Ödeme neden tek işlem

Bir ödeme üç kaydı birden değiştiriyor. Biri yazılıp diğeri yazılmazsa kasa ile borç birbirini tutmaz. Bu yüzden hepsi tek veritabanı işleminde yapılıyor: ya hepsi kaydediliyor ya hiçbiri.

```mermaid
flowchart LR
    O["Ödeme girildi"] --> T
    subgraph T["Tek veritabanı işlemi"]
        A["Tutarı denetle"] --> B["En eski taksitten<br/>başlayarak dağıt"]
        B --> C["Kalan borcu düş"]
        C --> D["Kasaya yaz"]
    end
```

Projeden, ödemeyi taksitlere dağıtan bölüm (kısaltılmış):

```php
foreach ($debt->installments()->orderBy('seq')->get() as $installment) {
    $need = $installment->amount - $installment->paid_amount;

    if ($need <= 0) {
        continue;
    }

    $take = min($remaining, $need);

    PaymentAllocation::create([
        'payment_id' => $payment->id,
        'installment_id' => $installment->id,
        'amount' => $take,
    ]);

    $installment->increment('paid_amount', $take);
    $remaining -= $take;

    if ($remaining === 0) {
        break;
    }
}
```

Tutarlar kuruş olarak tam sayıyla saklanıyor, yuvarlama farkı oluşmuyor. Kalan borçtan büyük ödeme kabul edilmiyor.

## Teknolojiler

| Alan | Kullanılanlar |
|---|---|
| Sunucu | PHP 8.3, Laravel 13, MySQL |
| Arayüz | Filament 5, Livewire 4 |
| Kod kalitesi | Pest testleri, Larastan |

Yaklaşık 8.700 satır uygulama kodu.

## Ekranlar

![Aylık gelir, yaklaşan etkinlikler ve geciken taksitlerin göründüğü ana ekran](assets/ana-ekran.png)

| | |
|---|---|
| ![Etkinliklerin aylık takvimde görünümü](assets/takvim.png) Takvim | ![Kaporadan sonra kalan tutarın dört taksite bölündüğü rezervasyon adımı](assets/odeme-plani.png) Taksit planı |

Görsellerdeki ve filmdeki bütün müşteri, etkinlik ve ödeme bilgileri kurgusal.

## Rolüm

Paneli tek başıma geliştirdim: ihtiyacın çıkarılması, tasarım, geliştirme, test ve kurulum.

Kod bir firmaya ait olduğu için açık değil. Teknik görüşmede paneli ve kararlarımı ekran paylaşarak anlatabilirim.

[LinkedIn](https://linkedin.com/in/furkan-karapinar) · [furkankarapinar.2003@gmail.com](mailto:furkankarapinar.2003@gmail.com) · [Diğer projelerim](https://github.com/furkan-karapinar)

<details>
<summary>English summary</summary>

A web panel that moves an event company's bookings, staff, instalments and cash tracking out of Excel. A booking is entered on one page; the dashboard shows upcoming events and overdue instalments. Recording a payment updates the instalments, the remaining debt and the cash ledger in a single database transaction. Built with Laravel 13, Filament 5 and MySQL. The company is currently trying it out before the new season. I was the sole developer. The source code is private.
</details>

<sub>Filmin seslendirmesi yapay sesle (XTTS-v2) üretildi. [Ses modelinin lisansı](https://huggingface.co/coqui/XTTS-v2/blob/main/LICENSE.txt)</sub>
