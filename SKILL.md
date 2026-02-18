---
name: lecture-script
description: 
  Üniversite hocaları için ders anlatım senaryosu oluşturma. Hoca PDF veya PPTX ders notlarını
  yükler, skill bunları öğrenci ilgisini canlı tutan bir anlatım metnine dönüştürür: günlük haya t örnekleri, matematiksel altyapı, sınav ipuçları, etkileşim noktaları (öğrencilere sorulacak sorular)   ve sahne yönergeleri ile zenginleştirilmiş, derste takip edilebilir bir senaryo üretir.
  Tetikleyiciler: "ders metni", "anlatım senaryosu", "lecture script", "ders anlatım",
  "derste takip edebileceğim metin", "öğrencilerin ilgisini çekecek", "teaching script".
  Herhangi bir üniversite dersi için kullanılabilir. Çıktı .md veya .docx olabilir.
---

# Lecture Script Generator

Üniversite hocalarının ders notlarını (PDF/PPTX) öğrenci odaklı, ilgi çekici bir anlatım senaryosuna dönüştüren skill.

## Fark: Ders Notu vs Anlatım Senaryosu

| Ders Notu | Anlatım Senaryosu (Bu Skill) |
|-----------|------------------------------|
| Öğrenciye verilen referans materyali | Hocanın derste takip edeceği metin |
| Kısa, maddeler halinde | Akıcı, konuşma diliyle yazılmış |
| Formüller listelenmiş | Formüller bağlam içinde türetilmiş |
| Statik | Etkileşim noktaları, sahne yönergeleri içerir |

## Tetikleme Koşulları

Bu skill şu durumlarda tetiklenir:
- Kullanıcı PDF/PPTX ders notları yükleyip "anlatım metni", "ders senaryosu", "lecture script" istediğinde
- "Öğrencilerin ilgisini çekecek bir metin hazırla" gibi ifadeler kullanıldığında
- "Derste takip edebileceğim bir akış oluştur" dendiğinde

## Workflow

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│ 1. Parse │──▶│2. Enrich │──▶│3. Script │──▶│4. Format │──▶│5. Output │
│  Input   │   │ & Plan   │   │  Write   │   │ & Polish │   │ Deliver  │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
```

### Step 1: Parse Input

1. Yüklenen dosyaları oku (PDF → text extraction, PPTX → slide-by-slide extraction)
2. İçeriğin dilini algıla (Türkçe/İngilizce/diğer) → çıktı aynı dilde olacak
3. Konuyu ve akademik alanı belirle
4. Slayt/sayfa sırasını ve konuların akışını çıkar
5. Formülleri, tanımları, örnekleri ve görsel açıklamaları kategorize et

### Step 2: Enrich & Plan

Her ana konu bloğu için zenginleştirme planla:

| Unsur | Açıklama | Yerleştirme Kuralı |
|-------|----------|-------------------|
| **Açılış Kancası** | Dikkat çekici soru, istatistik veya paradoks | Her büyük bölümün başında |
| **Günlük Hayat Örneği** | Öğrenci deneyimine yakın somut senaryo | Her soyut kavramdan sonra |
| **Matematiksel Altyapı** | Formülün sezgisel → formel türetimi | Formül ilk geçtiğinde |
| **Sınav İpucu** | Yaygın hata veya karıştırılan kavram uyarısı | Kritik kavramlardan sonra |
| **Etkileşim Noktası** | Öğrencilere yöneltilecek soru | ~10-15 dakikada bir |
| **Köprü Cümlesi** | Konular arası geçiş | Bölüm geçişlerinde |

**Web Araması (Opsiyonel):** Kullanıcı isterse (`--güncel-veri`, "güncel örnekler ekle" vb.)
web search ile ilgili konuda güncel istatistik, haber veya veri ekle. Kullanıcı istemezse
sadece yüklenen materyale bağlı kal.

### Step 3: Script Write

Anlatım metnini aşağıdaki yapıda oluştur:

```markdown
# [Ders Başlığı] — Anlatım Senaryosu

> **Ders:** [Ders adı ve kodu]
> **Konu:** [Bu haftanın konusu]
> **Kaynak:** [Yüklenen dosya adı]

---

## BÖLÜM 1 — [Bölüm Başlığı]

*[Sahne yönergesi: slayt referansı, tahta notu vb.]*

[Akıcı anlatım metni — konuşma diliyle, öğrenciye hitaben]

