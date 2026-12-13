# Yıldız Kristalleri — Belge Tabanlı Soru-Cevap Asistanı (RAG)

Bu proje, **Yıldız Kristalleri** oyununun kural belgelerine dayanarak soruları yanıtlayan ve yalnızca belgelerde yer alan bilgilere dayalı cevap üreten bir RAG soru-cevap asistanıdır.

## Proje Dosyaları
- `asistan.ipynb`: Kütüphane kurulumları, metin parçalama (`RecursiveCharacterTextSplitter`), Gemini embedding (`gemini-embedding-001`), FAISS vektör indeksi, sistem talimatı, `chunk_size` deneyi ve Gradio arayüzü.
- `oyun_temel_kurallari.txt`: Oyunun amacı, hazırlık, tur akışı ve kazanma/beraberlik kuralları.
- `kartlar_ve_ceza_kurallari.txt`: Gözlem kartları, harita kartları ve kural ihlali cezaları.
- `prompts.md`: Kullanılan promptlar, `chunk_size` deney notları ve karşılaşılan hataların çözümleri.

## Çalıştırma Adımları
1. `asistan.ipynb` dosyasını Google Colab üzerinde açın.
2. `oyun_temel_kurallari.txt` ve `kartlar_ve_ceza_kurallari.txt` dosyalarını Colab oturumuna yükleyin.
3. API anahtarı hücresini çalıştırıp `getpass` kutusuna Gemini API anahtarınızı girin.
4. Parçalama, FAISS indeksi, soru-cevap fonksiyonu ve Gradio arayüzü hücrelerini sırayla çalıştırın.