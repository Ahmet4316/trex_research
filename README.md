# trex_research
1. Modern Yazılım Geliştirme Pratikleri

* Git      : Projeyi canlı tutmayı sağlar git kod değişikliklerini takip eder

* Github    : Projelerin depolandığı uzak sunuculardır  bu sunuculardan ihtiyacınız olan projeyi indirebilirsiniz.

* git init  : Bulunduğumuz dizinde .git yaygınlı bir dizin oluşturur.
* git clone : Uzak sunucudan bilgisayarımıza indirme yapmamızı sağlar.
* git add   : Projede yapılan değişiklikleri git'e ekler. 
* git commit: Projede yapılan değişikleri local repository'de görülür
* git push  : Localde yapılan değişiklikler uzak sunucya gönderirir
* git pull  : Uzak sunucudaki değşikliği veya projeyi yerlleştirmek için kullanılır
* git branch: Git branch mevcut branch'leri listelemek ve oluşturmak için kulanır
* git merge : Branchleri birleştirir 
* Merge conflict : iki kişi aynı anda aynı dosyada ve satırda işlem yaparsa olur 
* merge conflict nasıl çözülür : Birleştirme çakışmaları belirlenir bu çakışmaları çözmeye yardımcı olabilecek Git komutları : git status,git log --merge,git diff...

* CI nedir :Yazılım geliştirme sürecinde kodun sürekli olarak birleştirilmesini sağlayarak hataların erkenden fark edilmesini sağlar.
* CD nedir : CI'den gelen başarılı  kod otomatik olarak canlı ortama alınır.

Software Development Life Cycle (SDLC)

1.Planlama aşaması:Proje hedefleri, kaynaklar , zaman ve Maliyet planı belirlenir.

2.Analiz           :Kullanıcı ihtiyaçları ve iş gereksinimleri toplanır.

3.Geliştirme       :Sistem mimarisi, veritabanı tasarımı ve arayüzler planlanır.

4.Test             :Yazılımın işlevsel, performans ve güvenlik testleri yapılır.

5.Dağıtım         :Yazılım, canlı ortama alınır veya müşteriye sunulur.

6.Bakım            :Yazılım çalıştığı sürece hata düzeltme, performans iyileştirme ve yeni özellik geliştirme süreçleri devam eder.

Yazılımcının rolü: 	Kodlama, test sürecine katkı, hata düzeltme, bakım.






2. .NET Ekosistemi


* .NET nedir: .NET, uygulama geliştirmek için kullanılan bir framework. Amacı farklı türde uygulamaları tek bir platform üzerinden geliştirme imkânı sunmak.

neden kullanılır :geliştirme kolaylığı, üretkenlik ve zaman tasarrufu, güvenilir olması.

* .NET Framework :Sadece Windows ve eski projeler için.
* .NET Core       :Cross-platform, hızlı, ama artık birleşti.
* .NET 7/8+      :Tek ve güncel .NET platformu, her yerde çalışır.	
* Platformlar arası çalışabilir mi? (Windows, Linux, macOS): Frameworkte çalışmaz NET Core ve .NET 7/8+ çalışabilir
Senkron ve Asekron Programlama
* arrow function (=>) ifadesinin C#’taki yeri : C#’ta => fonksiyonel programlama tarzını kolaylaştırması.
* async          :Metodun asenkron olacağını belirtir
* await          : Asenkron işlemin bitmesini bekler
* Task           :Geri dönüşsüz asenkron işlemi temsil eder
* ConfigureAwait : Await sonrası hangi thread/context’e dönüleceğini belirler 



3. Backend Geliştirme Temelleri

* backend nedir :frontend ile farkları nelerdir : Backend kullanıcının gördüğü ve etkileşimde bulunduğu arayüzdür. Frontend ise kullanıcının arka planda verileri işlediği bölümdür.
* API nedir: Bir yazılımın diğer yazılımlarla iletişim kurabilmesi ve veri alışverişi yapabilmesi için sunduğu belirli kurallar ve protokoller bütünüdür ..

