# KMY MMD-100 Kullanım Kılavuzu

Bu kılavuz KMY MMD-100 uygulamasının **1.4.1** sürümüne göre hazırlanmıştır (Aralık 2026).

KMY MMD-100, elektronik kartlarda arıza bulmak için kullanılan bir test cihazıdır. Karta enerji vermeden, probla dokunduğunuz noktaya küçük bir test sinyali uygular ve o noktanın akım-gerilim eğrisini çizer. Sağlam bir kartın eğrilerini kaydedip arızalı kartla karşılaştırabilir, iki probla iki kartı aynı anda ölçebilirsiniz. Ayrıca cihazda iki kanallı bir osiloskop ve bir multimetre bulunur.

## Bölüm A: Tanıtım

### 1. Cihaz ne işe yarar

Cihazı üç farklı amaç için kullanabilirsiniz.

**Eğri testinde** enerjisi kesilmiş karttaki bir noktaya kullanıcının hassas bir şekilde ayarladığı test sinyali verilir ve o noktanın karakteristik akım-gerilim (V-I) eğrisi çizilir. Direnç, kondansatör, bobin ve diyot gibi parçaların her biri kendine özgü bir eğri verir. Bu sayede sağlam bir parçanın eğrisini bozuk olanınkinden ayırmak kolaylaşır.

**Kart kaydı ve kart testinde** sağlam bir kartın fotoğrafını uygulamaya yükler, karttaki noktaları sırayla ölçüp kaydedersiniz. Arızalı başka bir kartı test ederken uygulama her noktayı sırasıyla kayıttaki referans kartla karşılaştırır ve eğrisi farklı çıkan noktaları kartın fotoğrafı üzerinde gösterir. Sonuçları bir Excel raporu olarak da alabilir, kart üzerindeki arızalı komponenti ya da bölgeyi bu raporla toplu olarak inceleyebilirsiniz.

**Osiloskop ve multimetre** ise çalışan, yani enerjili devrelerde sinyal izlemek ve gerilim ölçmek içindir. Bu iki modda cihaz sinyal vermez, yalnızca ölçüm yapar.

> **Uyarı:** Eğri testine başlamadan önce kartın enerjisini kesin ve karttaki kondansatörlerin boşaldığından emin olun. Enerjili bir karta eğri testi yapmak KMY MMD-100'e zarar verebilir. Osiloskop ve multimetre modlarında problara en fazla ±50 V uygulayın. Bu sınırı aşan gerilimler de cihaza zarar verir. Ayrıntılı teknik bilgi için [datasheet](https://github.com/kmyelectronicseu-png/kmy-mmd1/blob/main/docs/pdf/kmy-mmd100-datasheet-tr.pdf)'i inceleyin.

### 2. Cihaz ve bağlantılar

![Cihaza genel bakış](images/tr/device-overview.jpg)

Ön yüzde dört adet 4 mm standart multimetre problarına uyumlu banana soket bulunmaktadır. Dıştaki iki soket **Prob 1** ve **Prob 2**, ortadaki iki soket şasidir (**GND**). Ölçüm yapacağınız kart veya komponentin bir ucunu sinyal hattına diğer ucunu GND hattına değdirmelisiniz, aksi takdirde akım-gerilim karakteristiğini ölçemezsiniz. Kart testi ya da kart kaydı yaparken cihazın GND probunu kartın GND'sine sabit olarak bağlayıp sinyal probunu ölçüm noktalarında gezdirmenizi öneririz. Bu, işinizi epey kolaylaştırır.

Cihazın arka yüzünde 12 V adaptör girişi ve USB-C girişi bulunur. USB-C girişi hem haberleşme hem de cihazın yazılım güncellemesi için kullanılır. Cihaz yalnızca 12 V adaptörden beslenir. USB-C tarafında galvanik izolasyon bulunmaktadır.

### 3. Neler gerekli

Cihazı çalıştırmak için cihazla birlikte gönderdiğimiz 12 V adaptör yeterlidir. Bilgisayarda kullanacaksanız 64 bit Windows 10 ya da Windows 11 ve bir USB kablosu gerekir.

Bilgisayardaki uygulama cihaza hem USB kablosuyla hem de Wi-Fi ile bağlanabilir. Uygulama cihaza USB ile bağlı değilken cihazın Wi-Fi'ı kendiliğinden açılır. Cihaz kutudan çıktığı hâliyle **KMY MMD-100** adında şifresiz bir ağ yayınlar. Telefonunuzu ya da bilgisayarınızı bu ağa bağlayıp uygulamadan cihaza bağlanabilirsiniz. Wi-Fi ayarlarını değiştirmek için 17. bölüme bakın.

Telefon ya da tabletle kullanacaksanız Android 7.0 veya daha yeni bir sürüm ve 64 bit ARM işlemci gerekir. Mobil uygulama cihaza sadece Wi-Fi ile bağlanır.

## Bölüm B: Kurulum ve ilk bağlantı

### 4. Uygulamayı kurmak

#### Windows

