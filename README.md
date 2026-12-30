# Konuşan Karakter

Claude'a kendi konuşan karakterini yaptırman için tek dosyalık başlangıç. Kurulum yok, tarayıcıda açılıyor.

*A single offline HTML file for making a talking character with Claude: edit the drawing functions, add your voice, export a lip-synced MP4. Code and rules are in Turkish.*

![Robot, çay bardağı, baykuş ve kaktüs](gorsel/karakterler.jpg)

## Nasıl kullanılır

1. [`karakter-baslangic.html`](karakter-baslangic.html) dosyasını aç, sağ üstteki **Download raw file** düğmesiyle indir.
2. Dosyayı Claude'a ver ve şunu yaz:

   > Bu dosyadaki kurallara uy. Robotun yerine konuşan bir baykuş yap. Huyu: gece bekçisi, her şeyden şüphelenir.
   > Aynı saniye hep aynı resmi versin. Beş duygu ilk bakışta ayrılsın. Bitince kendin ölç ve hatanı bana söyle.

3. Gelen dosyayı bilgisayarında Chrome ile aç, **Mikrofonla konuş** ile sesini ekle. Cümlelerin arasında kısa bir nefes al, sahneler oradan değişir.
4. **Videoyu kaydet** ile MP4 olarak indir. Sesin ve videon bilgisayarından çıkmaz.

## Nasıl çalışıyor

- Her resim yalnızca zamana (`t`) ve duruma (`d`) bağlı bir SVG metni: aynı saniye, hep aynı resim.
- Ağız açıklığı sesin yüksekliğinden geliyor.
- Video oynatılırken değil, kare kare kaydediliyor. Bu yüzden ağız sesin gerisinde kalmıyor.

## Örnekler

`ornekler/` klasöründe bu dosyayla Claude'a yaptırılan üç karakter var: çay bardağı, baykuş ve kaktüs.

## Denenenler

Linux'ta Chrome ile, yapay ses ve test mikrofonuyla denendi. Windows, Edge ve Safari henüz denenmedi. Takılırsan tarayıcının adıyla bir issue aç.

## Lisans

MIT. Kopyala, değiştir, videonda kullan.
