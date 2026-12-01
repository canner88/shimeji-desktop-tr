# Neurolings davranış XML'leri

Bu klasör, **Neurolings** masaüstü maskot paketinde kullanılan `actions.xml` ve `behaviors.xml` dosyalarını içerir.

Görsel dosyaları (.png) telif nedeniyle bu depoda **yoktur**. Bu yapılandırmalar tek başına çalışmaz; aynı ada sahip
görsel setiyle birlikte kullanılmalıdır.

## İçerik

| Set | Dosyalar |
|---|---|
| Broken Neuron | `actions.xml`, `behaviors.xml` |
| Evil Neuroling | `actions.xml`, `behaviors.xml` |
| Eviling | `actions.xml`, `behaviors.xml` |
| Neuroling | `actions.xml`, `behaviors.xml` |
| Neuron | `actions.xml`, `behaviors.xml` |
| Tuteling | `actions.xml`, `behaviors.xml` |
| Vedaling | `actions.xml`, `behaviors.xml` |
| Weuron | `actions.xml`, `behaviors.xml` |

`Tuteling Cursor` seti 18 eylemden oluşan özel bir varyant olduğu için burada yer almaz.

## Bu setlerdeki ek davranışlar

| Davranış | Ne yapıyor | Koşul |
|---|---|---|
| `RunToCursor` | İmleç 150 px'den uzaksa ona doğru koşar | \|imleç − maskot\| > 150 |
| `LookUpAtCursor` | Oturur, imleç yukarıdayken başını kaldırıp bakar | imleç başın üstünde |
| `Stretch` | Gerinir: kalkar, yukarı bakar, oturur | zeminde, rastgele |

`Tuteling` setinde oturma animasyonları olmadığı için yalnızca `RunToCursor` bulunur.

Davranışlar `behaviors.xml` içindeki "On the Floor" (zeminde) koşul bloğuna eklenmiştir; karşılık gelen eylemler
`actions.xml` dosyasının sonundadır. Yeni çizim gerektirmezler, var olan animasyonları yeniden kullanırlar.

## Nasıl kurulur

1. Kendi görsel setinizi `img/<AD>/` altına yerleştirin (örneğin `img/Broken Neuron/`).
2. Bu klasördeki `actions.xml` ve `behaviors.xml` dosyalarını `img/<AD>/conf/` içine kopyalayın.
3. Shimeji-ee'yi yeniden başlatın.

Shimeji-ee, bir setin kendi `conf` klasörü varsa oradaki dosyaları, yoksa genel `conf/` dosyalarını kullanır.

## Uyumluluk

Dosyalar Shimeji-Desktop 1.0.22 ile test edilmiştir: 9 behavior dosyası hatasız yüklendi, günlükte hata yok.
Motor, aynı ada sahip iki `Behavior` tanımını reddettiği için bu dosyalarda yinelenen tanımlar temizlenmiştir.
