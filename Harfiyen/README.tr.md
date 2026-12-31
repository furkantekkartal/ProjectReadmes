# Harfiyen

Arkadaş geceleri için harf çarkı bilgi yarışması. Laptop TV'ye bağlanır, bir kişi klavyeden sunuculuk yapar, oyuncular sırayla saate karşı oynar. Her oyuncunun 29 harflik bir Türkçe çarkı ve üç dakikası var: her ipucunun cevabı o harfle başlar ya da o harfi içerir.

🇬🇧 English version: [README.md](README.md)

---

> ### 🎮 Canlı
>
> **Adres:** [https://harfiyen.furkantekkartal.com](https://harfiyen.furkantekkartal.com) · giriş yok
>
> 2026 yılbaşı gecesi beş kişilik bir arkadaş grubu için yapıldı. Ekran görüntülerindeki oyuncu adları örnek.

---

![Kurulum](images/01-setup.png)

## Oyun nasıl gider

1. **Kurulum:** 1–6 oyuncu seçilir ve adları yazılır, kategoriler (Müzik, Film & Dizi, Sanat & Edebiyat, Genel Kültür), zorluk (1–5), cevap yolu ve oyuncu başına süre (2–5 dakika, varsayılan 3) belirlenir.
2. **Sıra ekranı:** sıradaki oyuncunun adı TV'yi kaplar. Oyuncu hazır olunca sunucu <kbd>Boşluk</kbd>'a basar, saati başlar.
3. **Çark:** o anki harf parlar, ipucu büyük yazılır, cevap gizli kalır.
   - Doğru → harf yeşil olur, aynı oyuncu devam eder.
   - Yanlış → harf kırmızı olur, doğru cevap gösterilir, sıra geçer.
   - Pas → harf mor olur, sonraki turda yeniden gelir, sıra geçer.
   - Oyuncunun saati yalnız kendi sırasında işler.
4. Süresi ya da çarkı biten oyuncu çekilir. Herkes çekilince oyun biter: en çok doğru bilen kazanır, eşitlikte az yanlış yapan.

![Sıra ekranı](images/02-turn.png)
![Oyun](images/03-game.png)

## Cevap verme

- **Yazarak:** cevap kutusu hep hazır; yazıp <kbd>Enter</kbd>'a basılır. Küçük yazım hataları, büyük/küçük harf ve Türkçe harfler (Ç=C, Ş=S, Ğ=G, İ=I, Ö=O, Ü=U) sayılmaz; soyadı tek başına yeter ("Yılmaz" → Cem Yılmaz). İpucunda zaten yazan kelime tek başına cevap sayılmaz.
- **Sesli (Chrome / Edge):** mikrofona izin verilince doğru cevap söylendiği anda harf kendiliğinden yeşil olur; "pas" denince pas geçer. Duyulan başka söz kutuya yazılır, <kbd>Enter</kbd> ile karara bağlanır.
- **Sesli okuma:** harf ve ipucu Türkçe okunur, okurken saat bekler. Hoparlörden gelen okuma, mikrofonun duyduklarından ayıklanır.
- **Zorluk 1–5:** her ipucunun bir seviyesi var; oyun seçilen seviyeye en yakın ipuçlarını dağıtır.

## Sunucu tuşları (yazılı mod)

| Tuş | Ne yapar |
|---|---|
| <kbd>Enter</kbd> | Yazılan cevabı kontrol et |
| <kbd>Tab</kbd> ya da "pas" | Pas |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Doğru / yanlış say (sunucunun kararı) |
| <kbd>Ctrl+Z</kbd> | Son kararı geri al |
| <kbd>Esc</kbd> | Duraklat |

## Sunucu tuşları (yalnız sunucu modu)

| Tuş | Ne yapar |
|---|---|
| <kbd>D</kbd> | Doğru |
| <kbd>Y</kbd> | Yanlış |
| <kbd>P</kbd> | Pas |
| <kbd>Boşluk</kbd> | Cevabı göster / gizle (gösterilirken saat durur) · sıradaki oyuncuyu başlat |
| <kbd>G</kbd> | Son kararı geri al |
| <kbd>Esc</kbd> | Duraklat (devam, oyunu bitir, ana ekran) |
| <kbd>F</kbd> / <kbd>M</kbd> | Tam ekran / ses |

Her tuşun ekranda bir düğmesi de var, fareyle de oynanır.

![Doğru cevap](images/04-correct.png)
![Cevap gösterildi](images/05-answer-shown.png)
![Yanlış cevap](images/06-wrong.png)

## Sunucu ekranı

Cevap TV'de gizlidir. Laptop ekranı TV'ye *yansıtılmak* yerine *genişletilirse* **Sunucu ekranı ↗** laptopta kalan ikinci bir pencere açar: ipucunu cevabıyla gösterir, aynı Doğru / Yanlış / Pas düğmeleri vardır. İki pencere tarayıcının `BroadcastChannel`'ı üzerinden konuşur, sunucu gerekmez.

![Oyunun ilerleyen kısmı](images/07-later.png)

## Sorular

- Dört kategoride **551 Türkçe ipucu**; Türk alfabesinin her harfi her kategoride en az üç kez var. Ğ, I, Ö ve Ü gibi az kelimenin başladığı harflerde "içinde ... var" ipuçları kullanılır.
- 1–5 arası seviye, çoğu kolay–orta: bilinen Türk ve yabancı şarkılar, filmler, diziler, kitaplar, ressamlar, yerler ve gündelik bilgiler.
- Çarklar dağıtılırken bir ipucu, cevabını ele veren başka bir ipucuyla aynı çarka düşmez.
- Tarayıcı kullanılan ipuçlarını hatırlar; rövanşta önce kullanılmamış olanlar gelir.

![Sonuç](images/08-results.png)
![Tüm cevaplar](images/09-answers.png)

## Şarkı modu: Harfiyen Nota

Aynı sitede ikinci oyun, [/sarki](https://harfiyen.furkantekkartal.com/sarki) adresinde (ya da kurulum ekranının üstündeki **🎵 Şarkı**): Türkçe pop şarkıları saniyelik parçalardan bilmece.

- Her şarkı **½ saniyeyle** başlar. Bilen çıkmazsa 1, 2, 3, 4 ya da 5 saniyeye geçilir (`1`–`6` tuşları). Ne kadar az dinlerseniz o kadar çok puan: **10 / 8 / 6 / 4 / 3 / 2**.
- **Sırayla**: her şarkı sıradaki oyuncunun. **Kapışma**: herkes dinler, ilk bağıran alır, sunucu kimin bildiğini seçer.
- Şarkının adı yazılır ya da söylenir, çarktaki gibi toleransla kendiliğinden kontrol edilir (yazım hatası, büyük/küçük harf, Ç=C …). Yanlış cevabın cezası yok, dinlemeye devam edilir. Sözlü cevapta sunucu `Enter` ile cevabı açar ve karar verir: ✓, ½ (yalnız sanatçı, yarım puan) ya da ✗.
- Parça çalarken mikrofon kapalıdır; şarkı sözü cevap yerine geçmez.
- **162 şarkı**, 1990–2010 arası Türkçe pop, Deezer popülerliğine göre üç seviye (Kolay 57 · Orta 57 · Zor 48) ve Karışık. Rövanşta önce çalınmamış şarkılar gelir; bir oyunda bir sanatçıdan en çok iki şarkı.
- Ses dosyası barındırılmaz: oyun resmî 30 saniyelik önizlemeleri (Apple Music, yedeği Deezer) doğrudan onların sunucularından çalar ve baştaki sessiz açılışı atlar; her parça ilk gerçek notadan başlar.

![Harfiyen Nota kurulum](images/10-nota-setup.png)
![Dinleme](images/11-nota-listen.png)

## Teknik

- Statik sayfalar (`index.html` + `sorular.js`, `sarki.html` + `sarkilar.js`), düz JavaScript, derleme adımı ve bağımlılık yok. Sesler Web Audio API ile üretilir.
- Oyun durumu birkaç saniyede bir `localStorage`'a yazılır: sayfa yenilenirse ya da sekme kapanırsa kaldığı yerden devam eder.
- furkantekkartal.com ağ geçidinin arkasında bir `nginx:alpine` konteynerinde çalışır (proje 24).
