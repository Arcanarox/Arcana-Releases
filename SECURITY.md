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

Web sitesi ([arcana-dock.vercel.app](https://arcana-dock.vercel.app)) ve veritabanı Vercel ve Neon üzerinde,
ABD'de çalışır. Tutulanlar:

- İstek ve öneri panosuna yazdıkların ve oyların
- Sıralamadaki takma adın ve skorun
- Gönderdiğin hata raporları

**IP adresin kaydedilmez.** Spam'i önlemek ve aynı kişinin iki kez oy vermesini engellemek için IP adresin ve
tarayıcı bilgin gizli bir anahtarla **tek yönlü** bir koda çevrilir. Bu koddan IP adresin geri çıkarılamaz.

Web sitesi çerez kullanmaz. Dil seçimin ve verdiğin oylar yalnızca kendi tarayıcında saklanır. Yazı tipleri
Google Fonts'tan yüklenir.

## 🧹 Bilgilerini silmek

- **Bilgisayarından:** Arcana'yı kapat, `Arcana.exe`'yi ve `%AppData%\Arcana` klasörünü sil. Hepsi bu kadar.
- **Sunucudan:** Takma adını, isteğini ya da hata raporunun numarasını [Discord](https://discord.gg/s8wB5ft3P)'dan
  yaz, silelim.

## 🛡️ Güvenlik

- Arcana'yı **yalnızca bu sayfadan ya da [resmi siteden](https://arcana-dock.vercel.app)** indir. Başka yerlerden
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

---

<details>
<summary><b>English</b></summary>

**Arcana doesn't track you.** No ads, no account, no usage statistics (telemetry).

**Stays on your PC** (in `%AppData%\Arcana`): your settings, a log file, anonymized error records, and your AI keys,
encrypted to your Windows account. What the dock shows (open windows, previews, the song playing, tray icons, battery,
brightness) is read live from Windows and never saved or sent.

**Goes online:**
- On start: an update check and the website address, both from GitHub. No personal data.
- Weather: the city or coordinates you chose go to Open-Meteo. Your location is only read with your permission.
- AI assistant: your question and your own key go only to the provider you picked.
- Leaderboard: the nickname, score and version, only if you choose "Send to leaderboard".
- Bug reports: only what you write and choose to include.
- Error reports: **only if you allow it.** Your user name, computer name, file paths, e-mail and IP addresses are
  removed first. You can see exactly what will be sent, and change this in Settings › Debugging.

**On the server** (Vercel and Neon, in the USA): requests, votes, leaderboard names and scores, and reports you send.
**Your IP address isn't stored**; it's turned into a one-way code to stop spam. The website uses no cookies.

**Delete your data:** remove `Arcana.exe` and the `%AppData%\Arcana` folder. To remove anything from the server,
message us on [Discord](https://discord.gg/s8wB5ft3P).

**Security:** only download Arcana from this page or the official website, and check the SHA-256 file. To report a
vulnerability, please DM the developer on Discord instead of posting it publicly.
</details>
