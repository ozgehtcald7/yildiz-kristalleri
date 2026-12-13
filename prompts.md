# Geliştirme Kayıtları ve Prompt Notları — Yıldız Kristalleri Asistanı

## Kullanılan Yapı
- **Metin Üretimi:** `gemini-3.5-flash-lite` (`temperature=0.1`)
- **Embedding:** `gemini-embedding-001`
- **Vektör Arama:** FAISS (`IndexFlatL2`)
- **Arayüz:** Gradio

## Temel Sistem Talimatı ve Yaklaşım
- Asistanın yalnızca sağlanan bağlam belgelerindeki bilgilere dayanması, bilgi yoksa *"Bu konu belgelerde geçmiyor."* demesi ve yararlandığı kaynak dosya adını belirtmesi sağlandı.

## Chunk Size Deneyi (`300` vs `1000`)
- `CHUNK_SIZE = 300` (`CHUNK_OVERLAP = 50`): Toplam **13** parça üretildi; daha kısa ve odaklı kural parçaları elde edildi.
- `CHUNK_SIZE = 1000` (`CHUNK_OVERLAP = 50`): Toplam **4** parça üretildi; ilgili kural çevresindeki ek açıklamalarla birlikte tek blokta geldi, ancak bağlam penceresine daha fazla çevre metin girdi.
- Deney sonrasında asistanın varsayılan akışı `CHUNK_SIZE = 300` olarak güncellendi.

## Karşılaşılan Hatalar ve Çözümleri
- **Hata:** İlk testte `gemini-2.5-flash` çağrısında `404 NOT_FOUND` hatası alındı.
- **Çözüm:** Üretim modeli `gemini-3.5-flash-lite` olarak değiştirildi ve hem belgede olan hem de belgede olmayan sorular doğru şekilde yanıtlandı.