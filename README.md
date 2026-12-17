# 📱 Dijitalleşen Dünyada Yalnızlık: Sosyal Medya Kullanımı ve Yalnızlık Algısı Üzerine Uçtan Uca Kategorik Veri Analizi

> **Sıfırdan anket tasarımı, $n = 385$ gerçek katılımcıdan özgün veri toplama ve 9 farklı ileri kategorik istatistiksel yöntemin (R & IBM SPSS) bir arada uygulandığı uçtan uca bir veri bilimi ve istatistik araştırması.**

**Hacettepe Üniversitesi İstatistik Bölümü — İST470 Kategorik Veri Çözümlemesi** dersi dönem sonu projesi kapsamında, hazır veri seti kullanmak yerine **kendi araştırma hipotezlerimizi kurarak, kendi anketimizi tasarlayıp sahadan veri toplayarak** gerçekleştirdiğimiz kapsamlı bir çalışmadır.

---

## 🎯 Neden Bu Çalışma?

Üniversite gençliği arasında "gurbette yaşamak yalnızlaştırır" ve "sosyal medya insanları birbirine bağlar" şeklinde iki yaygın kabul vardır. Biz bu çalışmada şu temel sorunun peşine düştük:

> **Hacettepe Üniversitesi Beytepe Kampüsü öğrencilerinin yalnızlık algısını gerçekten fiziksel mekan (aileden uzakta/yurtta yaşamak) mı belirliyor, yoksa ekran başında geçirilen dijital tüketim süresi mi?**

---

## 🛠️ Uçtan Uca Araştırma Süreci (Sıfırdan Veriye, Veriden Modele)

Bu proje yalnızca istatistiksel testlerin koşturulmasından ibaret değildir; bir istatistiksel araştırmanın tüm yaşam döngüsünü kapsar:

1. **Özgün Anket Tasarımı:** Demografik yapı, ikametgah durumu, dijital tüketim alışkanlıkları ve öznel yalnızlık algısını ölçen, **KVKK mevzuatına tam uyumlu ve anonim 18 soruluk** dijital anket formu sıfırdan kurgulandı.
2. **Teorik Örneklem Hesabı ve Saha Toplama:** Beytepe Kampüsü evreni ($N \approx 50.000$) için %95 güven düzeyi, %5 hata payı ve maksimum varyans ($p=q=0.5$) altında hesaplanan **minimum 381 kişilik** teorik eşik aşılarak **$n = 385$ geçerli katılımcıya** ulaşıldı.
3. **Çift Platformlu İleri Modelleme:** Görselleştirme, simülasyonlu testler ve algı haritaları için **R** (`FactoMineR`, `vcd`, `DescTools`); çok değişkenli kategorik modeller ve hiyerarşik log-lineer elemeler için **IBM SPSS Statistics** kullanıldı.

---

## 📊 Örneklemden Çarpıcı Kesitler ($n = 385$)

- **Mekansal Dağılım:** Katılımcıların **%65.7'si** ($n = 253$) yurt veya öğrenci evinde (gurbette), **%34.3'ü** ($n = 132$) Ankara'da ailesiyle yaşamaktadır.
- **Yoğun Dijital Tüketim:** Öğrencilerin **%84.7'si** günde en az 2 saat sosyal medya kullanmaktadır (`199` kişi 2–5 saat, `127` kişi 5+ saat, yalnızca `59` kişi 0–2 saat).
- **Platform Baskınlığı:** Kampüste **Instagram (%60.0)** açık ara liderdir; onu TikTok (%15.6) ve Twitter/X (%13.5) takip etmektedir.
- **Yalnızlık Profili:** `212` öğrenci kendini *Orta Derece Yalnız*, `145` öğrenci *Hiç Yalnız Değil*, `28` öğrenci ise *Çok Yalnız* olarak tanımlamıştır.

---

## 🔬 Uygulanan İstatistiksel Yöntemler ve Temel Bulgular

Çalışmada tek bir testle yetinilmeyip, elde edilen bulgular 9 farklı kategorik yöntemle çapraz olarak doğrulanmıştır:

| Analiz Yöntemi | İncelenen İlişki | Temel İstatistikler | Kritik Bulgu |
| :--- | :--- | :--- | :--- |
| **2×2 Fisher'ın Kesin Testi** | İkametgah × Yalnızlık | $OR = 0.895$, %95 GA $[0.568,\; 1.414]$, $p = 0.658$ | **Anlamsız:** Tek başına gurbette yaşamak yalnızlık için bağımsız bir risk faktörü değildir. |
| **3×3 Ki-Kare & 10.000'lik Monte Carlo** | SM Süresi × Yalnızlık | $\chi^2 = 22.942$, $df = 4$, $p = 0.00013$ (MC $p < 0.001$) | **Çok Güçlü İlişki:** Ekran süresi ile yalnızlık arasında tesadüfi olmayan güçlü bir bağımlılık vardır. |
| **Sıralı İlişki Katsayıları** | SM Süresi × Yalnızlık | Somers' $d = 0.216$, Gamma $= 0.386$, $\tau_b = 0.226$ ($p < 0.001$) | **Pozitif Yönlü:** Kullanım süresi arttıkça yalnızlık algısı sistematik olarak yükselmektedir. |
| **Düzeltilmiş Artık & Mozaik Grafik** | Hücre Bazlı Sapmalar | Düşük–Hiç Yalnız ($d = +3.15$), Yüksek–Hiç Yalnız ($d = -4.21$) | İlişkiyi tetikleyen asıl odak, 5+ saat kullananlarda "Hiç Yalnız" grubunun sert biçimde erimesidir. |
| **Yerel Odds Oranı (Uç Gruplar)** | 0–2s vs. 5+s × Hiç vs. Çok Yalnız | **$OR = 7.966$**, %95 GA $[1.668,\; 38.034]$ | **~8 Kat Fark:** Düşük kullanıcıların "Hiç Yalnız" hissetme olasılığı yoğun kullanıcılara göre ~8 kat yüksektir. |
| **Uyum Analizi (FactoMineR)** | 2 Boyutlu Algı Haritası | Boyut 1 toplam ataletin **%99.78**'ini açıklamaktadır | Yatay eksende *Düşük/Hiç Yalnız* ile *Yüksek/Çok Yalnız* profilleri net biçimde iki zıt kutba ayrışmaktadır. |
| **Ordinal Lojistik Regresyon (PLUM)** | Yaş, Mekan, Platform, Süre $\rightarrow$ Yalnızlık | $\chi^2 = 8.307$ ($p = 0.404$), Nagelkerke $R^2 = 0.026$, Paralellik $p = 0.508$ | Varsayım sağlansa da çok değişkenli model anlamsızdır; yalnızlık sadece ekran süresiyle açıklanamaz. |
| **Hiyerarşik Log-Lineer (8 Model)** | İkametgah × Süre × Yalnızlık | Final Model: `(Süre * Yalnızlık, İkametgah)`, $LR = 23.627$ ($p = 0.483$) | **Kısmi Bağımsızlık:** Geriye doğru elemede tüm ikametgah etkileşimleri elenmiş, yalnızca `Süre × Yalnızlık` kalmıştır. |
| **Poisson Satır Etki & Tekdüze İlişki** | Platform × Yalnızlık & Süre × Yalnızlık | Satır Etki $S_1, S_2, S_3 > 0.05$; Tekdüze Skor $= 0.167$ ($p = 0.138$) | Hangi platformun kullanıldığı fark yaratmamakta; süre-yalnızlık ilişkisi sabit ivmeli (tekdüze) seyretmemektedir. |

---

## 💡 Büyük Resim: Bu Araştırma Bize Ne Söylüyor?

- **Fiziksel Gurbet Değil, Dijital Tüketim:** Beklentilerin aksine, aileden uzakta yurtta veya öğrenci evinde kalmak yalnızlık algısını tek başına artırmamaktadır. Kampüs içi sosyal ağlar ve dijital iletişim fiziksel mesafeyi dengelemektedir.
- **Sosyal Medya Paradoksu:** İki değişkenli analizler, mozaik grafikler ve uyum haritası; günde 5 saatten fazla ekran başında kalan öğrencilerin yalnızlık kutbunda yoğunlaştığını açıkça ortaya koymaktadır.
- **Çok Boyutlu Gerçeklik:** Ordinal lojistik regresyonun düşük açıklayıcılık oranı (%2.6) ve tekdüze ilişki modelinin anlamsız çıkması, yalnızlığın yalnızca ekran süresiyle açıklanamayacağını; kişilik, sosyal destek ve psikolojik dayanıklılık gibi çok boyutlu faktörlerle şekillendiğini göstermektedir.

---

## 📁 Depo İçeriği

- `presentation.pdf` — Tüm grafikler, R/SPSS çıktıları, algı haritaları ve istatistiksel yorumları içeren 34 sayfalık proje sunumu
- `survey_form.pdf` — Sıfırdan tasarlanan 18 soruluk KVKK uyumlu orijinal anket formu
- `spss_output.pdf` — PLUM, Hiyerarşik Log-Lineer, Poisson Satır Etki ve Tekdüze İlişki modellerine ait tam SPSS çıktıları ve syntax komutları
- `dataset.sav` — Sahadan toplanan anonimleştirilmiş anket veri seti ($n = 385$)

## 🧰 Kullanılan Araçlar
`R` (`FactoMineR`, `vcd`, `DescTools`) • `IBM SPSS Statistics`

---

## 👥 Yazarlar
- **Muzaffer Kaan Karcı** — Hacettepe Üniversitesi, İstatistik Bölümü
- **Emine Ebrar Kurtoğlu** — Hacettepe Üniversitesi, İstatistik Bölümü
```[cite: 143, 144, 145, 146, 147, 149, 150, 151, 153, 157, 161, 163, 164, 167, 168, 169, 170, 171, 173, 174]

Bunun aynı havada İngilizce versiyonunu da istersen hemen çıkarayım.
