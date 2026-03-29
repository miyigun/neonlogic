# Neon Logic: Retro Edition

**Neon Logic**, retro bir arayüzle hazırlanmış, tarayıcıda çalışan **mantık/puzzle** oyunudur. Mekanik olarak “Lights Out” benzeri çalışır.

Amaç: **KONTROL** ızgarasını **HEDEF** ızgarası ile **birebir aynı** hale getirmektir.  
Bir hücreye dokununca/tıklayınca **kendi hücresi + 4 komşusu** (üst, alt, sağ, sol) birlikte toggle olur. Seviye arttıkça hedef desen daha fazla rastgele hamleyle üretildiği için zorluk artar.

---

## Özellikler

### 1. Lights-Out Tarzı Bulmaca (5×5)
- Yan yana iki adet 5×5 tablo:
  - **HEDEF:** kopyalamanız gereken desen
  - **KONTROL:** sizin tıklayarak değiştirdiğiniz desen
- Bir hücreye basınca:
  - kendisi
  - üst/alt/sağ/sol komşuları (sınır içindeyse) değişir

### 2. Sürekli Seviye İlerlemesi
- Kazandıkça seviye numarası artar
- Her seviyede yeni bir hedef desen üretilir
- Zorluk, hedefi üreten “karıştırma hamlesi” sayısıyla artar

### 3. İpucu Sistemi (“Röntgen”)
- **Röntgen (Tut)** butonuna basılı tutunca, çözümde basılması gereken hücreler işaretlenir
- İpucu sadece basılı tutulduğu süre boyunca görünür (mouse/touch)

### 4. Sıfırla & Pas Geç
- **Sıfırla (Tekrar):** sadece oyuncu ızgarasını temizler, hedef aynı kalır
- **Pas Geç:** bir sonraki seviyeye atlar ve yeni desen üretir

### 5. Ses
- `retro-gaming-271301.mp3` ile arka plan müziği
- Web Audio API ile üretilen basit tıklama/kazanma ses efektleri
- Müzik aç/kapat butonu (♪)

---

## Proje Yapısı

- `index.html` — oyunun tamamı (arayüz, stiller, mantık tek dosyada)
- `retro-gaming-271301.mp3` — arka plan müziği

---

## Başlangıç

Yerelde çalıştırmak için:

1. Repoyu klonlayın:
   ```bash
   git clone https://github.com/miyigun/neonlogic.git
   ```
2. Klasöre girin:
   ```bash
   cd neonlogic
   ```
3. Local server başlatın (önerilir):
   ```bash
   python -m http.server 8000
   ```
4. Tarayıcıda açın:
   - `http://localhost:8000`

> Not: Ses çalma davranışı tarayıcı izinlerine bağlıdır; local server ile daha stabil çalışır ve zaten müzik için ilk etkileşim gerekir.

---

## 🛠️ Kullanılan Teknolojiler
- HTML / CSS / JavaScript (tek sayfa)
- Google Fonts (Orbitron)
- Web Audio API (ses efektleri)
- MP3 (arka plan müziği)

---

## 📌 Notlar
- Oyun mantığı “KONTROL == HEDEF” eşleşmesine dayanır.
- “Çözüm haritası” oyun içinde takip edilir ve yaptığınız her hamlede güncellenir; Röntgen butonu bu haritayı gösterir.
- Mobil uyumlu olacak şekilde hücre boyutu responsive ayarlanmıştır.

---

## 📜 Lisans
MIT lisansı (LICENSE dosyasına bakınız).