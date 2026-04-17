Ürün Gereksinim Belgesi (PRD): AudioMind AI
Ürün: Gizlilik Odaklı, Hibrit Yapay Zeka Destekli Ses Analiz Asistanı - AudioMind AI
Hazırlayan: Mihriban Dursun
 
1. Ürün Özeti ve Stratejisi
AudioMind AI; derslerin, toplantıların ve mülakatların analiz edilmesi için geliştirilmiş bir hibrit yapay zeka çözümüdür. Apple Silicon (M1/M2/M3) ve modern NPU birimlerinin gücünü kullanarak; analiz sürecini yerelde (on-device) gerçekleştirirken, depolama ve yedekleme süreçlerini bulut (cloud) ile entegre ederek hem güvenliği hem de ölçeklenebilirliği sağlar.
 
2. Problem ve Değer Önerisi
Problem:
•	Bulut tabanlı STT (Speech-to-Text) araçlarının yüksek API maliyetleri ve veri gizliliği riskleri
•	Sadece yerelde çalışan uygulamaların sınırlı disk alanı ve arşivleme zorlukları
Değer Önerisi (Hibrit Çözüm):
•	İşlem (Compute): Yerel (Maksimum Gizlilik ve Sıfır Maliyet)
•	Depolama (Storage): Hibrit (Yerel Hız + Bulut Arşivleme Esnekliği)
 
3. Kullanıcı Personası
•	Akademik Kullanıcı (Öğrenci/Hoca): Ders kayıtlarını güvenli bir şekilde metne döküp, disk alanı dolmadan bulutunda saklamak isteyen kullanıcı
•	Gizlilik Öncelikli Profesyonel: Ses verisinin analiz sırasında üçüncü parti sunuculara gitmesini istemeyen ancak dökümlere her cihazdan erişmek isteyen profesyonel
 
4. MVP Kapsamındaki Fonksiyonel Gereksinimler
Modül	Özellik	Gereksinim Detayı
FR-1: Akıllı Veri Girişi	Format & Resampling	.m4a, .mp3 formatlarını kabul eder; torchaudio ile 16kHz’e dönüştürür
FR-2: Yerel Analiz (Edge)	Diarization & STT	Whisper ve Pyannote ile yerel GPU/MPS üzerinde analiz
FR-3: Hibrit Depolama	Cloud Sync	Verileri Google Drive / iCloud’a yedekleme
FR-4: Kaynak Yönetimi	Donanım Optimizasyonu	CPU/GPU yükünü izleyerek MPS önceliklendirme
 
5. Hibrit Sistem Mimarisi
AudioMind AI, “Privacy-First, Cloud-Supported” prensibiyle 3 katmanlı çalışır:
1.	Yerel Çıkarım (Local Inference):
Ses analizi tamamen cihaz üzerinde gerçekleşir
2.	Veri Senkronizasyonu (Sync Layer):
İşlenmiş veriler kullanıcı izniyle buluta aktarılır
3.	Hafif Erişim (Thin Client):
Verilere mobil/web üzerinden erişim sağlanır
 
6. Teknoloji Yığını
•	AI Motoru: Whisper (Small/Medium), Pyannote.audio
•	Hesaplama: PyTorch (MPS/CUDA), Torchaudio
•	Bulut: Google Drive API / iCloud SDK
•	Dil: Python 3.12
 
7. MVP Başarı Metrikleri
•	Analiz Hızı: 1:3 oran (15 dk ses = 5 dk analiz)
•	Gizlilik: 0 Byte veri dışarı çıkışı
•	Doğruluk: WER > %85
 
8. Gelecek Yol Haritası
V1.5: Local LLM Integration
•	Llama 3 / Mistral ile yerel metin işleme
•	Özet, aksiyon çıkarımı, imla düzeltme
V1.8: RAG Sistemi
•	Geçmiş notlar arasında arama
•	Soru-cevap desteği
V2.0: Fine-Tuning
•	Teknik terminoloji optimizasyonu
 
9. Kullanıcı Akışları (User Flow)
AudioMind AI, minimum kullanıcı müdahalesi ile maksimum otomasyon sağlayacak şekilde tasarlanmıştır. Sistem, teknik karmaşıklığı arka planda yönetirken kullanıcıya sade ve doğrusal bir deneyim sunar.
9.1 Temel Kullanım Senaryosu (Primary Flow)
1.	Uygulama Başlatma
    o	Kullanıcı masaüstü uygulamasını başlatır
    o	Sistem donanım kontrolü yapar (CPU/GPU/MPS uygunluğu)
2.	Ses Dosyası Yükleme
    o	Kullanıcı .mp3, .m4a formatında dosya yükler
    o	Drag & Drop veya dosya seçici desteklenir
3.	Otomatik Ön İşleme (Pre-processing)
    o	Ses dosyası 16kHz’e yeniden örneklenir
    o	Gürültü normalize edilir (opsiyonel)
    o	Uzun dosyalar segmentlere bölünür (chunking)
4.	Yerel Analiz Başlatma
    o	Whisper modeli ile STT işlemi başlatılır
    o	Pyannote ile konuşmacı ayrımı yapılır
    o	İşlem tamamen offline gerçekleştirilir
