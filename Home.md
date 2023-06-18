Welcome to the CalendarProject wiki!

##  Entity katmanı 
projede kullanılan varlıkları oluşturduğumuz ve bunların özelliklerini belirttiğimiz katmandır.

## DataAccess katmanında projenin veri tabanı ile bağlantısı oluşturuldu.
      Abstract klasörü içerisindeki **IRepository** isimli birden fazla sınıfta kullanacağımız methotları tutan bir interface sınıf var.Aynı klasör altında **SqlService** adında sql ile bağlantı kuran sınıfımız var.

      Concreate klasörü içinde entitylerin sql işlemlerini yaptığı sınıflar ile **Helper**adında dönüşümlerde yardımcı olacak bir sınıf ve **SecurityProcess** adında şifreleme fonksiyonlarını bulunduran bir sınıfımız var.

### UserInterface katmanı kullanıcının program ile iletişimde bulunduğu kısım.
      3 Adet Form sayfamız bulunuyor.Giriş sayfası,kayıt olma sayfası ve olayların görüntülendiği sayfa.
      Resources kısmında alarm müziği bulunmaktadır.

DİKKAT!!=Projeyi kendi bilgisayarınıza çekerseniz DataAccess katmanında bulunan Abstract klasöründeki SqlService sınıfındaki connectionString değişkenin değerinin Server kısmını kendi bilgisayarınız için değiştirmeyi unutmayınız.Sql için .bak dosyası proje içinde bulunmaktadır. 



