# SZÜ Sosyal Hizmet – Dosya Düzeni

## Yapı
- `index.html` : Ana sayfa. Çift tıklayıp tarayıcıda aç.
- `00-Genel/` : Belgeler, ders programı, akademik takvim, burs/başvurular
- `1-Sinif` … `4-Sinif/` : Her sınıfın Güz ve Bahar dönemi klasörü
- `90-` … `93-` : Staj, sertifika, gönüllülük, araştırma
- `99-Arsiv/` : Biten dönemlerin eski dosyaları

## Yeni ders ekleme
1. İlgili dönem klasörüne gir (örn. `1-Sinif/Guz-Donemi/`)
2. `_Ders-Sablonu` klasörünü kopyala
3. Adını dersin adı yap (örn. `Sosyal-Hizmete-Giris`)

Her dersin içinde: `Notlar`, `Odevler`, `Sinavlar`, `Kaynaklar`

## Dosya adlandırma önerisi
`2026-12-04_Ders-Adi_Odev-1.pdf` (tarih önce gelirse sıralama düzgün olur)

## GitHub Pages'de yayınlama
1. github.com'da yeni bir repository oluştur (örn. `sosyal-hizmet-dosyam`)
2. Bu klasörün İÇİNDEKİLERİ (klasörün kendisini değil) repoya yükle
   - Web: "Add file > Upload files" ile sürükle-bırak
3. Settings > Pages > Source: "Deploy from a branch"
4. Branch: `main`, klasör: `/ (root)` > Save
5. 1-2 dakika sonra adres: `https://KULLANICI-ADIN.github.io/sosyal-hizmet-dosyam/`

Not: Git boş klasörleri takip etmez; bu yüzden her klasörde bir `index.html` var. Yeni klasör eklersen o klasöre de `index.html` koy.