> 💡 **Günlük Hayat Örneği**
> [Somut, öğrenci hayatına yakın senaryo]
> **Ekonomik/Bilimsel Yorum:** [Kavramla bağlantı]

[Formül türetimi — sezgisel açıklama → formel gösterim]

$$
[formül]
$$

> ❓ **Etkileşim Noktası**
> *[Öğrencilere sorulacak soru ve beklenen tartışma yönü]*

> ⚠️ **Sınav İpucu**
> [Yaygın hata veya karıştırılan nokta]

---

## BÖLÜM N — KAPANIŞ VE ÖZET

[Dersin özeti, anahtar çıkarımlar, gelecek haftaya köprü]

### Gelecek Haftaya Hazırlık
[Kaynak materyalde varsa ödevler/okuma listesi]
```

### Step 4: Format & Polish

**Dil ve Ton Kuralları:**
- Hitap: Öğrencilere doğrudan ("Düşünün", "Dikkat edin", "Fark ettiniz mi?")
- Karmaşık kavramlar → önce sezgisel, sonra formel
- Sahne yönergeleri *italik* ve köşeli parantez içinde: *[Slayt 5'e geçin]*
- Kuru akademik dil yerine akıcı anlatım — ama akademik doğruluktan ödün verme
- Öğrenci sorularını önceden tahmin et ve metne yerleştir

**Matematiksel Gösterim:**
- Inline math: `$...$`
- Display math: `$$...$$` (başında ve sonunda boş satır)
- Türetimler adım adım, her adımda sözel açıklama
- Kompleks formülleri tablo veya aligned ortamında göster

**Callout Kutuları:**
- `💡` = Günlük hayat örneği
- `❓` = Etkileşim noktası (öğrenciye soru)
- `⚠️` = Sınav ipucu / yaygın hata
- `📌` = Kritik tanım veya formül
- `🔗` = Konular arası bağlantı (önceki/sonraki ders referansı)

### Step 5: Output & Deliver

**Format Seçimi:**
- Kullanıcı `.md` isterse → doğrudan markdown dosyası oluştur
- Kullanıcı `.docx` isterse → docx skill'ini kullanarak Word belgesi oluştur
- Kullanıcı format belirtmezse → varsayılan olarak `.md` üret, docx isteyip istemediğini sor

**Dosya Adlandırma:** `[konu-slug]_anlatim_senaryosu.[md/docx]`

## Zenginleştirme Referansları

Aşağıdaki referans dosyaları, alan-spesifik örnekler ve kalıplar için kullanılır:

| Dosya | İçerik |
|-------|--------|
| [references/enrichment-patterns.md](references/enrichment-patterns.md) | Açılış kancaları, günlük hayat örnekleri, geçiş kalıpları |
| [references/interaction-templates.md](references/interaction-templates.md) | Etkileşim noktası şablonları ve soru tipleri |

## Kalite Kontrol Listesi

Çıktıyı teslim etmeden önce şunları doğrula:

- [ ] Her soyut kavramdan sonra en az bir somut örnek var mı?
- [ ] Formüller bağlam içinde türetilmiş mi (sadece listelenmiş değil)?
- [ ] ~10-15 dakikalık anlatım aralıklarında etkileşim noktası var mı?
- [ ] Sınav ipuçları kritik kavramlara yerleştirilmiş mi?
- [ ] Bölüm geçişleri köprü cümleleriyle bağlanmış mı?
- [ ] Dil tutarlı mı (baştan sona aynı dil)?
- [ ] Kaynak materyaldeki tüm ana konular kapsanmış mı?
- [ ] Matematiksel gösterim doğru ve tutarlı mı?
- [ ] Sahne yönergeleri (slayt referansları) uygun yerlere eklenmiş mi?

## Önemli Notlar

1. **Sadık kal, ama zenginleştir:** Kaynak materyaldeki içeriği atla veya değiştirme — üstüne ekle.
2. **Akademik doğruluk:** Günlük hayat örnekleri basitleştirme içerebilir ama yanlış olmamalı.
3. **Hoca özgürlüğü:** Metin bir öneri, katı bir senaryo değil. Hoca kendi tarzına uyarlayabilmeli.
4. **Uzunluk:** Kaynak materyalin ~2-3 katı uzunlukta bir çıktı hedefle (zenginleştirmeler nedeniyle).
5. **Çoklu dosya:** Birden fazla dosya yüklendiyse içerikleri birleştirip tutarlı tek bir senaryo üret.
