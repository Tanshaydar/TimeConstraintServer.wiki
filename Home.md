# Android Time Constraint Server

Android Time Constraint Server and Web Client documentation takes place here.

## Rest Calls

PHP based server is created with a REST framework [Slim](http://www.slimframework.com/) which is a PHP microframework. Web Client is created with [AngularJS](https://angularjs.org/) and [Bootstrap](http://getbootstrap.com).

RESTful calls are as follows:

### General Settings: ###
```
/zaman [GET]
'Returns a JSON object which is a Time (Zaman) object related to general settings.
'In this object there are Start and End times in Datetime object format for the device.
'Both web client and Android client uses hour and minute properties.

/zaman/1 [PUT]
'Updates Time (Zaman) object with JSON.
'Bu nesne içerisinde genel cihaz ayarları için 
'Başlangıç ve Bitiş saatleri Datetime nesnesi olarak gönderilmektedir.
'Hem web istemci içerisinde sadece saat ve dakika özellikleri güncellenerek gönderilir.

'Örnek nesne:
{
    "id": "1",
    "timeStart": "2015-01-04 10:30:36",
    "timeEnd": "2015-01-04 16:30:36"
}
```
### Cihazlar ###
```
/device [GET]
'Cihaz listesini Cihaz nesnesi olarak JSON formatında döner. Dönen cevap her zaman bir 'JSON Array'dir.

/device/:uniqueId [GET]
'Tek bir cihazın bilgilerini JSON formatında döner. uniqueId olarak belirtilen yol/argüman cihazın eşşiz kimliğidir.
'Herhangi iki cihazın aynı eşsiz kimliği paylaşması mümkün olmadığı için her cihaz sistemde eşsizdir 
've bilgilerin karışması imkânsızdır.

/device/arama/:query [GET]
'Cihazın kullanıcı tarafından belirlenen adına göre cihazlar arasında arama yapma imkânı sağlar.
'Dönen cevap her zaman bir 'JSON Array'dir.

/device [POST]
'Sisteme yeni bir cihaz eklemek için gönderilecek JSON nesnesinin adresidir.
'Bu ekleme, cihaz bilgilerini içeren JSON nesnesi ile yapılır.
'Sisteme zaten ekli olan bir cihaz eşsiz kimlik sebebiyle yeniden eklenemez.
'Sistemde var olmayan cihaz sadece cihaza yüklenen uygulama üzerinden eklenebilir.

/device/:uniqueId [PUT]
'Sistemde var olan bir cihazı JSON nesnesi ile güncelleme adresidir.
'Cihaz bilgilerinin güncellenmesi sadece web istemci üzerinden yapılabilmektedir.
'Eşsiz kimlik kontrolü yapıldığı için bilgilerin karışması imkânsızdır.

/device/:uniqueId [DELETE]
'Sistemde var olan bir cihazı silmeye yarar.
'Bu adrese yapılan çağrı veri tabanından cihazı siler.
'Eşsiz kimlik kontrolü yapıldığından kazayla bir cihazı silmek mümkün değildir.
'Cihaz silme sadece web istemci üzerinden yapılabilmektedir.

'Örnek nesne:
{
    "uniqueId": "684sdgas64",
    "deviceName": "test device 2",
    "override": "EVET",
    "timeStart": "2014-12-12 09:37:59",
    "timeEnd": "2014-12-21 17:24:46",
    "notes": "Bu bir test cihazıdır"
}
```
### Oyunlar ###
```
/game [GET]
'Sistemdeki oyun listesini 'JSON Array' olarak döner.
'Sadece web istemci üzerinden görülebilir.

/game/:id [GET]
'Tek bir oyunun bilgilerine erişmek için oyunun kimliğini kullanarak yapılan çağrıdır.
'JSON nesnesi döner.
'Sadece web istemci üzerinden görülebilir.

/game/arama/:query [GET]
'Sistemdeki oyunları adına göre arama yapma sağlar.
'Dönen cevap 'JSON Array'dir.
'Sadece web istemci üzerinden görülebilir.

/game [POST]
'Sisteme yeni bir oyun eklenmesini sağlar.
'Sadece yöneticiler tarafından web istemci üzerinden yapılabilir.
'Sadece web istemci üzerinden yöneticiler tarafından yapılabilir.
'ÖNEMLİ!: 'Sisteme eklenen oyunun kimliği ile cihaz üzerindeki oyunun kimliği uyuşmak zorundadır!

/game/:id [PUT]
'Sistemde var olan oyunu kimlik bilgisi üzerinden güncellemeyi sağlar.
'Sadece web istemci üzerinden yöneticiler tarafından yapılabilir.

/game/:id [DELETE]
'Sistemde var olan oyunu kimlik bilgisi üzerinden silmeyi sağlar.
'Sadece web istemci üzerinden yöneticiler tarafından yapılabilir.
'ÖNEMLİ!: 'Sistemden silinen oyunun tüm yüksek skorları da silinir!

'Örnek nesne:
{
    "gameId": "1",
    "gameName": "Hafıza Oyunu",
    "notes": "ilk oyun"
}
```
### Skorlar ###
```
/score [GET]
'Sistemdeki tüm skor listesini 'JSON Array' olarak getirir.
'Gelen JSON nesnesi içerisinde oyun, skor, ve skoru gerçekleştiren cihazın kimlik bilgileri bulunur.
'Sadece web istemci üzerinden görülebilir.

/score/:id [GET]
'Tek bir skor bilgisine erişmeyi sağlar.
'JSON nesnesi olarak döner.
'Sadece web istemci üzerinden görülebilir..

/score  [POST]
'Sisteme yeni bir skor gönderir.
'Sadece Android cihazlar üzerinden oyun tamamlandığında gönderilir.
'ÖNEMLİ!: 'Hem cihaz hem de oyun sisteme kayıtlı olmalıdır, aksi taktirde kayıt sisteme işlenmez!

/score/:id  [PUT]
'Sistemde var olan skoru günceller.
'Sadece Android cihazlar üzerinden oyun tamamlandığında gönderilir.
'ÖNEMLİ!: 'Hem cihaz hem de oyun sisteme kayıtlı olmalıdır, aksi taktirde kayıt sisteme işlenmez!

/score/:id/:game [DELETE]
'Sisdemden oyunu silmeden yüksek skorlarını silme işlemini gerçekleştirir.
'Sadece web istemcü üzerinden yönetici yetkisine sahip kullanıcılar gerçekleştirebilir.

'Örnek nesne:
{
    "device_unique_id": "312fgahf342652",
    "game_id": "1",
    "score": "5626"
}
```
### Kullanicilar ###
```
/user [GET]
'Kullanıcı listesini 'JSON Array' olarak dönen REST adresidir.

/user/:id [GET]
'Kullanıcı kimliği üzerinden tek bir kullanıcının bilgilerine erişim sağlar.
'Bu işlem sadece yönetici seviyesine sahip kullanıcılar ve/veya 
'giriş yapan kullanıcının kendi bilgilerini sorgulaması suretiyle  web istemci üzerinden yapılabilir.

/user/arama/:query [GET]
'Kullanıcı adına göre arama bu adres üzerinden yapılmaktadır.
'Dönen bilgi her zaman 'JSON Array'dir.

/user [POST]
'Yeni kullanıcı ekleme bu adres üzerinden kullanıcı JSON nesnesi ile yapılmaktadır.
'Bu işlem sadece yönetici seviyesine sahip kullanıcılar tarafından web istemci üzerinden yapılabilir.

/user/:id [PUT]
'Kullanıcı bilgilerini güncelleme JSON nesnesi gönderilerek yapılır.
'Bu işlem sadece yönetici seviyesine sahip kullanıcılar tarafından web istemci üzerinden yapılabilir.

/user/:id [DELETE]
'Kullanıcının kimliği üzerinden silme işlemi sadece yönetici seviyesindeki kullanıcılar tarafından 
'web istemci üzerinden yapılabilir.

'Örnek nesne:
{
    "userId": "1",
    "userName": "test",
    "userPassword": "test",
    "userAccess": "admin"
}

/login [POST]
'Web istemciye giriş yapabilmek için kullanılan POST çağrısı, kullanıcı adı ve şifre kullanılarak yapılır.
'JSON formatında kullanıcı nesnesi döner ve kullanıcının yetki seviyesini belirleyek o oturum için bir anahtar atar.

'Örnek nesne:
{
    "userName": "test",
    "userPassword": "test"
}
```

## Web İstemci

Web istemci sıradan bir RESTful istemci gibi çalışmasına rağmen Sunucu sistemi ile aynı dizinde bulunur ve kullanıcılara REST çağrılarını bilmedikleri halde işlem yapabilme imkânı sağlar.

Sistem, kötüye kullanımı önlemek ve güvenlik amacıyla kullanıcı adı ve şifre olmadan bir çağrıya ve/veya sayfaya erişimi engeller ve her zaman giriş (login) sayfasına yönlendirir. 

Kullanıcı adı ve şifresiyle giriş yapan kişi, yönetim paneline yönlendirilir. Bu panelde 4 adet tepe bağlantı ile bir liste karşısına çıkar:

### Genel Ayarlar | Oyunlar | Oyun Ekle | Skor Listesi ###
* Cihaz 1
* Cihaz 2
* Cihaz 3
* Cihaz 4

Üzerine tıklanan herhangi bir cihaz, cihazın bilgilerinin görüntüleneceği sayfaya yönlendirir.

### Cihaz Bilgisi ###
Cihaz bilgilerinin bulunduğu sayfada cihazın eşsiz kimliği, kullanıcı tarafından verilen adı ve cihaz hakkında notlar bulunur.
Eğer istenirse, cihaza özel bir zaman kısıtlanması konulabilir.

Bunu yapmak için Özel Kısıtlama kısmında EVET HAYIR seçiminde EVET seçilir. Bu seçim yapılınca saat ve dakika bilgileri aktif hale gelir ve istenilen başlangıç ve bitiş saatleri girilerek cihazın genel ayarları görmezden gelmesi (override etmesi) mümkün hale gelir. Bir kişiyi cezalandırmak veya ödüllendirmek için kullanılabileceği gibi sabahçı öğlenci gibi sistemlerde de işlevseldir.

Bilgisi silinen cihaz kendi üzerindeki uygulamada bulunan yerel saat değerlerini kullanacaktır.
Bilgisi silinen cihaz ile ilgili tüm yüksek skor bilgileri de sistemden silinir.

### Genel Ayarlar ###
Genel sistemde Başlangıç ve Bitiş saatlerinin belirleneceği paneldir.

### Oyunlar ###
Oyun listesini gösterir.
Üzerine tıklanan her oyun kendi bilgilerinin gösterileceği sayfaya yönlendirir. Bu sayfada oyunun bilgilerini güncellemek mümkündür.

Bu listeden bir oyunu silmek o oyun ile ilgili her türlü yüksek skoru da silecektir.
Bu listeden cihazlarda yüklü olan bir oyunu silmek yeni yüksek skor gönderimini ve sisteme işlenmesini engelleyecektir.

### Oyun Ekle ###
Sisteme yeni oyun ekler. Cihaza yüklenecek oyundan önce sisteme eklenmesi ve sistemde geri dönen kimliğin oyunun içine gömülmesi gerekmektedir.

### Skor Listesi ###
Bu liste her bir oyun için yüksek skor yapan cihazların listesini en yüksekten en düşüğe göre gösterir.
Oyunların isimleri ve cihazların eşsiz kimlikleri buton şeklinde verilmiştir ve tıklanıldığında oyunun veya cihazın ayrıntılarını gösteren sayfaya yönlendirir.