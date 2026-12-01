> İngilizce sürüm: [README.en.md](README.en.md)

# Fork notları

Bu depo, [Shimeji-ee](https://code.google.com/archive/p/shimeji-ee/) projesinin
[Kilkakon'un çatalının](https://kilkakon.com/shimeji/) bir çatalıdır ve çalışma zamanını JRE 6'dan JDK 25'e taşır.
Ayrıca şunları içerir:

* Hata düzeltmeleri
* Daha ayrıntılı günlük mesajları
* Varsayılan maskot action/behavior XML dosyalarındaki düzeltmeler
* Daha fazla belge (orijinal Shimeji'nin yorumları ve belgeleri dahil, artık daha iyi bir çeviriyle)
* Güncellenmiş bağımlılıklar
* Biçimlendirme düzeltmeleri
* Düzgün DPI ölçekleme
* ve listelemeye üşendiğim daha nicesi

## Türkçe yerelleştirme

Bu çatal `conf/language_tr.properties` dosyasını (223 anahtarlık tam Türkçe çeviri) ve tepsi simgesinin dil menüsüne
bir `Türkçe` girdisini ekler. Kullanmak için menüden `Türkçe`yi seçin ya da `conf/settings.properties` içinde
`Language=tr-TR` ayarlayın.

## Neurolings davranışları

`neurolings-behaviors/` klasöründe, Neurolings maskot paketinde kullanılan `actions.xml` ve `behaviors.xml` dosyaları
vardır. Bu setlerde üç ek davranış bulunur:

| Davranış | Ne yapıyor |
|---|---|
| `RunToCursor` | İmleç uzaktaysa ona doğru koşar |
| `LookUpAtCursor` | Oturur, imleç yukarıdayken başını kaldırıp bakar |
| `Stretch` | Gerinir: kalkar, yukarı bakar, oturur |

Görsel dosyaları telif nedeniyle depoda yok; bu dosyaları kullanmak için kendi görsel setinizle birlikte
`img/[AD]/conf/` altına kopyalayın. Ayrıntılar için `neurolings-behaviors/README.md` dosyasına bakın.

Projeyi Ant'tan Maven'a taşıdım ve orijinal Shimeji'deki `launch4j.xml` dosyasını Launch4j Maven Plugin'e uyarladım.

Ayrıca [asdfman'in linux-shimeji](https://github.com/asdfman/linux-shimeji) koduna dayanan Linux desteği,
[nonowarn'in shimeji4mac](https://github.com/nonowarn/shimeji4mac) koduna dayanan macOS desteği ve
[LavenderSnek'in ShimejiEE-cross-platform](https://github.com/LavenderSnek/ShimejiEE-cross-platform) projesinden
ilham içerir.

Bu dosyanın geri kalanı orijinal README'dir; Markdown'a uyarlanmış ve bilgiler biraz güncellenmiştir.

# Shimeji-ee: Shimeji English Enhanced

Shimeji-ee, Windows, macOS ve Linux için ekranda serbestçe dolaşan ve oynayan bir masaüstü maskotudur. Maskot son
derece yapılandırılabilir; eylemleri XML ile tanımlanır, animasyonları ve görselleri (epey zahmetle) özelleştirilebilir.
Shimeji ilk olarak [Group Finity](https://web.archive.org/web/20160901003054/http://www.group-finity.com/Shimeji/)
bünyesinde Yuki Yamada tarafından geliştirildi. Orijinal Shimeji projesinin bu dalı yalnızca programı ve kaynak kodu
İngilizceye çevirmekle kalmaz, aynı zamanda Kilkakon ve topluluktaki diğer üyelerin katkılarıyla Shimeji'ye ek
iyileştirmeler getirir.

## İçindekiler

1. [Bağlantılar](#bağlantılar)
2. [Gereksinimler](#gereksinimler)
3. [Nasıl Başlatılır](#nasıl-başlatılır)
4. [Temel Yapılandırma](#temel-yapılandırma)
5. [Gelişmiş Yapılandırma](#gelişmiş-yapılandırma)
6. [Nasıl Kapatılır](#nasıl-kapatılır)
7. [Nasıl Kaldırılır](#nasıl-kaldırılır)
8. [Lisans](#lisans)
9. [Sorun Giderme](#sorun-giderme)

## Bağlantılar

* [Kilkakon'un Shimeji sayfası](https://kilkakon.com/shimeji/)
* [linux-shimeji deposu](https://github.com/asdfman/linux-shimeji)
* [shimeji4mac deposu](https://github.com/nonowarn/shimeji4mac)
* [ShimejiEE-cross-platform deposu](https://github.com/LavenderSnek/ShimejiEE-cross-platform)
* [Shimeji-ee sayfası](https://code.google.com/archive/p/shimeji-ee/)
* [Shimeji sayfası (arşiv)](https://web.archive.org/web/20160901003054/http://www.group-finity.com/Shimeji/)
* [Shimeji ayna indirmesi](https://www.vector.co.jp/soft/winnt/amuse/se476479.html)

## Gereksinimler

* Windows Vista veya üzeri / macOS / Linux (X11)
* Java 25 veya üzeri

## Nasıl Başlatılır

1. Shimeji-ee JAR dosyasını açın (`Shimeji-ee.jar`).
    * Windows'ta alternatif olarak `Shimeji-ee.exe` dosyasını açabilirsiniz.
    * macOS/Linux'ta alternatif olarak `Shimeji-ee` dosyasını açabilirsiniz.
2. Genel seçenekler için tepsi simgesine sağ tıklayın.
3. O maskota özel seçenekler için Shimeji'ye sağ tıklayın.

Shimeji'yi çalıştırmayı öğreten bir anlatım için [bu videoyu](https://www.youtube.com/watch?v=S7fPCGh5xxo) izleyin.

Sorun yaşarsanız [SSS videosuna](https://www.youtube.com/watch?v=A1y9C1Vbn6Q) da bakabilirsiniz.

Kilkakon'un [Discord sunucusuna](https://discord.gg/dcJGAn3) da katılabilirsiniz.

## Temel Yapılandırma

Birden fazla Shimeji türü istiyorsanız birden fazla görsel setine ihtiyacınız var. Temel olarak, doğru Shimeji
görsellerini içeren farklı klasörleri `img` dizininin altına koyarsınız.

Örneğin yeni bir Batman Shimeji eklemek istiyorsanız:

1. Bir `img/Batman` klasörü oluşturun.
2. `img/Shimeji` içeriğini taklit eden bir görsel setiniz olmalı. `shime1.png` - `shime46.png` dosyalarının yeni
   sürümlerini (elbette Batman görselleriyle) `img/Batman` klasörüne koyun. Dosya adları `img/Shimeji` içindekilerle
   aynı olmalı. Karakter konumları için `img/Shimeji` klasörüne bakın.
3. Shimeji-ee'yi başlatın. Artık hem Shimeji hem Batman düşecek. Batman'e özel seçenekler için Batman'e sağ tıklayın.
   Tepsi menüsündeki "Shimeji Çağır" rastgele Shimeji veya Batman oluşturup ekler.

Shimeji-ee başladığında `img` klasöründeki her görsel seti için bir Shimeji oluşturulur. Çok fazla görsel setiniz varsa
bilgisayarınızın belleği ciddi ölçüde kullanılır... yani dikkatli olun.

Shimeji-ee `img/unused` klasöründeki tüm görsel setlerini yok sayar, böylece setleri orada saklayabilirsiniz. Çalışma
anında görsel seti seçmenizi sağlayan Görsel Seti Seçici adlı bir araç da vardır. Önceki seçimleri
`conf/settings.properties` dosyası üzerinden hatırlar. Aynı anda çok fazla set seçmeyin.

Daha fazla bilgi için `conf/` içindeki yapılandırma dosyalarını okuyun. Seçeneklerin çoğu biraz karmaşıktır, ancak
toplam Shimeji sayısını sınırlamak veya belirli davranışları kapatmak zor değildir (ipucu: frekansı 0 yapın).

## Gelişmiş Yapılandırma

Tüm yapılandırma dosyaları `conf` klasörlerindedir. Genelde bunlara dokunmanız gerekmez.

`logging.properties` dosyası hata günlüklemesinin nasıl yapılacağını tanımlar.

`actions.xml` dosyası Shimeji'nin yapabileceği farklı eylemleri belirtir. Görselleri listelerken yalnızca dosya adını
yazın. Bu dosya hakkında daha fazla ayrıntı umarız ileride eklenir.

`behaviors.xml` dosyası Shimeji'nin her eylemi ne zaman yapacağını belirtir. Bu dosya hakkında daha fazla ayrıntı
umarız ileride eklenir.

`settings.properties` dosyası hangi Shimeji'lerin etkin olduğunu ve hangi pencerelerle etkileşime girebileceklerini
belirtir. Bu ayarlar programın kendisi üzerinden değiştirilebilir.

Her Shimeji türü şunlarla yapılandırılır:

1. Bir görsel seti. Bu, `img/[AD]` altındadır. Görsel seti, actions dosyasında belirtilen tüm görsel dosyalarını
   içermelidir.
2. Bir actions dosyası. `img/[AD]/conf/actions.xml` veya `conf/[AD]/actions.xml` yoksa `conf/actions.xml` kullanılır.
3. Bir behaviors dosyası. `img/[AD]/conf/behaviors.xml` veya `conf/[AD]/behaviors.xml` yoksa `conf/behaviors.xml`
   kullanılır.

Shimeji-ee başladığında `img` klasöründeki her görsel seti için bir Shimeji oluşturulur. Çok fazla görsel setiniz varsa
bilgisayarınızın belleği ciddi ölçüde kullanılır... yani dikkatli olun.

Shimeji-ee `img/unused` klasöründeki tüm görsel setlerini yok sayar, böylece setleri orada saklayabilirsiniz. Çalışma
anında görsel seti seçmenizi sağlayan Görsel Seti Seçici adlı bir araç da vardır. Önceki seçimleri
`conf/settings.properties` dosyası üzerinden hatırlar. Aynı anda çok fazla set seçmeyin.

Görsel Seti Seçici `shime1.png` görselini arar. Bulunmazsa hiçbir görsel seti önizlemesi gösterilmez. Görsel setinizde
`shime1.png` adlı bir görsel kullanmasanız bile Görsel Seti Seçici için bir tane eklemelisiniz.

Var olan bir yapılandırmayı düzenlemek oldukça kolaydır, ama sıfırdan yeni bir yapılandırma dosyası yazmak çok zaman
alır ve çok sayıda deneme yanılma gerektirir. Umarız birileri bunun için bir rehber yazar; o zamana kadar mevcut `conf`
dosyalarına bakarak çözmeniz gerekecek. Temel olarak her davranış için karşılık gelen bir eylem olmalıdır. Eylemler ve
davranışlar, diğer eylem veya davranışların dizisi olabilir.

`actions.xml` dosyasının geçerli olması için aşağıdaki eylemler bulunmalıdır:

* ChaseMouse
* Fall
* Dragged
* Thrown

`behaviors.xml` dosyasının geçerli olması için aşağıdaki davranışlar bulunmalıdır:

* ChaseMouse
* Fall
* Dragged
* Thrown

Sistem tepsisi için kullanılan simge `img/icon.png` dosyasıdır.

## Nasıl Kapatılır

Shimeji-ee'nin tepsi simgesine sağ tıklayın ve "Tümünü Kaldır"ı seçin.

## Nasıl Kaldırılır

Sıkıştırması açılmış klasörü silin.

## Derleme

1. Kaynak kodu indirin. Bunu kaynağı içeren bir ZIP dosyasını indirerek veya Git ile depoyu bilgisayarınıza klonlayarak
   yapabilirsiniz. İki seçenek de GitHub sayfasının üstündeki yeşil "Code" düğmesiyle sunulur. Bu depoya değişiklik
   katkısında bulunmayı planlıyorsanız Git önerilir.
2. Java 25 veya üzerini kurun.
3. [IntelliJ IDEA Community Edition](https://www.jetbrains.com/idea/download/) kurun.
4. Kaynak kod dizinini IDE'de açın.
5. Arayüzün sağ tarafındaki Maven araç penceresini açın. Pencereyi açan simge "m" gibi görünmelidir.
6. "Shimeji-ee" öğesine sağ tıklayın ve "Run Maven build"i seçin. Bu, projeyi derler ve dosyaları `target/` dizinine
   yazar. Dağıtılabilir dosya `Shimeji-ee_[sürüm].zip` adlı bir ZIP dosyası olmalıdır.

## Lisans

Programcılar kaynağı serbestçe kullanabilir. Shimeji-ee kaynak kodu New BSD lisansı altındadır.

Yuki Yamada'nın Shimeji'si zlib/libpng lisansı altındadır.

## Sorun Giderme

Shimeji'yi çalıştırmayı öğreten bir anlatım için [bu videoyu](https://www.youtube.com/watch?v=S7fPCGh5xxo) izleyin.

Sorun yaşarsanız [SSS videosuna](https://www.youtube.com/watch?v=A1y9C1Vbn6Q) da bakabilirsiniz.

Kilkakon'un [Discord sunucusuna](https://discord.gg/dcJGAn3) da katılabilirsiniz.

Çok fazla görsel setiniz varsa Shimeji-ee'nin başlaması ÇOK uzun sürebilir, yani biraz zaman verin. Bellek sorunu olup
olmadığını anlamak için `img` klasöründeki setlerin bir tanesi hariç hepsini `img/unused` klasörüne taşımayı deneyin.

Shimeji-ee simgesi görünüyor ama hiç Shimeji görünmüyorsa:

1. Shimeji-ee'nin en yeni sürümüne sahip olduğunuzdan emin olun.
2. `img` dizininizde yalnızca görsel seti klasörleri olduğundan emin olun.
3. Sisteminizde Java 25 veya üzeri olduğundan emin olun.
4. Biraz bilgisayar bilginiz varsa Shimeji-ee'yi komut satırından çalıştırmayı deneyin. Shimeji-ee dizinine gidin ve şu
   komutu çalıştırın: `"C:\Program Files\Java\jdk-25\bin\java" -jar Shimeji-ee.jar`
5. Hatalar için günlüğe (`ShimejieeLogX.log`) bakmayı deneyin. Bir hata bulursanız (ki bulmanız çok muhtemel), Kilkakon'un
   Discord sunucusunda bildirin.