5.	Analiz Süreci Yönetimi
    o	Kullanıcıya ilerleme durumu (% progress bar) gösterilir
    o	Tahmini kalan süre sunulur
    o	Kullanıcı işlemi durdurabilir veya iptal edebilir
6.	Sonuçların Oluşturulması
    o	Zaman damgalı transkript oluşturulur
    o	Konuşmacı etiketleri atanır
o	Metin düzenlenebilir hale getirilir
7.	Kullanıcı Etkileşimi
    o	Kullanıcı metni görüntüler
    o	Manuel düzenleme yapabilir
    o	Belirli bölümleri işaretleyebilir (highlight)
8.	Dışa Aktarım (Export)
    o	TXT / PDF formatında çıktı alınabilir
o	Dosya adı ve format kullanıcı tarafından seçilir
9.	Bulut Senkronizasyonu (Opsiyonel)
o	Kullanıcı onayı ile veri buluta yüklenir
o	Senkronizasyon durumu kullanıcıya bildirilir

9.2	Alternatif Senaryolar
•	Düşük Donanım Senaryosu: Sistem otomatik olarak daha küçük model (Whisper tiny/base) kullanır
•	Uzun Kayıt Senaryosu (>1 saat): Ses segmentlere bölünerek paralel işlenir
•	Offline Kullanım Senaryosu: Tüm analiz işlemleri internet bağlantısı olmadan çalışır
 
10. Ürün Çıktıları (Outputs)
AudioMind AI, yalnızca ham veri üretmek yerine kullanıcıya anlamlı, yapılandırılmış ve işlenebilir çıktılar sunmayı hedefler.
10.1 MVP Çıktıları
1. Tam Transkript
    •	Ses verisinin metne dönüştürülmüş hali
    •	Paragraf yapısına uygun formatlama
    •	Noktalama işaretleri model tarafından tahmin edilir
2. Konuşmacı Ayrımı (Speaker Diarization)
    •	Metin içinde konuşmacı bazlı ayrım
    •	Format:
    [Speaker 1]: ...
    [Speaker 2]: ...
3. Zaman Damgaları (Timestamps)
    •	Belirli aralıklarla zaman bilgisi eklenir
    •	Özellikle uzun kayıtlar için navigasyon kolaylığı sağlar
4. Düzenlenebilir Metin Yapısı
    •	Kullanıcı metni manuel olarak düzenleyebilir
    •	Yanlış tanımlanan kelimeler düzeltilebilir
5. Dışa Aktarım (Export)
    •	TXT (düz metin)
    •	PDF (formatlı çıktı)
    •	Gelecekte: DOCX desteği


10.2 Gelecek Versiyon Çıktıları
    •	Otomatik Özet (Summarization)
    •	Aksiyon Maddeleri (To-Do Extraction)
    •	Anahtar Kelime Çıkarımı (Keyword Extraction)
    •	Konu Başlıkları (Topic Segmentation)
    •	Soru-Cevap Sistemi (RAG destekli)


10.3 Çıktı Kalite Kriterleri
    •	WER (Word Error Rate) < %15
    •	Konuşmacı doğruluğu ≥ %80
    •	Anlam bütünlüğü korunmuş metin
 
11. Risk Analizi 
AudioMind AI geliştirme sürecinde çeşitli teknik, sistemsel ve operasyonel riskler barındırmaktadır. Bu riskler ve karşı önlemler aşağıda detaylandırılmıştır.

11.1	.Teknik Riskler
	Model Doğruluğu
    •	Whisper small model, düşük kaliteli seslerde hata yapabilir
    •	Teknik terimlerde yanlış transkripsiyon riski vardır
Çözüm:
    •	Model fallback (tiny/base)
    •	Gelecekte fine-tuning

	Diarization Performansı
    •	Pyannote uzun kayıtlar için yavaş çalışabilir
    •	Konuşmacı karışıklıkları oluşabilir
Çözüm:
    •	Segment bazlı analiz
    •	Alternatif modellerin değerlendirilmesi
	Donanım Bağımlılığı
    •	Apple Silicon olmayan cihazlarda performans düşer
    •	GPU olmayan sistemlerde latency artar
Çözüm:
    •	CPU fallback
    •	Model küçültme

11.2 Sistem Riskleri
	Bellek Kullanımı (RAM)
    •	Uzun ses dosyaları yüksek RAM tüketir
    •	Memory overflow riski
Çözüm:
    •	Chunking (parçalama)
    •	Stream processing
	Depolama Problemleri
    •	Büyük ses dosyaları disk alanını doldurabilir
Çözüm:
    •	Otomatik sıkıştırma
    •	Eski dosyaların arşivlenmesi

11.3 Operasyonel Riskler
	Bulut Senkronizasyon Sorunları
    •	API limitleri
    •	Ağ kesintileri
Çözüm:
    •	Retry mekanizması
    •	Offline cache
	Kullanıcı Kaynaklı Problemler
    •	Düşük kaliteli ses
    •	Yanlış dosya formatı
Çözüm:
    •	Kullanıcı uyarı sistemi
    •	Minimum kalite kontrolü

11.4 Güvenlik ve Gizlilik Riskleri
    •	Verinin yanlışlıkla buluta aktarılması
    •	Yetkisiz erişim
Çözüm:
•	Kullanıcı onay mekanizması
•	Local-first veri politikası
•	Şifreleme (encryption)