* HTTP : Verilerin bir istemci ile bir sunucu arasında nasıl iletileceğini tanımlayan bir protokoldür
* GET: Veri alma
* POST: Veri ekleme
* PUT: Veri güncelleme
* DELETE: Veri silme
* RESTful servislerin çalışma mantığı : RESTful servisler, URI ile kaynakları tanımlar, HTTP metodlarıyla işlem yapar ve istemci-sunucu arasında JSON veya XML ile veri alışverişi sağlar.
* JSON veri formatı ve kullanım amacı :Hafif Basit farklı programlama dilleri ve platformları arasında veri alışverişi yapmak için kullanılır.
* REST    → Basit, esnek, kaynak odaklı.
* SOAP    → Standart ve güvenlik ağırlıklı, XML tabanlı.
* GraphQL → İstemciye özel veri, tek endpoint, modern uygulamalar için ideal.

4. ASP.NET
	
* ASP.NET ve ASP.NET Core nedir? Avantajları ve farkları :ASP.NET: Windows odaklı, eski framework.ASP.NET Core: Cross-platform, açık kaynak, daha hızlı.
* MVC nedir, ne için kullanılır :Kodun düzenli, bakımı kolay ve test edilebilir olmasını sağlamak için kullanılır.
* Middleware nedir, nasıl çalışır : Middleware, isteği sunucuya ulaştırmadan veya yanıt dönmeden önce işleyen ara yazılımdır Kimlik doğrulama gibi.
* Startup.cs ya da Program.cs içindeki middleware sıralamasının açıklaması : Middleware sıralaması önemlidir: istek sırayla ilerler (A→B→C), yanıt tersine döner (C→B→A).
* Dependency Injection (DI) nedir, neden önemlidir :Dependency Injection (DI), bir sınıfın ihtiyaç duyduğu nesnelerin kendi içinde yaratmak yerine dışarıdan verilmesi yöntemidir.
* Katmanlı Mimari (Layered Architecture) :Presentation (Sunum) → Business (İş Mantığı) → Data Access (Veri Erişim) sıralaması vardır. Yukarıdan aşğıya bağımlılık olur ama aşağıdan yukarıya olmaz



5. Veritabanı ve ORM

* SQL nedir : veri tabanlarıyla etkileşim kurmak için kullanılan  veri tabanı yönetim sistemidir.
* 4 temel SQL komutu : select (veri listeleme), Insert (veri ekleme), Update(veri güncelleme), delete(veri silme).
* İlişkili veya İlişkisi olmayan veri tabanı arasındaki farklar :İlişkisel → Yapısal, tutarlı, güçlü sorgulama , İlişkisel olmayan → Esnek, hızlı, büyük veriye uygun.
* ORM nedir : Uygulama nesnelerini veri tabanı tablolarına bağlamaya yarar.
* Entity Framework Core nedir : Bir ORM aracıdır veri tabanı platformları için çoklu platform desteği sunar. 
* LINQ nedir? En çok kullanılan LINQ ifadeleri : Veri koleksiyonlarını sorgulamak, verileri depolamak veya değiştirmek için kullanılan güçlü bir teknolojidir.ifadeler ise;Where,Select,OrderBy,GroupBy...

Code-First vs DB-First karşılaştırması: ode-First: Önce kod, sonra veri tabanı; yeni projeler için uygun . Database-First: Önce veri tabanı, sonra kod; var olan veri tabanlarıyla çalışmak için uygundur.

6. Güvenlik ve Performans

* Authentication vs Authorization nedir:Authentication, kimlik doğrulama süreci Kim olduğunu doğrulama; Authorization ise yetkilendirme sürecidir.
* JWT (JSON Web Token) nedir, nasıl çalışır :Kullanıcı kimliğini doğrulamak ve veri paylaşmak için kullanılan dijital olarak imzalanmış bir JSON token’ıdır.Üç bölümden oluşur:Header,Payload,Signature.

OAuth, OAuth2.0, OpenIddict, OpenID nedir? Aralarındaki ilişki :OAuth ve OAuth2 = erişim izni, OpenID = kimlik doğrulama, OpenIddict = bu protokolleri uygulamaya koyan araç.

AsNoTracking → Sadece okuma için nesneleri takip etmez, sorgu ve bellek hızlanır.

Async → Büyük veri ve UI blokajını önler.

Redis → Tekrarlayan sorgularda hız kazandırır.

OWASP 10 listesi ve her biri için 1–2 cümlelik açıklamalar:

1.Bozuk Erişim Kontrolü :Kullanıcıların yetkisi olmayan kaynaklara veya işlemlere erişebilmesi.

2. Kriptografik Hatalar:Hassas verilerin yetersiz şifreleme veya güvenli olmayan saklama yöntemleriyle korunması.

3. Enjeksiyon : Kullanıcı girdisinin SQL, OS veya diğer komutlarda çalıştırılması.

4. Güvensiz Tasarım : Güvenlik önlemleri düşünülmeden yapılan tasarım hataları.

5. Güvenlik Yanlış Yapılandırması : Yanlış sunucu veya uygulama ayarları nedeniyle açıklık oluşması.

6. Güvenlik Açığı Olan ve Güncel Olmayan Bileşenler : Bilinen açıkları olan güncel olmayan bileşenlerin kullanımı.

7. Kimlik Doğrulama ve Kimlik Doğrulama Hataları : Zayıf kimlik doğrulama ve oturum yönetimi.

8. Yazılım ve Veri Bütünlüğü Arızaları :Kod veya veri bütünlüğünün doğrulanmaması.

9. Güvenlik Kaydı ve İzleme Hataları: Saldırıların ve olayların yeterince izlenmemesi.

10. Sunucu Tarafı İstek Sahteciliği : Sunucunun güvenilmeyen kaynaklara istek yapabilmesi.


7. Logging ve Hata Yönetimi

Loglama sistemin davranışını ve olayları izlemek sitemler üzerinde yapılan her işin kayıtlarının tutulmasıdır 

Error (Hata):Bir işlemin başarısız olduğunu gösterir.

Crıtıal/Fatal: Sistemi durdurabilecek ciddi hata.

Warnıng: Potansiyel sorun, dikkat gerek.

Info: Normal işlemler hakkında bilgi.

Debug: Hata ayıklama için detaylı bilgi.

ASP.NET Core'da logging altyapısı: ILogger<T> kullanılarak uygulamadaki olayları kaydetmeyi sağlar ve mesajlar konsol, dosya veya debug gibi farklı yerlere, Information, Warning, Error gibi seviyelerde yazılabilir. 

Global exception handling nasıl yapılır:Global exception handling, uygulamada yakalanmamış tüm hataları tek bir noktada toplamak, loglamak ve kullanıcıya güvenli/standart bir mesaj göstermek için kullanılır. 

UseExceptionHandler ve ILogger nasıl kullanılır:Uygulama çalışırken herhangi bir hata oluştuğunda, bu middleware devreye girer.Hata yakalandığında, ILogger kullanarak hatayı kaydedersin.
UseExceptionHandler → Hataları yakalar.
ILogger → Yakalanan hataları kaydeder.

8. Yazılım Geliştirme Prensipleri

SOLID prensipleri: 

Tek Sor	umluluk : Bir sınıf (nesne) yalnızca bir amaç uğruna değiştirilebilir, o da o sınıfa yüklenen sorumluluktur

Açık-Kapalı prensibi:Sınıflar gelişime açık, değişime kapalı olmalı.

liskow :Türetilmiş sınıflar, temel sınıf yerine sorunsuz kullanılabilmeli.

arayüz ayrımı : Sınıflar kullanmadığı metodları içeren arayüzleri uygulamamalı.

Bağımlılık ters çevirme ilkesi :  Sınıflar arası bağımlılıklar oranları az olmalıdır özellikle üst seviye sınıflar alt seviye sınıflara bağımlıdır.

Design Patterns:

Singleton : bir sınıfın yalnızca bir örneğe sahip olmasını ve bu örneğe küresel bir erişim noktası sağlamasını garantileyen  yaratıcı tasarım desenidir. 

Factory: Nesne oluşturmayı tek bir yerden yönetir, hangi tür nesne gerektiğine karar verir.

Clean Code :anlaşılır, okunabilir ve sürdürülebilir kod yazma prensibini ifade eder.

Yazılım Mimari Desenleri nerde kullanılır

Layered :Küçük/orta ölçekli uygulamalar

Clean:Uzun ömürlü ve büyüyen projeler

Microservices :Büyük ve yüksek trafikli sistemler

Event-Driven: Gerçek zamanlı ve asenkron sistemler

Hexagonal: Test edilebilir ve değişime açık projeler

SON
