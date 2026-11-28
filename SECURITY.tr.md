<p align="center">
  <a href="SECURITY.md">🇬🇧 English</a> · <b>🇹🇷 Türkçe</b>
</p>

# 🔒 Gizlilik ve güvenlik

Arcana'nın hangi bilgileri kullandığını, neyin bilgisayarında kaldığını ve neyin internete gittiğini
burada açıkça anlatıyoruz. Kısaca: **Arcana seni takip etmez.** Reklam yok, hesap yok, kullanım istatistiği
(telemetri) toplanmaz. Bir şey internete gidiyorsa ya bir özelliği çalıştırmak için gerekiyordur ya da sen
göndermeyi seçmişsindir.

## 💻 Bilgisayarında kalanlar

Bu bilgiler hiçbir yere gönderilmez, yalnızca `%AppData%\Arcana` klasöründe durur:

| Ne | Neden |
|---|---|
| Ayarların (`config.json`) | Stil, tema, sabitlenen uygulamalar, seçtiğin şehir, oyun rekorların |
| Kayıt dosyası (`arcana.log`) | Bir sorun olduğunda neyin ters gittiğini görmek için |
| Hata kayıtları (`hatalar` klasörü) | Son hataların, **anonimleştirilmiş** olarak |
| Yapay zeka anahtarların | Windows hesabına bağlı şifrelemeyle (DPAPI) saklanır; başka bir kullanıcı ya da bilgisayar okuyamaz |

Dock'ta gördüğün şeyler (açık pencereler, pencere önizlemeleri, çalan şarkı, tepsi simgeleri, pil ve parlaklık)
Windows'tan anlık okunur ve **hiçbir yere kaydedilmez ya da gönderilmez.**

## 🌐 İnternete gidenler

| Ne zaman | Nereye | Ne gider |
|---|---|---|
| Her açılışta (kapatılabilir) | GitHub | Yeni sürüm var mı diye bakılır. Hiçbir kişisel bilgi gönderilmez. |
| Her açılışta | GitHub | Web sitesinin adresi (`site.json`) okunur. |
| Hava durumu açıksa | [Open-Meteo](https://open-meteo.com) | Seçtiğin şehir ya da konumun koordinatları. "Konumumu bul" dersen konum Windows'tan, **senin izninle** alınır. |
| Yapay zeka asistanını kullanırsan | Seçtiğin sağlayıcı (Anthropic, Google, xAI ya da OpenAI) | Yazdığın soru ve kendi anahtarın. Anahtar yalnızca o sağlayıcıya gider. |
| "Sıralamaya gönder" dersen | Arcana web sitesi | Yazdığın takma ad, skorun ve Arcana sürümü. |
| "Hata bildir" formunu gönderirsen | Arcana web sitesi ve geliştiricinin Discord kanalı | Yazdıkların, istersen iletişim bilgin ve istersen sistem özeti. |
| Hata kartında "Anonim gönder" dersen | Arcana web sitesi ve geliştiricinin Discord kanalı | Yalnızca hatanın türü, kodda nerede olduğu, Arcana ve Windows sürümü. |

### 🐞 Hata raporları nasıl anonimleştirilir?

Bir hata olduğunda Arcana **önce sana sorar.** "Ne gönderilecek?" bağlantısıyla gidecek metnin tamamını
görebilirsin. Göndermeden önce şunlar otomatik olarak silinir:

- Windows kullanıcı adın ve bilgisayarının adı
- Dosya ve klasör yolları (yalnızca dosya adı kalır)
- E-posta adresleri ve IP adresleri
- Bağlantılardaki ek bilgiler

Bunu istediğin zaman **Ayarlar › Hata ayıklama**'dan kapatabilir, açabilir ya da "sormadan gönder" yapabilirsin.

## 🗄️ Sunucuda ne tutulur?

Web sitesi ([arcanadock.com](https://arcanadock.com)) ve veritabanı Vercel ve Neon üzerinde,
ABD'de çalışır. Tutulanlar:

- Hesap açarsan: kullanıcı adın ve şifren; şifre geri çözülemeyen tek yönlü bir özet olarak saklanır (e-posta istenmez)
- Topluluk forumunda açtığın konular ve cevapların
- **Eşleş & oyna** sohbetleri: kayıtsız (misafir) sohbetler ve kaydetmediğin sohbetler **1 gün** sonra, kaydettiğin sohbetler **90 gün** sonra silinir. Misafir kimlikleri 2 gün sonra silinir. "Bildir"e basılan bir sohbetin son 30 mesajı incelenmek üzere yöneticiye gider.
- İstek ve öneri panosuna yazdıkların ve oyların
- Sıralamadaki takma adın ve skorun
- Gönderdiğin hata raporları

**IP adresin kaydedilmez.** Spam'i önlemek ve aynı kişinin iki kez oy vermesini engellemek için IP adresin ve
tarayıcı bilgin gizli bir anahtarla **tek yönlü** bir koda çevrilir. Bu koddan IP adresin geri çıkarılamaz.

Web sitesi izleme ya da reklam çerezi kullanmaz. Hesap açarsan ya da kayıtsız sohbet edersen, oturumun için tek bir çerez kullanılır.
Dil seçimin ve verdiğin oylar yalnızca kendi tarayıcında saklanır. "Şu an sitede" sayısı için tarayıcın rastgele bir numara üretir; sunucu bu numarayı yalnızca son görülme zamanıyla tutar ve 1 günde siler. Yazı tipleri
Google Fonts'tan yüklenir.

## 🧹 Bilgilerini silmek

- **Bilgisayarından:** Arcana'yı kapat, `Arcana.exe`'yi ve `%AppData%\Arcana` klasörünü sil. Hepsi bu kadar.
- **Sunucudan:** Takma adını, isteğini ya da hata raporunun numarasını [Discord](https://discord.gg/s8wB5ft3P)'dan
  yaz, silelim.

## 🛡️ Güvenlik

- Arcana'yı **yalnızca bu GitHub sayfasından ya da [resmi siteden](https://arcanadock.com)** indir. Başka yerlerden
  indirilen dosyalar değiştirilmiş olabilir.
- Her sürümde `Arcana.exe.sha256` dosyası bulunur. İndirdiğin dosyanın değişmediğini şöyle kontrol edebilirsin;
  çıkan kod sürüm sayfasındakiyle aynı olmalı:

  ```powershell
  Get-FileHash .\Arcana.exe -Algorithm SHA256
  ```

- Arcana henüz dijital olarak imzalanmadığı için Windows "bilinmeyen yayıncı" uyarısı verebilir:
  **Ek bilgi › Yine de çalıştır**.
- Güncellemeler yalnızca bu GitHub sayfasından iner.

### Güvenlik açığı bildirmek

Bir güvenlik açığı bulduysan lütfen herkese açık bir yerde paylaşma. [Discord](https://discord.gg/s8wB5ft3P)
üzerinden geliştiriciye **özel mesaj** at; en kısa sürede bakıp düzeltelim. Teşekkürler! 💜
