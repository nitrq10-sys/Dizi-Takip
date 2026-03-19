╔══════════════════════════════════════════════════════════════════════════════╗
║                          DİZİ TAKİP v4.0                                    ║
║                     © 2026 KemaL Arda — Tüm hakları saklıdır                ║
╚══════════════════════════════════════════════════════════════════════════════╝

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HAKKINDA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Dizi Takip; izlediğiniz yabancı dizi bölümlerini kayıt altına almanızı,
yeni sezon/bölüm takibi yapmanızı ve istatistik görüntülemenizi sağlayan
tek dosyalık, kurulum gerektirmeyen kişisel bir takip uygulamasıdır.

Tüm veriler tarayıcının localStorage'ında saklanır.
İnternet bağlantısı yalnızca TVMaze / TMDB API çağrıları için gereklidir.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
KURULUM & ÇALIŞTIRMA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. "dizi-tracker.html" dosyasını bilgisayarınıza kaydedin.
2. Herhangi bir modern tarayıcıda açın (Chrome, Edge, Firefox, Safari).
3. Kurulum, sunucu, Python, Node.js gerekmez — doğrudan çalışır.

NOT: Chrome/Edge, "Farklı Kaydet" (showSaveFilePicker) özelliği için
     yerel dosya olarak açılmış sayfalarda tam destek sağlar.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TEMEL KULLANIM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

■ URL İLE BÖLÜM EKLEME
  ─────────────────────
  Üstteki giriş kutusuna dizi bölüm URL'sini yapıştırıp Enter'a basın.

  Desteklenen siteler:
    • dizimag4.co / dizimag5.co
    • sezonlukdizi.net / sezonlukdizi2.com
    • yabancidizi.so / yabancidizi.tv / yabancidizi.pro
    • hdfilmcehennemi.nl
    • dizirix.net / dizibox.live / dizilla10.com
    • diziyo.cx / diziyo.site
    • dizist1.com / dizipub.com
    • turkanime.co (anime bölümleri)
    ve daha fazlası...

  Örnekler:
    https://dizimag4.co/gotham/4-sezon-5-bolum-izle-dizi.html
    https://yabancidizi.so/dizi/the-mentalist-izle-1/sezon-7/bolum-12
    http://sezonlukdizi.net/supernatural/13-sezon-8-bolum.html

  → Eklenen bölümden önceki TÜM bölümler ve sezonlar otomatik
    "izlendi" olarak işaretlenir.

■ DİZİ ADI İLE EKLEME
  ────────────────────
  URL yerine sadece dizi adını yazıp Enter'a basın.
  Örnek: "Tulsa King", "Silo", "Foundation"

  TVMaze veya TMDB'den arama sonuçları listelenir,
  seçtiğiniz dizi otomatik olarak eklenir ve tüm bölüm
  bilgisi çekilir.

■ MANUEL BÖLÜM İŞARETLEME
  ──────────────────────────
  Sağ panelde bölüm kartına tıklayın.
  → İzlendi işaretlenirken önceki tüm bölümler ve sezonlar
    da otomatik işaretlenir.
  → Tekrar tıklayarak işareti kaldırabilirsiniz.

■ TOPLU URL AKTARIMI
  ────────────────────
  Üstten "📥 Toplu Aktar" butonuna tıklayın.
  Her satıra bir URL gelecek şekilde yapıştırın, "Aktar"a basın.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ANA SEKMELER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📺 DİZİLER (ana sekme)
  • Sol panel: dizi listesi, arama filtresi, poster görselleri
  • Sağ panel: sezon sekmeleri, bölüm grid'i, puan, notlar
  • Backdrop görseli: açık dizi için arka plan otomatik yüklenir
  • Devam Et butonu: ilk izlenmemiş bölüme atlar
  • Dizi durum badge'i: ● Devam (yeşil) / ● Final (kırmızı) / ● Ara verilen (sarı)

📅 TAKVİM
  • Son 2 hafta + önümüzdeki 4 hafta görünümü
  • TVMaze'den çekilen yayın tarihleri
  • İzlenen bölümler soluk, yeni bölümler parlak gösterilir
  • Bölüme tıklayınca Diziler sekmesinde o bölüme atlar

📊 İSTATİSTİK
  • Toplam izlenen bölüm, kalan bölüm, genel tamamlanma oranı
  • Tahmini izleme süresi (42 dk/bölüm bazında)
  • En çok bölüm izlenen diziler (bar grafik)
  • En yüksek tamamlanma oranlı diziler (bar grafik)
  • Puanladığım diziler listesi

🗂 ARŞİV
  • Tamamlanan / ara verilen dizileri arşivle
  • Ana listede soluk görünür, "🗂 ARŞİV" etiketiyle belirtilir
  • Arşiv sekmesinde detay, puan ve notlar görüntülenebilir
  • İstediğiniz zaman arşivden çıkarabilirsiniz


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DİZİ DETAY PANELİ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ⭐ PUANLAMA
    Dizi başlığının altındaki yıldızlardan 1-5 arası puan verin.
    Aynı yıldıza tekrar basarsanız puan sıfırlanır.

  📝 NOTLAR
    Bölüm grid'inin altında otomatik kaydeden not alanı.

  ▶ DEVAM ET
    İlk izlenmemiş bölüme atlar. Sezon değişse bile doğru
    bölümü bulur.

  🗂 ARŞİVLE
    Diziyi arşive taşır. Tekrar basınca geri getirir.

  + Sezon / + Bölüm
    API'den veri gelmediyse manuel olarak sezon veya bölüm ekleyebilirsiniz.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