1. [En güncel sürüm sayfasını](https://github.com/kmyelectronicseu-png/kmy-mmd1/releases/latest) açın.
2. **KMY-MMD-100-Kurulum.exe** dosyasını indirip çalıştırın.
3. Kurulum dilini seçin. Bu seçim yalnızca kurulum ekranlarının dilidir, uygulamanın dilini sonradan **Ayarlar**'dan değiştirebilirsiniz.
4. Adımları tamamlayın. Uygulama `%LocalAppData%\Programs\KMY MMD-100` klasörüne kurulur.

#### Android

1. Aynı sayfadan **KMY-MMD-100-Mobil.apk** dosyasını indirip açın.
2. Telefon izin isterse "Bu kaynağa izin ver" seçeneğini açın ve kurulumu gerçekleştirin.

Mobil uygulama cihaza yalnızca Wi-Fi ile bağlanır. Ölçüm, karşılaştırma ve kart testi işlevleri bilgisayardakiyle aynıdır. Cihazın kendi yazılımını telefondan güncelleyemezsiniz, bunun için bilgisayar ve USB kablosu gerekir.

### 5. Cihaza ilk kez bağlanmak

12 V adaptörü cihaza takın. Cihazı USB kablosuyla bilgisayara bağlayın ve **KMY MMD-100** uygulamasını açın. Üstteki listeden cihazın COM portunu seçip **Bağlan**'a basın.

Cihaz, güç verildikten sonra 13-15 saniye kadar kendini hazırlar. Bu sürede test çıkışı ve mod seçimi kullanılamaz. Cihaza bağlanırken bu süreyi göz önünde bulundurun.

Kabloyu taktıktan hemen sonra bağlantı hatası alırsanız birkaç saniye bekleyip tekrar deneyin. Düzelmezse adaptörü çıkarıp yeniden takın. Sorun devam ederse [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com) adresinden bize yazın. Bütün iletişim bilgilerimiz 22. bölümde.

### 6. İlk ölçüm

İlk deneme için değerini bildiğiniz, 100 Ω ile 10 kΩ arasında bir direnç alın.

1. Direncin bir ucunu **Prob 1**'e, öbür ucunu yanındaki **GND** soketine bağlayın.
2. **Gerilim** ayarını **Düşük**, **Akım Kademesi** ayarını **Orta** yapın.
3. **Çıkış** düğmesine basıp çıkışı açın.
4. Grafikte merkezden geçen eğik bir çizgi görürsünüz. Altındaki sonuç kartında direncin empedansı yazar, açı 0°'ye yakın çıkar.
5. Ölçümü bitirmek için **Çıkış**'a tekrar basın.

Diğer elektronik komponentlerin karakteristik eğrilerini 9. bölümde bulabilirsiniz.

## Bölüm C: Eğri testi

### 7. Eğri testi nasıl çalışır

![Ana pencere](images/tr/main-window.png)

Ana pencerenin solunda ölçüm ayarları, ortasında grafik, sağında **Karşılaştırma**, **Kart Kaydı** ve **Kart Testi** sekmeleri bulunur.

Cihaz, probun bağlı olduğu iki uç arasına sinüs biçiminde bir gerilim uygular ve aynı anda geçen akımı ölçer. Grafik, akımı gerilime karşı çizer. Direnç eğik bir çizgi, kondansatör ve bobin bir elips, diyot ise bir noktada kırılan bir çizgi oluşturur.

Çizilen eğri, iki uç arasında hangi komponentler varsa hepsinin birlikte oluşturduğu karakteristik davranışı gösterir. Ölçümü **Prob 1** ya da **Prob 2** ile tek başına yapabilir, iki probu **Senkron** modda aynı anda da kullanabilirsiniz.

### 8. Temel ayarlar

**Basit** görünümde üç ayar var: gerilim, frekans ve akım kademesi. Gerilim ve frekans için dört seçenek bulunur.

| Seçenek | Gerilim (tepe) | Frekans |
| :--- | :---: | :---: |
| **Düşük** | 2,5 V | 10 Hz |
| **Orta-1** | 5 V | 50 Hz |
| **Orta-2** | 10 V | 100 Hz |
| **Yüksek** | 15 V | 1000 Hz |

Gerilim, test sinyalinin tepe değeridir. Ne olduğunu bilmediğiniz bir parçada en düşük gerilimle ölçüme başlamanız önerilmektedir. Diyot gibi parçalar belli bir gerilime ulaşmadan iletime geçmemektedir; eğride kırılma göremiyorsanız gerilimi bir kademe artırın.

Frekans, kondansatör ve bobin gibi parçalarda eğrinin şeklini değiştirir. Direncin eğrisi ise frekansla değişmez. Örneğin 100 nF'lık bir kondansatör 10 Hz'de ince bir çizgiye yakın görünür, 1000 Hz'de belirgin bir elipse döner.

Akım kademesi, cihazın akımı ne kadar hassas ölçeceğini belirler.

| Kademe | Ne zaman |
| :--- | :--- |
| **Hassas** | Kondansatörleri, büyük değerli dirençleri ve çok az akım çeken parçaları ölçerken kullanın |
| **Orta** | Ne olduğunu bilmediğiniz parçalarda standart bir başlangıç kademesi olarak kullanabilirsiniz |
| **Yüksek** | Küçük değerli dirençleri, iletimdeki diyotları ve çok akım çeken parçaları test ederken kullanabilirsiniz |

Eğrinin tepesi kesiliyorsa ya da ekranda sinyalin sınırda olduğunu söyleyen bir uyarı çıkıyorsa gerilimi düşürün veya akım kademesini değiştirin. Az akım çeken bir parçada **Yüksek** kademe düz, yatay bir çizgi gösterebilir. Böyle olursa **Hassas**'a geçip tekrar ölçün. Yatay çizgi tek başına parçanın bozuk olduğunu göstermez.

### 9. Sonuç kartı ve eğri örnekleri

Grafiğin altındaki sonuç kartı ölçtüğünüz noktanın empedansını gösterir, örneğin **Empedans 1.00 kΩ ∠0°**. Baştaki sayı empedansın büyüklüğü, ∠ işaretinden sonraki sayı faz açısıdır. Açıya bakarak parça hakkında fikir edinebilirsiniz: dirençte 0°'ye, kondansatörde -90°'ye, bobinde +90°'ye yakın çıkar. Arada kalan açılar, direncin bir kondansatör ya da bobinle birlikte olduğunu gösterir.

Uçlar arasında bağlantı yoksa kartta **AÇIK DEVRE**, uçlar birbirine kısa devre ise **KISA DEVRE** yazar. Diyot gibi belli bir gerilimden sonra iletime geçen parçalarda kartın altında iletim eşiği de görünür, örneğin **İletim eşiği 0.62 V @ 1 mA**.

Uyguladığınız test sinyaline göre eşdeğer devre görmek isterseniz **Görünürlük** sekmesinden henüz BETA aşamasında olan **Eşdeğer Devre**'yi açın (10. bölüm).

KMY MMD-100 her zaman iki uç arasını ölçer. Transistör ya da MOSFET gibi üç bacaklı bir parçada hangi iki bacağı ölçtüğünüzü siz bilirsiniz, cihaz bilemez. Sonuç yalnızca o iki bacak arasındaki karakteristik eğriyi gösterir. Bu nedenle ölçümlerden elde edeceğiniz çıkarımları yorumlayabilecek teknik yeterlilik kullanıcının kendi sorumluluğundadır.

Aşağıdaki örnekler, yaygın elektronik komponentleri incelerken karşılaşacağınız eğri şekillerini gösterir.

#### Direnç

Merkezden geçen eğik bir çizgi verir. Direnç küçüldükçe çizgi dikleşir, büyüdükçe yatar. Frekansı değiştirmek çizgiyi değiştirmez.

![Direnç eğrisi](images/tr/curve-resistor.png)

#### Kondansatör

Elips çizer. Frekans arttıkça elips şişer, azaldıkça incelir.

![Kondansatör eğrisi](images/tr/curve-capacitor.png)

#### Bobin

Bobin de elips çizer, ama kondansatörün tersine frekans arttıkça elips incelir, azaldıkça şişer. Küçük değerli bobinlerin test frekanslarındaki empedansı çok düşüktür. Bu yüzden çoğu bobinde kısa devreye yakın, dik bir çizgi görmeniz normaldir. KMY MMD-100 bir LCR metre değildir. Kopuk bir bobini eğriden hemen anlarsınız, ama bobinin değerini doğrulamak için bir LCR metre kullanmanız gerekir.

![Bobin eğrisi](images/tr/curve-inductor.png)

#### Kondansatör ve ESR

Kondansatörün iç direnci (ESR) elipsi yana yatırır. Sonuç kartındaki açı da -90°'den 0°'ye doğru yaklaşır. Kondansatör arızası ararken bu bilgiden yararlanabilirsiniz. Kuruyan ya da yaşlanan elektrolitik kondansatörlerde ESR yükselir ve elips, sağlam bir kondansatöre göre daha yatık görünür. Şüphelendiğiniz kondansatörü aynı değerde sağlam bir kondansatörle ya da referans kartla karşılaştırın.

![Kondansatör + ESR eğrisi](images/tr/curve-capacitor-esr.png)

#### Diyot

Ters yönde düz yatay bir çizgi, ileri yönde ise belli bir gerilimden sonra hızla yükselen bir kırılma görürsünüz. Silisyum diyotta bu eşik 0,6-0,7 V civarındadır. Schottky diyotlarda daha düşük, LED'lerde daha yüksektir.

![Diyot eğrisi](images/tr/curve-diode.png)

#### Zener diyot

İleri yönde normal bir diyot gibi iletime geçer, ters yönde ise zener gerilimine gelince kırılır. Test gerilimi en fazla 15 V olduğu için zener gerilimi bunun üstündeyse ters yöndeki kırılma görünmez.

![Zener eğrisi](images/tr/curve-zener.png)

#### TVS diyot

Tek yönlü TVS, zener diyoda benzer bir eğri verir. Çift yönlü TVS'de iki yönde de aynı gerilimde kırılan, simetrik bir eğri görürsünüz.

![Çift yönlü TVS eğrisi](images/tr/curve-tvs-bidirectional.png)

#### MOSFET gate-source

MOSFET'lerde gate yalıtılmış olduğu için çok az akım geçer. Küçük MOSFET'lerde gate kapasitesi birkaç pF'tır, ölçülemeyecek kadar küçük kalır ve kart **AÇIK DEVRE** gösterebilir. Güç MOSFET'lerinde ise birkaç nF'lık kapasite ince bir elips çizer. Açık devre görmek burada tek başına arıza demek değildir.

![MOSFET Gate-Source eğrisi](images/tr/curve-mosfet-gs.png)

#### MOSFET drain-source

Gate boştayken ya da source'a kısa devre edildiğinde drain ile source arasında MOSFET'in içindeki gövde diyodunu görürsünüz. Eşiği sıradan bir sinyal diyodundan biraz yüksek olabilir.

![MOSFET Drain-Source eğrisi](images/tr/curve-mosfet-ds.png)

#### Transistör baz-emiter

Diyot gibi davranır. Eşik genellikle 0,65-0,70 V arasındadır.

![Transistör Baz-Emiter eğrisi](images/tr/curve-transistor-be.png)

#### Transistör baz-kolektör

Bu da diyot gibidir. Eşiği baz-emiterden biraz düşük olabilir.

![Transistör Baz-Kolektör eğrisi](images/tr/curve-transistor-bc.png)

#### Transistör kolektör-emiter

Baz boştayken kolektör ile emiter arasından akım geçmez ve kart **AÇIK DEVRE** gösterebilir. Baz sürülmediği için bu normaldir, arıza anlamına gelmez.

![Transistör Kolektör-Emiter eğrisi](images/tr/curve-transistor-ce.png)

Kart üzerinde ölçtüğünüzde, parçaya paralel bağlı başka yollar da sonuca karışır. Sonuçtan emin olamıyorsanız parçanın bir bacağını karttan ayırıp tekrar ölçmeniz gerekebilir.

### 10. Gelişmiş ayarlar

![Gelişmiş panel](images/tr/advanced-panel.png)

**Gelişmiş** görünümde gerilimi 0,1 V ile 15 V, frekansı 1 Hz ile 1000 Hz arasında istediğiniz değere getirebilirsiniz. Kaydırıcıyı sürüklerken yeni değer hemen uygulanır. Tam bir değere gelmek için **−** ve **+** düğmelerini kullanın; gerilim 0,05 V, frekans 1 Hz adımla değişir. 1 Hz'de çalışabilmek, benzer cihazların çoğunda bulunmayan bir özelliktir.

**Dalga Formu** olarak sinüs, üçgen, kare, testere dişi ve DC seçilebilir.

**Manuel bias**, test sinyalinin merkezini sıfırın üstüne ya da altına kaydırır. Ok düğmelerini basılı tuttukça değer değişir. Her adımın büyüklüğünü 10 mV, 100 mV ya da 1 V olarak seçebilirsiniz. **Sıfırla** merkezi yeniden sıfıra getirir. Bu ayar başlangıçta kapalıdır; özel bir test yapmıyorsanız kapalı bırakın.

Bu görünümde **Akım Kademesi** her prob için ayrı seçilir. Karşılaştırma yaparken iki probda aynı kademeyi kullanın, yoksa eğriler birbirini tutmaz ve karşılaştırma hatalı çıkabilir.

**Otomatik Tespit** açıksa uygulama dokunduğunuz parçaya göre gerilimi, frekansı ve akım kademesini kendisi seçer.

**OTOMATİK OPTİMİZE ET** test noktanız için uygun ayarı bir kez arar ve cihazı o noktanın ölçümü için uygun ayarlara getirir.

**Tarama** modunda gerilim, frekans ya da akım kademesinden biri sırayla değiştirilir, öteki ikisi sabit kalır ve sonuçlar üst üste çizilir. Örneğin frekans taramasında eğri değişiyorsa parçada kondansatör ya da bobin etkisi vardır. Değişmiyorsa parça direnç gibi davranıyordur.

**Görünürlük** sekmesinde üç seçenek var. **Referans**, kayıtlı eğriyi canlı ölçümle birlikte gösterir. **Eşdeğer Devre**, ölçümden çıkarılan basit bir devre şeması çizer. Böylece o noktanın, seçtiğiniz ayarlarda nasıl bir devre gibi davrandığını görebilirsiniz. Gerilimi, frekansı ya da akım kademesini değiştirdiğinizde bu şema da değişebilir. Özellik henüz deneme aşamasında olduğu için **BETA** olarak işaretlidir ve ilk açılışta kapalı gelir. **Dondur** ise ölçtüğünüz noktanın eğrisini ekranda sabit tutar. Dondurduktan sonra probu o noktadan çekseniz bile eğri ekranda kalır.

### 11. İki probla ölçüm ve senkron mod

**Prob 1** ya da **Prob 2** tek başına seçiliyken test sinyali yalnızca o proba verilir. **Senkron** modda iki prob aynı sinyalle aynı anda sürülür. İki parçayı yan yana, canlı olarak karşılaştırmak için bu modu kullanmanız gerekmektedir.

İki probtaki yükler birbirinden çok farklıysa ekranda sarı bir uyarı çıkar, telefonda bu uyarı üstteki durum şeridinde görünür. Örneğin problardan biri boştayken öbürünün okumasında yaklaşık %1 sapma olabilir. Uyarı ölçümü geçersiz kılmaz, yalnızca dikkat etmeniz gerektiğini söyler. Daha hassas sonuç istiyorsanız **Prob 1** ya da **Prob 2** moduna geçip tek probla ölçüm yapabilirsiniz.

## Bölüm D: Karşılaştırma ve kart testi

### 12. Karşılaştırma

![Karşılaştırma paneli](images/tr/compare-panel.png)

**Karşılaştırma** panelinde üç seçenek vardır.

**Kapalı** seçiliyken karşılaştırma yapılmaz.

**Canlı ↔ Referans**, o anki eğriyi daha önce kaydettiğiniz bir eğriyle karşılaştırır. **Referansı Yakala**'ya bastığınızda ekrandaki eğri referans olur. Referansı dosyaya kaydedip daha sonra yeniden yükleyebilirsiniz.

**Prob 1 ↔ Prob 2**, iki probun eğrilerini canlı olarak karşılaştırır. Sağlam kartla arızalı kartı yan yana koyup probları iki kartta aynı noktaya değdirirsiniz. İki ölçüm aynı anda yapıldığı için zamanla ya da ortamla oluşan farklar sonucu etkilemez.

Uygulama iki eğrinin ne kadar benzediğini yüzde olarak hesaplar ve seçtiğiniz eşikle karşılaştırır. Benzerlik eşiğin üstündeyse **UYGUN**, altındaysa **UYUMSUZ** yazar. Eşik başlangıçta %90'dır. **Kritik bölge hassasiyeti** (Kapalı, Normal, Yüksek) eğrinin büküldüğü yerlerdeki farklara daha çok önem verir, diyot gibi parçalarda daha hassas karşılaştırma yapmanızı sağlar.

Ölçülebilir bir akım yoksa sonuç yerine **ÖLÇÜM YOK** yazar. Bu durumda probların temasını ve akım kademesini kontrol edin.

UYUMSUZ sonucu o noktanın referanstan farklı olduğunu söyler, parçanın bozuk olduğunu kesin olarak söylemez. Karar verirken devrenin yapısını ve öteki ölçümleri de hesaba katmanız gerekmektedir.

### 13. Kart kaydı ve kart testi

Kart kaydı, aynı modelden çok sayıda kartla uğraşırken işinizi hızlandırır. Sağlam bir kartın noktalarını bir kez kaydettikten sonra her kartı bu kayda göre test edebilirsiniz.

#### Sağlam kartı kaydetmek

![Kart kaydı](images/tr/board-record-interface.png)

1. Bir proje klasörü seçin. Kartın fotoğrafı ve test noktaları seçtiğiniz bu klasörde durur. Klasörü başka bir bilgisayara kopyalayıp orada da açabilirsiniz.
2. Kartın fotoğrafını ekleyin. Tam üstten, net ve gölgesiz çekilmiş bir fotoğraf işinizi kolaylaştıracaktır.
3. Çıkışı açın ve noktaları aşağıdaki iki yoldan biriyle kaydedin.
4. Test sırasını değiştirmek isterseniz noktaları sürükleyip bırakın.

Ölçüm için bilgisayara dokunmanız gerekmez, iki eliniz de problarda kalabilir. Prob noktaya değince uygulama eğrinin oturmasını bekler ve ölçümü kendisi alır. Ölçüm bitince bir ses duyarsınız, o zaman probu kaldırabilirsiniz.

**Tek nokta:** Probu değdirin, sesi duyunca kaldırın. Ölçüm siz kaydedene kadar tutulur. Noktayı fotoğrafta işaretleyin, R14, C7 ya da U3-1 gibi bir ad verin ve **NOKTAYI KAYDET**'e basın. Dilerseniz önce işaretleyip sonra da ölçebilirsiniz.

**Sırayla:** Çok sayıda nokta kaydedecekseniz bu yol daha hızlıdır. Önce bütün noktaları fotoğrafta sırayla işaretleyin, sonra **KAYDA BAŞLA**'ya basın. Uygulama sıradaki noktayı fotoğrafta gösterir. Probu değdirdiğinizde nokta kaydedilir, probu kaldırınca sıradakine geçilir. **Geri al** son kaydı siler ve o noktaya döner, **Atla** noktayı sonraya bırakır.

**Çok kademeli imza** açıksa her nokta 3 ya da 4 farklı gerilim ve frekansta kaydedilir. Kayıt daha uzun sürer, ama test sırasında nokta farklı koşullarda da karşılaştırılmış olur. Her kademede kısa bir tık, hepsi bitince ölçüm sesini duyarsınız. Probu ölçüm sesinden önce kaldırırsanız uygulama bunu söyler. Bu durumda aynı noktaya yeniden değdirin.

#### Kartı test etmek

![Kart testi](images/tr/board-test-interface.png)

**Testi Başlat**'a basın ve probu sırayla noktalara değdirin. Her ölçüm, o noktanın kayıttaki ölçümüyle otomatik olarak karşılaştırılır. Ölçüm kayıtla uyuşunca nokta geçti olarak işaretlenir ve uygulama kendiliğinden sıradaki noktaya geçer. Uyuşmazsa uygulama o noktada bekler: probun noktaya iyi değdiğinden emin olun, sonuç değişmiyorsa **Uyumsuz say**'a basın. Nokta o anki benzerlik yüzdesiyle uyumsuz olarak işaretlenir ve sıradaki noktaya geçilir. Uyumsuz noktalar fotoğrafın üzerinde kırmızı işaretle görünür. Testin sonunda bu noktalara listede ya da fotoğrafta dokunarak onları yeniden ölçebilirsiniz.

Testi duraklatabilir ya da dilerseniz bir noktayı atlayabilirsiniz. Atlanan nokta kırmızı değil, atlandı olarak işaretlenir. **Kalanları Test Et** henüz ölçülmemiş ve atlanmış noktaları tamamlar.

**Excel Raporu Oluştur** ile sonuçları bir Excel dosyasına aktarabilirsiniz. Raporda üç sayfa bulunur: noktaların tek tek sonuçları, bir özet ve kartın geçti/kaldı haritası.

## Bölüm E: Osiloskop ve multimetre

### 14. Osiloskop

![Osiloskop modu](images/tr/oscilloscope-mode.png)

Osiloskop modunda cihaz sinyal vermez, problar yalnızca dışarıdan gelen sinyali ölçer. Girişler ±50 V'a kadar gerilim kabul eder. Kanal 1 camgöbeği, Kanal 2 sarı renkle çizilir. Bu renkler eğri testindeki Prob 1 ve Prob 2 ile aynıdır.

Zaman tabanı 1 µs/div ile 2 s/div arasında seçilebilir. Örnekleme hızını uygulama zaman tabanına göre kendisi ayarlar ve ekranda gösterir. 5 ms/div ve daha hızlı zaman tabanlarında cihaz sinyali yüksek hızda, parça parça yakalar. Tek kanal açıkken hız 857 kS/s'ye, iki kanal açıkken kanal başına 428 kS/s'ye kadar çıkar. 10 ms/div ve daha yavaş zaman tabanlarında sinyal kesintisiz akar, gürültüyü azaltmak için de birkaç örneğin ortalaması alınır. En hızlı zaman tabanlarında DC seviyesi daha az hassas okunur; DC gerilimi hassas ölçmek için multimetre modunu kullanın.

#### Tetikleme ve ekran

**OTO** düğmesi zaman tabanını, dikey ölçeği, konumu ve tetik seviyesini sinyale göre kendisi ayarlar. Anlamlı bir sinyal bulamazsa ölçeği güvenli, geniş bir kademede bırakır.

Tetik modlarından **Otomatik**, tetik gelmese de ekranı tazeler. **Normal** yalnızca tetik geldiğinde tazeler. **Tek Yakala** bir sonraki tetikte tek bir görüntü yakalar ve durur. **%50** düğmesi tetik seviyesini sinyalin tam ortasına koyar. Taban çizgisini ve tetik işaretini fareyle sürükleyerek taşıyabilirsiniz.

**Ortalama**, tekrarlayan bir sinyalde son 4, 16, 64 ya da 256 yakalamanın ortalamasını gösterir ve gürültüyü azaltır. Ortalamaya yalnızca tetiklenen yakalamalar girer. Ekrandaki "Ort. 12/64" gibi bir gösterge kaç yakalamanın toplandığını söyler. Başlangıçta kapalıdır.

**Ara değer**, en hızlı zaman tabanlarında örneklerin arasının nasıl çizileceğini belirler. **Doğrusal** örnekleri düz çizgiyle birleştirir. **sin(x)/x** ise daha yumuşak ve sinyale daha yakın bir çizim verir. Başlangıçta doğrusal seçilidir.

#### Ek araçlar

**K1−K2** açıkken Kanal 1 ile Kanal 2 arasındaki fark gerilimi ayrı bir iz olarak çizilir.

**Kalıcılık** açıkken son yakalamalar ekranda soluk iz olarak kalır. Arada bir gelen bozulmaları ve titremeyi görmek kolaylaşır.

**Referans dalga** ile ekrandaki dalgayı saklayıp canlı sinyalin üstünde gösterebilirsiniz. Sağlam karttaki bir noktanın dalgasını **Ekrandakini kaydet** ile saklayın, sonra arızalı kartta aynı noktaya bakın. Kayıtlı dalga ekranda **REF** olarak görünür. **Göster** ile açıp kapatır, **Referansı sil** ile de silersiniz.

**İstatistik** açıkken ölçüm şeridindeki her değerin yanında o ana kadar görülen en küçük ve en büyük değer de yazar.

#### Ölçümler, kayıt ve dışa aktarma

Ölçüm şeridinde **Vpp**, **Ort**, **Vrms** ve **Frekans** görünür. Toplam 11 ölçüm arasından hangilerinin görüneceğini siz seçersiniz. Gerilimler volt olarak, noktadan sonra üç haneye kadar yazılır.

**İNCELE** canlı akışı durdurur. Uygulama arka planda son 20 saniyeyi sürekli kaydettiği için bu kayıtta geriye gidip istediğiniz anı büyütebilirsiniz. Fare tekerleği imlecin bulunduğu yeri büyütür, boş alanı sürüklemek kaydı zamanda kaydırır. **Önceki tetik anı** ve **Sonraki tetik anı** düğmeleriyle kayıttaki tetik noktaları arasında gidip gelirsiniz. 20 saniyelik kayıt 10 ms/div ve daha yavaş zaman tabanlarında tutulur; daha hızlı zaman tabanlarında son yakalanan parçayı inceleyebilirsiniz.

Bilgisayarda bazı işleri klavyeden de yapabilirsiniz:

| Tuş | İşlevi |
| :--- | :--- |
| Boşluk | Akışı durdurur ya da sürdürür |
| S | Tek yakalama |
| ← / → | Kayıtta geri ve ileri gider |
| Home / End | Kaydın başına ve sonuna gider |
| + / − | Yakınlaştırır, uzaklaştırır |

Ekranın görüntüsünü PNG, ekranda görünen veriyi CSV dosyası olarak kaydedebilirsiniz. CSV dosyasındaki veriyi tablo programlarında ya da yapay zekâ araçlarıyla inceleyebilirsiniz.

### 15. Multimetre

![Multimetre modu](images/tr/multimeter-mode.png)

İki prob birbirinden bağımsız olarak, aynı anda gerilim ölçer. Gerilimin AC mi DC mi olduğunu ve ölçüm aralığını cihaz kendisi seçer. Değerler volt olarak, üç ondalık haneyle gösterilir, örneğin **0.068 V**. Her prob kartının sağ üst köşesindeki anahtar o kanalı açar ya da kapatır.

**REL**, bastığınız andaki değeri sıfır kabul eder ve sonra yalnızca farkı gösterir. **MIN/MAX** ölçüm boyunca görülen en düşük ve en yüksek değeri tutar. **HOLD** ekrandaki değeri dondurur.

Bu modda da cihaz sinyal vermez. Ölçmek istediğiniz kanalın açık olduğundan emin olun. Boşta duran bir prob havadan parazit toplayıp sıfırdan farklı bir değer gösterebilir, bu normaldir.

## Bölüm F: Ayarlar ve bağlantı

### 16. Ayarlar

![Ayarlar](images/tr/settings-device.png)

**Ayarlar**'ı üst çubuktaki dişli simgesinden açarsınız. Uygulamanın dili buradan seçilir: Türkçe, İngilizce, Almanca, İspanyolca ya da Fransızca.

Ayarlarda ayrıca cihazın yazılım sürümü ve seri numarası, Wi-Fi kurulumu ve bu kılavuzun bağlantısı bulunur. Uygulamanın sürümünü **Hakkında** bölümünde görebilirsiniz. Güncellemelerle ilgili bilgiyi 19. bölümde bulabilirsiniz.

### 17. Wi-Fi ile kullanım

![Wi-Fi kurulumu](images/tr/wifi-setup.png)

Cihaza Wi-Fi ile iki şekilde bağlanabilirsiniz.

**Bir ağa bağlan** seçildiğinde cihaz evinizdeki ya da iş yerinizdeki Wi-Fi ağına bağlanır. Bilgisayarınız veya telefonunuz aynı ağdaysa cihazı görür ve uygulamadan Wi-Fi üzerinden bağlanabilirsiniz.

**Kendi ağını yayınla** seçildiğinde cihaz kendi Wi-Fi ağını açar, siz de doğrudan bu ağa bağlanırsınız. Uygulamanın cihazı görebilmesi için telefonunuzun ya da bilgisayarınızın bu ağa bağlı olması gerekir. Bu ağda internet yoktur; bağlı kaldığınız sürece telefonunuz ya da bilgisayarınız Wi-Fi üzerinden internete çıkamaz.

#### Uygulamadan kurulum

1. Cihazı USB ile bağlayın ve **Ayarlar → Wi-Fi Kurulumu**'nu açın.
2. Bağlantı yöntemini seçin, ağın adını ve şifresini yazın. **Kendi ağını yayınla**'da şifre en az 8 karakter olmalıdır; boş bırakırsanız ağ şifresiz olur.
3. **Bir ağa bağlan**'ı seçtiyseniz **IP adresi** ayarını **Otomatik** ya da **Sabit** yapabilirsiniz. Kolay kurulum için **Otomatik**'te bırakın. Cihazın hep aynı adreste olmasını istiyorsanız **Sabit**'i seçip IP adresini, ağ geçidini ve alt ağ maskesini girin. IP çakışması olmaması için bu adresi ağınızdaki başka bir cihaz kullanmamalı.
4. **Cihaza Gönder**'e basın, ardından USB kablosunu çıkarın.

Bu adımlardan sonra uygulama cihazın ağa katılmasını bekler, bu 15 saniye kadar sürebilir. Cihaz Wi-Fi listesinde göründüğünde **Bağlan**'a basın, uygulama cihaza ağ üzerinden bağlanır.

Cihaz ağda bulunamazsa uygulama sizi uyarır. Böyle bir durumda cihazın açık olduğunu, USB kablosunun çıkarıldığını ve bilgisayarın cihazla aynı ağda olduğunu kontrol edin.

#### Tarayıcıdan kurulum

Wi-Fi ayarı yapılmamış ya da sıfırlanmış bir cihaz **KMY MMD-100** adında şifresiz bir ağ yayınlar. USB kablosu takılı değilken telefonunuzla ya da bilgisayarınızla bu ağa bağlanın. Kurulum sayfası kendiliğinden açılır, açılmazsa tarayıcıya **192.168.4.1** yazın.

#### Cihaz listede görünmüyorsa

Bazı modemler ağdaki cihazların birbirini görmesine izin vermez. Bu durumda cihazın IP adresini elle yazabilirsiniz. Bilgisayarda **Cihaz adresini elle gir** simgesini kullanın, Android'de bu alan bağlantı ekranının altındadır. Adresi modeminizin bağlı cihazlar listesinden öğrenebilirsiniz. Sabit IP verdiyseniz o adresi yazın.

Cihaz aynı anda tek bir bağlantı kabul eder. Başka bir bilgisayar ya da telefon bağlıysa listede **MEŞGUL** olarak görünür.

Wi-Fi bağlantısı koparsa uygulama kendiliğinden yeniden bağlanır. Kesinti 30 saniyeden kısa sürdüyse test çıkışı da aynı ayarlarla yeniden açılır ve ekranda bununla ilgili bir uyarı görürsünüz. Daha uzun kesintide çıkış kapalı kalır, devam etmek için siz açarsınız.

**Ayarları Sıfırla** cihazın kayıtlı Wi-Fi ayarlarını siler. Cihaz yeniden **KMY MMD-100** ağını yayınlamaya başlar.

### 18. Telefon ve tablette kullanım

Android uygulamasında bilgisayardaki ölçüm, karşılaştırma ve kart testi işlevlerinin hepsi mevcuttur.

Başka bir uygulamaya geçtiğinizde ya da ekran kapandığında cihazla bağlantı sürer, test çıkışı açıksa açık kalır. Parçaya dokunmadan önce çıkışı kapatın. Uygulamayı son uygulamalar listesinden kaldırdığınızda bağlantı da kapanır.

Ekranın üstündeki durum şeridi dokununca ya da aşağı çekince açılır. Bağlantının durumunu, uyarıları ve bir ayar kilitliyse nedenini burada görürsünüz. **Araçlar**, **Ayarlar** ve **Bağlan / Bağlantıyı Kes** kısayolları da buradadır. Önemli bir uyarı geldiğinde şerit kendiliğinden açılır.

Alttaki kontrol şeridi dokununca ya da yukarı çekince açılır ve bıraktığınız yükseklikte kalır. Ölçüm ayarları, Eğri Testi, Osiloskop ve Multimetre seçimi, gerilim, frekans ve akım kademesi kısayolları bu şerittedir.

![Mobil arayüz](images/tr/mobile-interface.png)

**Karşılaştırma**, **Kart Kaydı** ve **Kart Testi** **Araçlar** menüsündedir. Genel ayarlar **Ayarlar**'dadır. Bağlantı panelinden ağı tarayabilir, cihazın kendi ağına bağlanabilir ya da IP adresini elle yazabilirsiniz.

Telefonda kart projeleri, Excel raporları ve osiloskop kayıtları uygulamanın kendi klasöründe (`Android/data/com.kmy.mmd100/files`) durur. Kart fotoğrafını galeriden seçersiniz. Excel raporu ya da osiloskop kaydı oluşturulunca ekranın altında çıkan bildirimdeki **Paylaş** düğmesiyle dosyayı e-postayla, bir mesajlaşma uygulamasıyla ya da Drive'a gönderebilirsiniz. Bu dosyalara telefonu USB kablosuyla bilgisayara bağlayarak da ulaşabilirsiniz.

Telefondan cihazın yazılımı güncellenemez, ama mobil uygulamanın kendisi güncellenebilir. Yeni sürüm çıktığında **Ayarlar**'daki güncelleme düğmesi yeni sürümü indirir, siz de telefonun açtığı kurulum ekranında onaylarsınız.

### 19. Güncellemeler

**Ayarlar** içindeki güncelleme bölümü, uygulamanın ve cihaz yazılımının yeni sürümü olup olmadığına bakar. Uygulama güncellenirken kapanır ve yeni sürümle yeniden açılır, bu normaldir.

Uygulamayı güncellemek için cihazın bağlı olması gerekmez. Cihazın yazılımı ise yalnızca bilgisayardan, USB kablosu takılıyken güncellenir; Wi-Fi üzerinden ya da telefondan güncellenemez.

Güncellemeleri denetlemek için internet bağlantısı gerekir. İnternet yoksa uygulama sizi uyarır ve güncelleme yapılamaz.

## Bölüm G: Teknik bilgiler ve sorun giderme

### 20. Teknik özellikler

| Özellik | Değer |
| :--- | :--- |
| Test gerilimi | En fazla ±15 V (tepe) |
| Test akımı | En fazla ±15 mA |
| Test frekansı | 1 Hz – 1 kHz |
| Prob girişleri | 2 aktif + 2 şasi |
| Osiloskop ve multimetre kanalı | 2 |
| Giriş gerilimi aralığı | ±50 V |
| Osiloskop bant genişliği | 50 kHz |
| Örnekleme hızı | Tek kanalda 857 kS/s, iki kanalda kanal başına 428 kS/s |
| Zaman tabanı | 1 µs/div – 2 s/div |
| Sürekli kayıt | Son 20 saniye (10 ms/div ve daha yavaş zaman tabanlarında) |
| Bağlantı | USB-C, Wi-Fi |
| Besleme | 12 V adaptör |

#### Güvenlik

* Eğri testinden önce kartın enerjisini kesin ve büyük kondansatörlerin boşalmasını bekleyin.
* Test sinyali yalnızca eğri testinde verilir. Osiloskop ve multimetre modlarında cihaz sinyal vermez.
* Osiloskop ve multimetre modlarında problara en fazla ±50 V uygulayın.
* Çıkış düğmesinin yanındaki kırmızı, yuvarlak acil durdurma düğmesi test çıkışını hemen keser.
* Cihaz açılış hazırlığını bitirmeden test çıkışı açılmaz. Cihaza güç verdikten yaklaşık 15 saniye sonra çıkışı açabilirsiniz.
* Cihaz şebeke gerilimini ölçmek için yapılmamıştır. Probları prize ya da yüksek gerilim hatlarına bağlamayın.

### 21. Sorun giderme

**Cihaz listede görünmüyor.** 12 V adaptörün takılı olduğuna bakın, USB kablosunu ve bilgisayarın USB girişini kontrol edin. Wi-Fi kullanıyorsanız bilgisayarla cihazın aynı ağda olduğundan emin olun, gerekirse IP adresini elle girin.

**Bağlandım ama ayarlar kilitli.** Cihaz açılışta 13-15 saniye kendini hazırlar. Bu süre bitince kilit kalkar.

**Test çıkışı açılmıyor.** Açılış hazırlığının bitmesini bekleyin. Yine açılmazsa adaptörü çıkarıp yeniden takın. Sorun sürerse bize yazın.

**"Cihaz çıkışı kendisi kapattı" uyarısı çıktı.** Bağlantı birkaç saniye kesildiğinde cihaz güvenlik için test çıkışını kapatır. Çıkışı yeniden açıp kaldığınız yerden devam edin.

**"Cihazla bağlantı koptu" uyarısı çıktı.** Bağlantı daha uzun süre kesilmiş demektir. **Bağlan**'a basıp yeniden bağlanın.

**Eğri düz, yatay bir çizgi.** Prob temasını, test gerilimini ve akım kademesini kontrol edin. Gerilimi bir kademe artırın ya da **Hassas** kademeye geçin.

**ÖLÇÜM YOK yazıyor.** Probun gerçekten temas ettiğinden emin olun. Çok az akım çeken parçalarda **Hassas** kademeyi deneyin.

**MEŞGUL yazıyor.** Cihaza başka bir bilgisayar ya da telefon bağlı. Oradaki bağlantıyı kapatın.

**Ölçümler kayıyor.** Adaptörü çıkarıp yeniden takın. Kayma sürerse teknik destek için bize e-posta ile ulaşın.

**Osiloskopta dalga bozuk görünüyor.** Sinyale uygun bir zaman tabanı seçin ya da **OTO**'ya basın. Çok yavaş zaman tabanlarında hızlı değişen sinyaller ortalanır ve düzleşmiş görünür.

**Telefon cihazı bulamıyor.** Telefonla cihazın aynı ağda olduğundan emin olun. Cihaz kendi ağını yayınlıyorsa telefonun o ağa bağlı olması gerekir.

**Android güncellemesi kurulmuyor ("Uygulama yüklenmedi").** Eski sürümü kaldırıp yeni sürümü sürüm sayfasından kurun. Kaldırınca telefondaki kart projeleri ve raporlar da silinir, önemli dosyalarınız varsa önce yedekleyin.

### 22. İletişim

Sorularınız ve destek talepleriniz için bize ulaşabilirsiniz:

* E-posta: [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com)
* [GitHub ürün sayfası](https://github.com/kmyelectronicseu-png/kmy-mmd1)
* YouTube: [KMY Electronics](https://www.youtube.com/@KMYELECTRONICS)
