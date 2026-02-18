# 📝 Lecture Script Generator

Üniversite hocalarının ders notlarını (PDF/PPTX) öğrenci odaklı, ilgi çekici bir **anlatım senaryosuna** dönüştüren Claude skill'i.

## Ne İşe Yarar?

Ders slaytlarınızı veya PDF notlarınızı yükleyin — derste takip edebileceğiniz, öğrenci ilgisini canlı tutan bir anlatım metni alın.

| Girdi | Çıktı |
|-------|-------|
| Kuru slaytlar, formül listeleri | Akıcı anlatım senaryosu |
| Tanımlar | Sezgisel açıklamalar + günlük hayat örnekleri |
| Formüller | Adım adım türetimler |
| — | Etkileşim noktaları (öğrenciye sorular) |
| — | Sınav ipuçları ve yaygın hata uyarıları |

## Ders Notu vs Anlatım Senaryosu

Bu skill **ders notu üretmez** — hocanın derste takip edeceği **sahne senaryosu** üretir.

- 💡 Günlük hayat örnekleri
- ❓ Öğrencilere sorulacak sorular (etkileşim noktaları)
- ⚠️ Sınav ipuçları / yaygın hatalar
- 📌 Formül türetimleri (sezgisel → formel)
- *[Sahne yönergeleri]* — hangi slaytın ne zaman açılacağı

## Kurulum

1. Bu repoyu Claude.ai'da **Settings → Custom Skills** bölümünden ekleyin
2. Ders notlarınızı (PDF/PPTX) yükleyin
3. "Anlatım senaryosu hazırla" deyin

## Kullanım Örnekleri

```
📎 makroekonomi_hafta2.pdf
"Bu notlar için ders anlatım senaryosu oluştur"
```

```
📎 fizik101_slaytlar.pptx
"Öğrencilerin ilgisini çekecek bir ders metni hazırla, güncel örnekler de ekle"
```

```
📎 hukuk_anayasa.pdf
"Lecture script oluştur, docx olarak ver"
```

## Özellikler

- **Otomatik dil algılama** — Türkçe not yüklerseniz Türkçe, İngilizce yüklerseniz İngilizce üretir
- **Herhangi bir alan** — İktisat, mühendislik, hukuk, tıp, fen bilimleri...
- **Çıktı formatı** — Markdown (.md) veya Word (.docx)
- **Güncel veri (opsiyonel)** — "Güncel örnekler ekle" derseniz web araması yapar
- **Kaynak materyale sadık** — İçeriği değiştirmez, üstüne zenginleştirir

## Dosya Yapısı

```
lecture-script/
├── SKILL.md                              # Ana skill tanımı
└── references/
    ├── enrichment-patterns.md            # Açılış kancaları, örnekler, geçiş kalıpları
    └── interaction-templates.md          # Etkileşim noktası ve sınav ipucu şablonları
```

## Lisans

MIT
