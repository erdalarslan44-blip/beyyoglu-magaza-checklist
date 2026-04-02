name: Beyyoglu Mağaza Kontrol Listesi
description: Günlük mağaza kontrolü için standart checklist
title: "Mağaza Kontrol - {{date}}"
body:
  - type: markdown
    attributes:
      value: "## 🧾 Beyyoglu Mağaza Günlük Kontrol Listesi"
  - type: checkboxes
    attributes:
      label: "Mağaza Genel Düzeni"
      options:
        - label: Mağaza açılış saati zamanında yapıldı
        - label: Tüm ışıklar, klima ve ekranlar kontrol edildi
        - label: Genel temizlik tamamlandı
        - label: Müzik seviyesi uygun
  - type: checkboxes
    attributes:
      label: "Vitrin ve Reyonlar"
      options:
        - label: Vitrin güncel ve temiz
        - label: Reyon düzeni standartlara uygun
        - label: Eksik ürün yok
        - label: Askı ve katlamalar kusursuz
  - type: checkboxes
    attributes:
      label: "Depo"
      options:
        - label: Depo düzenli
        - label: Yeni gelen ürünler etiketlendi
        - label: Stok fazlaları ayrıldı
  - type: checkboxes
    attributes:
      label: "Personel"
      options:
        - label: Vardiya listesi kontrol edildi
        - label: Kıyafet yönetmeliğine uygunluk
        - label: Günlük hedef paylaşıldı
  - type: checkboxes
    attributes:
      label: "Kasa"
      options:
        - label: POS cihazları çalışıyor
        - label: Gün sonu hazırlıkları tamam
        - label: Fiyat etiketleri güncel
