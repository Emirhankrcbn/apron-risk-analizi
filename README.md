Apron Risk Analizi

Uçak yer hizmetlerinde (apron) risk analizi için web uygulaması ve apron fotoğraflarından eksik KKD ile riskli yakınlıkları tespit eden bir Colab prototipi. IE443 İş Sağlığı ve Güvenliği dersi (Grup 2) projesi kapsamında hazırlanmıştır.

Önemli: Bu çalışma kavramsal bir prototiptir. Gerçek bir havalimanı verisiyle eğitilmemiş ve saha koşullarında doğrulanmamıştır. Sonuçlar karar destek amaçlı örneklerdir, gerçek emniyet kararlarında kullanılmamalıdır.

İçindekiler
Neler var
Nasıl çalışır
Web uygulamasını çalıştırma
Colab görüntü analizi
Kurallar ve risk puanları
Sınırlılıklar
Kullanılan araçlar ve kaynaklar
Neler var
Dosya / klasör	Açıklama
index.html, style.css, app.js	Risk analizi web uygulaması (HTML, CSS, JavaScript)
colab/	Colab not defteri: veri seti indirme, eğitim ve Gradio arayüzü
best.pt	Colab'de eğitilen KKD tespit modeli (YOLOv8n)

Web uygulamasının özellikleri

Faaliyet, tehlike, olası sonuç, insan faktörü, mevcut kontrol, olasılık (1–5), şiddet (1–5), ilave önlem ve sorumlu girişi
Risk skorunun (olasılık × şiddet) ve seviyesinin otomatik hesaplanması
5×5 risk matrisi (hücrelerde kayıt sayısı), skora göre sıralı çubuk grafik ve kayıt tablosu
Tehlike ve ramak kala bildirim sekmesi, bildirimi tek adımda risk kaydına dönüştürme
Colab çıktısını (JSON) içe aktarma, CSV kopyalama
Kayıtlar yalnızca kullanıcının tarayıcısında saklanır

Seviyeler: 1–4 düşük, 5–9 orta, 10–16 yüksek, 17–25 çok yüksek.

Nasıl çalışır
Apron fotoğrafı
   ├─► Hazır YOLOv8n  → kişi, araç, uçak
   └─► Eğitilmiş YOLOv8n → yelek, baret, kulak koruyucu, ...
            │
            ▼
         Kurallar (eksik KKD, araca yakınlık)
            │
            ▼
     Risk kayıtları (olasılık × şiddet, JSON)
            │
            ▼
   Risk analizi uygulaması (matris, grafik, tablo)

Elle giriş de aynı uygulamaya kayıt ekler.

Web uygulamasını çalıştırma
Bu depoyu indirin veya klonlayın:
bash
git clone https://github.com/Emirhankrcbn/apron-risk-analizi.git
index.html dosyasına çift tıklayıp tarayıcıda açın. Kurulum gerekmez.
İsterseniz GitHub Pages ile yayınlayabilirsiniz (Settings → Pages → main / root).
Colab görüntü analizi
colab/ klasöründeki not defterini Colab'de açın ve çalışma zamanı olarak T4 GPU seçin.
!pip install ultralytics roboflow ile kurulumu yapın.
Roboflow API anahtarınızı hücreye yazın. Anahtarı depoya kaydetmeyin veya paylaşmayın.
Veri setini indirip YOLOv8n'i 30 epoch eğitin (yaklaşık 20–40 dakika). Hazır best.pt bu depoda mevcuttur, tekrar eğitmeden kullanabilirsiniz.
Gradio hücresini çalıştırın. Çıkan bağlantıda bir apron fotoğrafı yükleyin. Arayüz işaretlenmiş fotoğrafı, risk tablosunu ve JSON çıktısını verir.
JSON'u web uygulamasındaki Colab (YOLO) sonucunu içe aktar kutusuna yapıştırın.

Renk anlamları: yeşil kutu KKD tamam, kırmızı kutu eksik KKD, mavi araç, sarı uçak, açık mavi tespit edilen KKD.

Kurallar ve risk puanları

Olasılık ve şiddet değerleri modelden gelmez, yazarların uzman yargısıyla belirlenen sabit değerlerdir.

Kural	Koşul	Olasılık	Şiddet	Skor
Eksik yelek	Kişi kutusunda yelek tespit edilmedi	3	5	15
Eksik baret	Kişi kutusunda baret tespit edilmedi	3	4	12
Eksik kulak koruyucu	Kişi kutusunda kulak koruyucu tespit edilmedi	4	3	12
Eksik yelek, araç yakınında	Yelek yok ve kişi araca yakın	5	5	25
Kişi araca çok yakın	Uzaklık ≤ 0,25 × kişi boyu	4	5	20
Kişi araç yakınında	Uzaklık ≤ 0,75 × kişi boyu	3	5	15

Kutu yüksekliği 120 pikselden küçük kişiler değerlendirilmez.

Sınırlılıklar
Gerçek havalimanı verisi kullanılmadı. Eğitim veri seti ağırlıklı olarak havacılık dışı ortamlardan oluştuğu için apron fotoğraflarında doğruluk düşebilir, yanlış alarm ve kaçırılan tespitler olabilir.
Mesafeler derinlik bilgisi olmayan 2B görüntüden tahmin edilir.
Yelek, baret ve kulak koruyucu "görünmüyorsa eksik" varsayımıyla işaretlenir. Ayakkabı, eldiven ve gözlük tespit edilir ancak veri setinde "eksik" sınıfı olmadığı için eksiklikleri işaretlenmez.
Hız, sigara, takoz ve koni yerleşimi, yabancı cisim ve yakıt sızıntısı gibi kurallar fotoğraftan tespit edilmez.
Kişi görüntüleri işlendiği için gerçek kullanımda KVKK uyumu (aydınlatma, anonimleştirme) gerekir.
Kullanılan araçlar ve kaynaklar
Google Colab, Ultralytics YOLOv8, Gradio
Veri seti: [VERİ SETİNİN ADI, YAZARI], Roboflow Universe, [BAĞLANTI]. Lisans: [LİSANS]
Web uygulaması: HTML, CSS, JavaScript
Kod geliştirme sürecinde yapay zekâ asistanı Claude'dan (Anthropic) destek alınmıştır. Kodlar yazar tarafından çalıştırılmış, test edilmiş ve sonuçları yorumlanmıştır.

Kaynaklar

J. Redmon, S. Divvala, R. Girshick, and A. Farhadi, "You only look once: Unified, real-time object detection," in Proc. IEEE CVPR, 2016, pp. 779–788.
G. Jocher, A. Chaurasia, and J. Qiu, "Ultralytics YOLOv8," 2023. https://github.com/ultralytics/ultralytics
Yazarlar

IE443 İş Sağlığı ve Güvenliği, Grup 2 — Alara Tercan, Kiyan Rezazadeh, Emirhan Karaçoban, Denizhan Sancaktaroğlu, Aysema Yıldırım.

Yazılım ve görüntü analizi bileşeni: Emirhan Karaçoban.