YENİ BÖLÜM TARAMA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  "⟳ Yeni Bölüm Tara" butonu:
  • Tüm diziler için TVMaze veya TMDB API'si sorgulanır
  • Yeni yayınlanan bölümler otomatik eklenir (izlenmemiş olarak)
  • Yeni sezonlar otomatik eklenir
  • Yeşil nokta ile listelenir
  • Uygulama açılışında otomatik tarama başlar


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SOL PANEL — YENİDEN BOYUTLANDIRMA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  • < / > butonu: tek tıkla tam daralt / genişlet
  • Sürükleme: panelin sağ kenarını tutup sürükleyin (50px - 400px)
  • 90px altına çekilince otomatik daralmış moda geçer


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AYARLAR
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  TMDB API Key (istege bagli - ucretsiz):
    Key girilirse : Turkce dizi adi, Turkce ozet, TMDB gorselleri
    Key girilmezse: TVMaze API kullanilir (Ingilizce)

  Key almak icin:
    1. https://www.themoviedb.org/signup adresine kayit olun
    2. Profil > Ayarlar > API > Developer Key talep edin
    3. Onaylanan key'i kopyalayip Ayarlar'a yapistirin

  Dil Secimi: Turkce (tr-TR) veya Ingilizce (en-US)


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
VERİ YEDEKLEMESİ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  YEDEKLE
    Chrome/Edge: "Farkli Kaydet" iletisim kutusu acar
    Diger tarayicilar: Indirilenler klasorune kaydedilir
    Format: JSON (dizi-takip-YYYY-AA-GG.json)

  YUKLE
    Onceki yedegi ice aktarir
    Mevcut verilerle akillica birlestirir (merge)
    Tekrar eden diziler uzerine yazilmaz, eksik bolumler eklenir


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GUNCELLEME GECMISI
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

v4.0  (Mart 2026)  KemaL Arda
  + Sol panel yeniden boyutlandirma (surukle + toggle butonu)
  + Arsivdeki diziler ana listede gorunur hale getirildi
  + Dizi devam durumu badge'leri (Devam / Final / Ara)
  + URL eklemede onceki sezonlar artik dogru isaretleniyor
  + Manuel toggle'da da onceki tum sezonlar isaretleniyor
  + Telif hakki eklendi

v3.0  (Mart 2026)  KemaL Arda
  + Dizi adiyla arama ve ekleme (TVMaze / TMDB)
  + 4 ana sekme: Diziler / Takvim / Istatistik / Arsiv
  + TMDB API entegrasyonu (Turkce icerik, key istege bagli)
  + Takvim gorunumu (2 hafta oncesi + 4 hafta sonrasi)
  + Istatistik ekrani (bar grafikler, tahmini izleme suresi)
  + Arsiv sistemi (ayri sekme + detay gorunumu)
  + Puanlama (1-5 yildiz)
  + Dizi notlari (otomatik kaydeden)
  + Devam Et butonu (ilk izlenmemis bolume atlar)
  + Ayarlar modali (TMDB key + dil secimi)
  + JSON ice/disa aktarma (merge destekli)
  + Kaydetme dialogu (showSaveFilePicker API)

v2.0  (Mart 2026)  KemaL Arda
  + TVMaze API entegrasyonu (ucretsiz, key gerektirmez)
  + Yeni bolum ve yeni sezon otomatik tespiti
  + Poster gorselleri sol listede
  + Backdrop (arka plan) gorseli sag panelde
  + Sol panel dizi arama/filtreleme
  + Toplu URL aktarimi
  + Bolum eklendiginde onceki bolumler otomatik isaretlenir
  + Yeni Bolum banner'i
  + Acilista otomatik tarama

v1.0  (Mart 2026)  KemaL Arda
  + Tarayici yer imlerinden dizi/bolum otomatik import
  + Coklu site URL tanima (dizimag, sezonlukdizi, yabancidizi vb.)
  + Sol panel dizi listesi + sag panel bolum grid'i
  + localStorage ile kalici veri saklama
  + Bolum izlendi/izlenmedi toggle
  + Sezon sekmeleri
  + Ilerleme cubugu


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TEKNİK BİLGİLER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Dosya          : dizi-tracker.html (tek dosya)
  Bagimlilik     : Yok (harici kutuphane kullanilmamistir)
  Font           : Google Fonts — Bebas Neue, Outfit (CDN)
  Veri saklama   : localStorage (tarayici bazli)
  API            : TVMaze (api.tvmaze.com)       — ucretsiz, key yok
                   TMDB   (api.themoviedb.org)   — ucretsiz, key gerekli
  Tarayici       : Chrome 90+  /  Edge 90+  /  Firefox 88+  /  Safari 15+


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LİSANS & TELİF
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  (c) 2026 KemaL Arda — Tum haklari saklidir.

  Bu yazilim kisisel kullanim amaciyla gelistirilmistir.
  Ticari amacla kullanilamaz, kaynak kodu izinsiz dagitilmaz
  ve degistirilerek baskasina ait gibi gosterilemez.

  TVMaze API : https://www.tvmaze.com/api  (CC BY-SA 4.0)
  TMDB API   : https://developer.themoviedb.org

══════════════════════════════════════════════════════════════════════════════
