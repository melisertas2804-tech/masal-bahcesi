# Masal Bahçesi — Final Projesi

**Melis Ertaş**  
Görsel İletişim Tasarımı, Programlamaya Giriş

Masal Bahçesi, sekiz Anadolu halk masalını günümüz Türkçesinde bir araya getiren, masal kitabı estetiğine sahip dijital okuma deneyimidir. Finalde vizedeki katalog, arama, filtre, favoriler, illüstrasyonlar ve okuma ayarları korunmuş; Python metin analizi, etkileşimli görselleştirme ve MediaWiki API entegre edilmiştir.

[![Notebook'u Colab'de aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/melisertas2804-tech/masal-bahcesi/blob/main/masal_analizi_final.ipynb)

## Çalıştırma

- index.html dosyasını bir tarayıcıda açın. Sunucu veya API anahtarı gerekmez.
- Yerel metinler, grafikler, öneriler, favoriler, karakter ağı ve Plotly etkileşimli grafik internet olmadan çalışır.
- Vikipedi sözlüğünün canlı açıklama/resim özelliği internet bağlantısı ister. Bağlantı olmadığında yerel kelime sayımları ve masal bağlantıları görünür kalır.

## Final dosyaları

- index.html: HTML, CSS, JavaScript, masallar, özgün suluboya görselleri, Python'dan üretilen grafikler ve veri blokları.
- masal_analizi_final.ipynb: veri kümesi, Python analizi, grafikler, yorumlar, veri doğrulamaları ve HTML'yi güncelleme fonksiyonu.
- README.md: proje açıklaması.

## Vize dosyaları

- masal-bahcesi.html: vizede teslim edilen sayfa, karşılaştırmak için duruyor.
- 86250005_MelisErtas_vize.pdf ve rapor/: vize raporu.
- hafta2 – hafta6: haftalık ders çalışmaları.
- [Vize sunum videosu](https://www.youtube.com/watch?v=kvkJe2wEb3k)

## Analiz ve yönteme ilişkin bulgular

8 masal incelendi. Tokenization sonunda 2.816 kelime vardı. Stop word temizliğinden sonra 1.479, anlamsız kelime temizliğinden sonra 1.200 kelime kaldı. Seçili isimlere kural tabanlı kök eşleme uygulandı. Tam Türkçe biçimbirim analizi yapılmadığı için yöntem bazı ekli biçimleri kaçırabilir.

- En sık temizlenmiş sözcük: kız (39 kez).
- En uzun: İncili Çadır (463 kelime, yaklaşık 5 dk).
- En kısa: Derviş (232 kelime, yaklaşık 3 dk).
- TF-IDF ve kosinüs benzerliğiyle en yakın iki masal: İncili Çadır ve Öksüz Kız (%45,3).
- Tırnak içi kelime oranı en yüksek masal: Felek (%26).
- Sözlük 33 seçili kelimenin her masaldaki kullanım sayısını içerir.

Bu oranlar koleksiyonun sözcük dağılımını ölçer; tüm Türk masallarına veya kullanıcı duygusuna genellenemez. Okuma süresi, 100 kelime/dakika varsayımına dayalı tahmindir. Duygu sözcükleri küçük, açık bir liste üzerinden eşleştirilir.

## Google Colab'de yeniden üretim

1. Yukarıdaki “Colab'de aç” düğmesine tıklayın.
2. Çalışma zamanı → Tümünü çalıştır. 20 kod hücresi veriyi, tabloları, yedi statik grafiği, Plotly grafiğini, karakter ağını ve JSON bloklarını üretir.
3. Siteyi güncellemek için son hücredeki # html_guncelle() satırının başından # işaretini kaldırın ve yalnızca o hücreyi tekrar çalıştırın.
4. Dosya yükleme kutusunda güncel index.html dosyasını seçin. Kod bütün yeni grafik, açıklama ve JSON bloklarını yeniden gömerek index.html dosyasını indirir.

## API entegrasyonu

Sözlük Türkçe Vikipedi MediaWiki Action API kullanır. JavaScript fetch() işlevi action=query, prop=extracts|pageimages|info, origin=* ve titles parametreleriyle GET isteği gönderir. Dönen JSON yanıtından özet, kaynak URL ve varsa küçük görsel ekrana aktarılır; yanıt kullanılabilir değilse hata mesajı, yeniden deneme ve yerel analiz bilgisi gösterilir.

Resmi dokümantasyon:
- https://www.mediawiki.org/wiki/API:Query
- https://www.mediawiki.org/wiki/Extension:PageImages
- https://www.mediawiki.org/wiki/API:Cross-site_requests

## Kaynaklar

- Masallar: [T.C. Kültür Portalı](https://www.kulturportali.gov.tr/)
- Sözlük açıklamaları ve resimleri: [Vikipedi](https://tr.wikipedia.org/) (CC BY-SA)
