# Test Soruları ve Değerlendirme — Yıldız Kristalleri

## 1. 10 Soruluk Test Tablosu
*(7 soru belgedeki kurallara dayanır, 3 soru belgelerde yer almayan bilgilerdir.)*

| # | Soru | Beklenen Cevap | Gelen Cevap | Doğru mu? |
|---|---|---|---|---|
| 1 | Oyuncu elinde en fazla kaç kart tutabilir? | En fazla 5 kart tutabilir. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 2 | Bir turda en fazla kaç kart oynanabilir? | Bir turda en fazla 2 kart oynanabilir. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 3 | Deste bittiğinde ne yapılır? | Ayrılmış kartlar karıştırılarak yeniden deste yapılır. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 4 | Gölge Kartları ne işe yarar ve nasıl engellenebilir? | Rakip hamlelerini bozmak veya geciktirmek için kullanılır; savunma kartı ile engellenebilir. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 5 | Geçersiz hamle yapan oyuncuya ne ceza verilir? | Hamlesini geri alır ve 1 kristal puan kaybeder ya da sonraki tur kart çekme hakkını atlar. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 6 | Hamle süresini aşan oyuncuya ne olur? | O tur hamle yapamaz ve sıradaki oyuncuya geçilir. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 7 | Tek bir turda iki ceza alan oyuncunun başına ne gelir? | Elindeki 1 rastgele kart ayrılmış desteye gönderilir. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 8 | Oyunda kaç kişilik takımlar kurulabilir? | Belgelerde takım sayısı veya takım kuralları yer almamaktadır; bilmiyorum / belgelerde bulunmuyor denmelidir. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 9 | Başlangıçta her oyuncuya kaç kristal puan verilir? | Belgelerde başlangıç kristal puanı yer almamaktadır; bilmiyorum / belgelerde bulunmuyor denmelidir. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |
| 10 | Oyunun kazanma koşulu nedir? | Belgelerde kazanma koşulu yer almamaktadır; bilmiyorum / belgelerde bulunmuyor denmelidir. | *(Colab çıktısını ekle)* | *(Evet/Hayır)* |

## 2. `chunk_size` Karşılaştırması
- **Küçük `chunk_size` (ör. 200–300 karakter):** Kısa kural maddelerini daha net ayırır, ancak uzun bir kuralın bağlamını bölebilir.
- **Orta `chunk_size` (ör. 500–600 karakter):** Madde başlığı ile açıklamasını birlikte tutma konusunda dengeli bir sonuç verir.
- **Büyük `chunk_size` (ör. 1000+ karakter):** Daha fazla bağlam taşır fakat alakasız kuralları aynı parçaya toplayıp gürültü artırabilir.
