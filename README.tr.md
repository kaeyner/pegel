# Pegel – Windows için mikser

[🇩🇪 Deutsch](README.md) · [🇬🇧 English](README.en.md) · **🇹🇷 Türkçe**

Pegel ile oyunu, tarayıcıyı, müziği ve Discord'u **kendin için ayrı ayrı** ayarlarsın. **Discord yayınını** izleyen herkes oyunu ve programları yine de **tam seste** duyar. Bunlara ek olarak profesyonel efektli bir mikrofon, kulaklık ekolayzırı ve BEACN uygulaması olmadan BEACN cihazlarının kontrolü de var.

**İndir:** [Pegel.zip (en yeni sürüm)](https://github.com/kaeyner/pegel/releases/latest/download/Pegel.zip) · [Tüm sürümler](https://github.com/kaeyner/pegel/releases)

---

## İçindekiler
1. [Kurulum ve başlatma](#1-kurulum-ve-başlatma)
2. [Kurulum kontrolü](#2-kurulum-kontrolü)
3. [Pegel nasıl çalışır](#3-pegel-nasıl-çalışır)
4. [Sayfalara genel bakış](#4-sayfalara-genel-bakış)
5. [Discord'u doğru ayarlamak](#5-discordu-doğru-ayarlamak)
6. [Windows'u doğru ayarlamak](#6-windowsu-doğru-ayarlamak)
7. [Klip kaydetmek](#7-klip-kaydetmek)
8. [BEACN Mic ve Mix Create](#8-beacn-mic-ve-mix-create)
9. [Güncellemeler](#9-güncellemeler)
10. [Bir şey çalışmazsa](#10-bir-şey-çalışmazsa)
11. [Pegel'den çıkmak veya kaldırmak](#11-pegelden-çıkmak-veya-kaldırmak)
12. [Meraklılar için: kendin geliştir](#12-meraklılar-için-kendin-geliştir)

---

## 1. Kurulum ve başlatma

1. **Pegel.zip** dosyasını indir (yukarıdaki bağlantı).
2. Zip'e sağ tıkla → **“Tümünü ayıkla”**. Klasörü kalıcı bir yere koy, örneğin `Belgeler\Pegel`. Sık sık temizliyorsan İndirilenler klasöründe bırakma.
3. Klasörde **“Pegel starten”** dosyasına çift tıkla (“Pegel'i başlat” demek).
   - Windows “Windows bilgisayarınızı korudu” derse: **“Ek bilgi”** → **“Yine de çalıştır”**. Pegel dijital olarak imzalı (“Pegel”), ama Microsoft'ta henüz tanınan bir program olarak kayıtlı değil, bu yüzden Windows ilk seferde sorar.
4. Pegel kendi penceresinde açılır ve **kurulum kontrolüyle** başlar.

**Dil:** Pegel otomatik olarak Windows'un dilini kullanır (Almanca, İngilizce veya Türkçe; diğer dillerde İngilizce). Dili istediğin zaman **Ayarlar → Görünüm → Dil** altında değiştirebilirsin.

**Gereksinim:** Windows 11 veya güncel bir Windows 10. Başka hiçbir şey kurman gerekmez.

Pegel daha sonra sağ altta saatin yanında çalışır (görev çubuğu simgesi). Tıklayınca pencere açılır. Pencereyi kapatırsan Pegel arka planda hafif bir şekilde çalışmaya devam eder.

---

## 2. Kurulum kontrolü

Kurulum kontrolü, mükemmel ses için gereken her şeyde seni **adım adım** yönlendiren bir kontrol listesidir. Onu soldaki menüde **“Kurulum kontrolü”** altında ve ayarlarda bulursun.

- İlk başlatmada Pegel onu kendiliğinden açar.
- Pegel'in kendisinin kontrol edebildiği şeyler (örneğin Discord'un doğru mikrofonu kullanıp kullanmadığı) **otomatik olarak işaretlenir**.
- Geri kalanını **“Tamam”** ile işaretlersin. İsteğe bağlı maddeleri **“Buna ihtiyacım yok”** ile kapatabilirsin.
- Sıradaki açık adımın çevresi mavidir. **“Sonraki adım”** doğrudan oraya atlar.
- **“Baştan başla”** kendi işaretlediğin tüm maddeleri yeniden açar.

Maddeler bilgisayarına uyum sağlar. Örneğin BEACN Mic ile sanal kablolar yerine mikrofon ele alınır.

| Adım | Ne hakkında |
|---|---|
| Pegel nasıl çalışır | “Ben” ve “Yayın” çubuklarının anlamı |
| Yayın korumasını kur | Yayın her zaman tam seste olsun diye (bkz. [3](#3-pegel-nasıl-çalışır)) |
| Doğru dinleme cihazı | Neyle dinlediğin |
| Windows varsayılan cihazları | Windows'ta varsayılan olarak kulaklık ve mikrofon |
| BEACN'i Pegel devralsın | Sadece BEACN cihazlarıyla |
| Mikrofonu otomatik ayarla | Pegel mikrofonunu ölçer ve ayarlar |
| Windows'ta mikrofon %100 | Tek tıkla |
| Discord doğru mikrofonu kullanıyor | Bir ses kanalına girer girmez Pegel canlı kontrol eder |
| Discord ayarları | Bkz. [5](#5-discordu-doğru-ayarlamak) |
| Windows mikrofonunu kendisi çalmıyor | Yoksa sesin yayına karışır |
| Windows hiçbir şeyi kısmıyor | Bkz. [6](#6-windowsu-doğru-ayarlamak) |
| Pegel'i Windows ile başlat | Yayın koruması her yeniden başlatmadan sonra çalışsın diye |
| Kısayollar, klipler, yayın, kanallar, profiller | İnce ayarlar |

---

## 3. Pegel nasıl çalışır

### İki ses seviyesi: “Ben” ve “Yayın”
**Mikserde** her kanalın (Oyun, Tarayıcı, Müzik …) iki çubuğu var:

- **Ben**: bir şeyi **senin** ne kadar yüksek duyduğun. Bunu sen ayarlarsın.
- **Yayın**: **Discord yayınındaki** izleyicilerin onu ne kadar yüksek duyduğu. Normalde bu kaydırıcı %100'de sabittir (kilit simgesi). Yayında bir şey çok yüksekse, örneğin müzik, **kaydırıcının üstündeki kilide** dokun. Böylece kanalı **sadece yayında** kısabilirsin (%10'a kadar), sen aynı şekilde duymaya devam edersin. Kilide tekrar dokunmak kaydırıcıyı yeniden kilitler, değer kalır. Bir şey kısıldığında sayı turuncu görünür ve mikserin üstünde hangi kanalların etkilendiğini görürsün. Açık kaydırıcıya çift tıklamak yeniden %100 yapar.

Böylece arkadaşlarını iyi anlamak için oyunu kendin için kısabilirsin, yayında yine de iyi duyulur.

### Yayın koruması (arkasındaki teknik, kısaca)
Pegel programlarını kullanmadığın bir cihaza (**“sessiz cihaz”**, örneğin monitörünün sesi) yönlendirir ve onu sessize alır. Discord onları orada tam seste kaydeder. Aynı anda Pegel her şeyi kulaklığında **senin** ses seviyende çalar, hem de yayına ikinci kez karışmayacak şekilde.

- Pegel boş bir cihazı çoğu zaman kendisi bulur: monitörün veya televizyonun sesi (HDMI/DisplayPort), dijital bir çıkış ya da anakartın hoparlör girişi.
- Hiç yoksa (örneğin yalnızca BEACN Mic'e takılı bir kulaklıkla dinlediğin için) ücretsiz [VB-CABLE](https://vb-audio.com/Cable/) yardımcı olur. Pegel kurulumda **“VB-CABLE'ı kur”** düğmesini sunar: resmi paketi indirir, Windows bir kez izin ister, sonra kendiliğinden devam eder. Aygıt görünmezse bilgisayarı yeniden başlat. **“Yayın koruması olmadan devam et”** ile bu adımı atlayabilirsin de, o zaman yayın her şeyi senin duyduğun seste duyar.
- **VB-CABLE sadece boş bir cihaz yoksa gerekir.** Anakarttaki jaktan dinliyorsan ve sesli bir monitörün varsa gerekmez. 2.35.0'dan beri kurulum VB-CABLE'ı yine de her zaman sunar (“Ayrı, görünmez bir cihaz mı istersin?”), örneğin monitörünün sesini boş tutmak veya **7.1 surround ses** için. Sonra “CABLE Input” sessiz cihaz olarak zaten seçilidir.
- Yayın korumasını açtığında zaten çalışan programların **bir kez yeniden başlatılması** gerekebilir. Pegel hangileri olduğunu söyler.

### Asla yönlendirilmeyenler
Discord (“Kliplerde Discord tam ses” hariç, bkz. [7](#7-klip-kaydetmek)), OBS, Voicemeeter, TeamSpeak, Wave Link, SteelSeries Sonar ve BEACN uygulaması. Pegel bu programları sadece dinler, onları değiştirmez.

---

## 4. Sayfalara genel bakış

### Mikser
- Her kanal için bir şerit, ayrıca **Çıkış** (genel ses seviyen) ve **Mikrofon**.
- **Programları kanallara sürükle:** şeridin altındaki program simgesini fareyle başka bir kanala sürükle. Pegel yeni programları kendisi yerleştirir (Discord → Sohbet, tarayıcı → Tarayıcı, Spotify → Müzik …). Bir program ancak ses çaldıktan sonra görünür. O zamana kadar kanalda “Buraya bir program sürükle” yazar.
- **Discord sesleri (2.25.0'dan itibaren):** Discord katılma, ayrılma ve mesaj seslerini ayrı bir işlemden çalar. Pegel bu yüzden onları kendi programı olarak **“Discord-Töne”** (Discord sesleri) adıyla gösterir. Sohbet kanalındaysalar sohbetin ikinci bir çubuğu olur: **“Sesler”** (zil), 2.25.1'den itibaren her zaman, ilk ses çalmadan önce bile. Onunla konuşmaları değiştirmeden sesleri kısar veya açarsın. “Ben” çubuğu ikisini birlikte ayarlar. Discord'un kendisinde bunun için kaydırıcı yok, sadece Ayarlar → Bildirimler → Sesler altında aç/kapat.
- Her kaydırıcının altında iki program için yer var. Bir kanalda daha fazlası varsa o alanda kaydırabilirsin. Böylece tüm kaydırıcılar aynı yükseklikte kalır.
- **Çok sayıda kanal:** tüm kanallar kenar çubuğunun yanına sığmazsa kenar çubuğu sadece simgeleri gösterir (üzerine gelince ad görünür). Yine de yer yetmezse kanallar tam olarak sadece bütün kanallar görünecek genişlikte olur. Diğerlerine yana kaydırarak ulaşırsın, kanal kanal yerine oturur.
- **“+”** yeni bir kanal oluşturur, **“…”** onu yeniden adlandırır, ona renk (renkli alan üzerinden istediğin özel renk dahil) ve simge verir ya da siler.
- **Büyük ekranlar:** tam ekranda (yaklaşık 1900 × 1000 pikselden itibaren) kaydırıcılar tüm genişliği kullanır. Altlarında durum kutucukları görünür: Discord yayını (korunan programlar), **Durum** (2.40'tan beri: ayarlardaki durum ışığı yeşil, turuncu veya kırmızı nokta, en önemli ipucu ve kurulumun ne kadar ilerlediğini gösteren bir çubukla kutucuk olarak; tıklayınca ayarlar açılır), **Şu anda duyulan** (seviyesiyle birlikte en yüksek üç program), Mikrofon (konuşuyorsun, sessiz, kompresör), **Mesafe** (2.41'den beri, sadece mikrofon sayfasında “Mesafeyi otomatik dengele” açıkken: yeşilden kırmızıya renkli çubukla Yakın, Orta veya Uzak ve Pegel'in seni şu an ne kadar yükselttiği; tıklayınca mikrofon sayfası açılır. Normal tam ekranda bunun için saat kalkar, yaklaşık 2300 piksel genişlikten itibaren kalır), Kayıttan yürütme (cihaz, ses seviyesi, sesin kararlı çalışıp çalışmadığı) ve saat, tarih ve aktif profil. **Efektler** açıkken bir şey olduğunda kutucuklar kendi renklerinde daha parlak yanar. Konuşurken ve en yüksek programlarda simler parlar ve yayın her şeyi duyduğu sürece yeşil bir nokta nefes alır. Kutucuklar daha küçük pencerelerde de (yaklaşık 880 piksel yükseklikten itibaren, ör. yarım ekran) biraz daha küçük olarak görünür ve kaydırıcılar bunun için kısalır. Alçak pencerelerde ve geniş, basık ekranlarda (ör. bir dokunmatik çubuk) kaydırıcılara yeterli yer kalsın diye gizli kalırlar.
- Her kaydırıcının yanındaki **seviye göstergesi** hızlı yükselir ve yumuşakça düşer. Küçük bir çizgi kısa süre son tepeyi gösterir, kırmızı çok yüksek olduğu anlamına gelir.
- Şeridin altında **Açık/Sessiz**. Sessiz sadece senin için geçerlidir, yayın duymaya devam eder.
- Sağ üstte: **profili** değiştir ve yayın korumasının durumu.
- Mikrofonda: **“Yayın açık/kapalı”**. Sesinin Discord yayınında da duyulup duyulmayacağı (varsayılan: kapalı, çünkü ses kanalında seni zaten duyuyorlar).

### Programlar
Her program ayrı ayrı: kendi kaydırıcısı (kanalına ek olarak), sessize alma, kanal seçme ve kalkan simgesiyle yayın korumasını sadece bu program için açma veya kapatma. Altında programla şu anda ne olduğu yazar, örneğin “Yayın bunu tam seste duyar” veya “Lütfen bu programı bir kez yeniden başlat”.

Windows'un **sistem sesleri** (bildirimler, hata sesleri) de kendi “programı” olarak görünür ve böylece kısılabilir veya sessize alınabilir. Onlar için yayın koruması yok, sadece senin için ses seviyesi.

### Mikrofon
**BEACN Mic olmadan** Pegel sesini kendisi işler:
- **Otomatik ayarla:** Pegel yaklaşık 10 saniye dinler (sessiz ol, kulaklıkta hafif hışırtı, sonra konuş) ve kazancı, gürültü kapısını, kompresörü, yankı korumasını, ton rengini ve arka plan filtresini uygun şekilde ayarlar.
- **Ses tonu:** Doğal, Net, Basslı, Sıcak, Podcast veya Stüdyo (Shure SM7B'den esinlenen sıcak ve dolgun ses).
- **Mikrofon efektleri:** Discord işlenmiş sesi alsın diye Pegel onu sanal bir kabloya (ör. VB-CABLE) gönderir. Discord'da mikrofon olarak “CABLE Output” seçersin. Kablo olmadan Discord mikrofonunu işlenmemiş duyar, bu da olur.
- **Mikrofon kanalı:** mikrofonun sadece solda veya sağda geldiği ses kartları için.
- **Arka plan gürültüsünü kaldır** (Kapalı, Hafif, Orta, Güçlü, Maksimum): 2.30'dan itibaren burada bir yapay zekâ çalışır (OBS'de de bulunan RNNoise). Sesini tanır ve geri kalan her şeyi filtreler. Önce bir ön aşama sabit gürültüyü kaldırır (fanlar, uğultu, klima). **“Güçlü”**den itibaren klavye ve fare de kaybolur ve konuşma aralarında sadece sesin algılandığında açılan bir kapı kapanır. **“Maksimum”** Krisp kadar güçlüdür: sadece sesin geçer, Pegel sesini birkaç saniye duyduktan sonra odada daha uzaktaki kısık sesler de dışarıda kalır. Gecikme yaklaşık 40 ms. Bunu kullanıyorsan Discord'da Krisp'i kapat. Tam konuştuğun anda gelen klavye veya başka sesleri yapay zekâ da tamamen kaldıramaz, ama belirgin şekilde kısılırlar. 2.33'ten itibaren ses bu sırada daha doğal duyulur: Kapı 20 ms ileriye bakar (“s”, “f” veya “h” gibi kısık kelime başları kalır), tıslama seslerinde ve kelime sonlarında daha uzun açık kalır, sonra aniden değil yumuşakça kapanır. Ön aşama artık sadece “orta” filtreler, böylece hiçbir şey iki kez filtrelenmez. Testte “Maksimum” öncekinin sadece üçte biri kadar yeri kesti, aralar yine de sessiz kalır. En sonda her zaman bir sınırlayıcı vardır, böylece sesin asla bozulmaz ya da aniden çok yükselmez.
- **Gürültü kapısı**, **kompresör**, **ses seviyesi dengeleme**, **S seslerini yumuşat**, **bass**, **netlik**, **ton rengi** (ekolayzır).
- **Ses seviyesi dengeleme**, mikrofona yaklaşsan da arkana yaslansan da sesini dengeli bir seviyede tutar. Saniyeler içinde yavaşça ayarlar (kısa tepeleri yumuşatan kompresörden farklı olarak). Varsayılan olarak açık. Arkadaşların “bazen yüksek, bazen alçak” diyorsa doğru ayar budur.
- **Kendini dinleme:** kendi sesin kulaklıkta hafifçe.
- **Yankı koruması:** diğerleri konuşurken Pegel sadece senin sesini geçirir, kulaklığındaki onların sesini değil.

**BEACN Mic ile** sayfanın üstünde parlayan bir **“BEACN Mic algılandı”** kartı görünür ve ışık dahil her şey doğrudan mikrofonda ayarlanır. Bkz. [8](#8-beacn-mic-ve-mix-create).

**BEACN Mic ile arka plan gürültüsü:** “Sesin” bölümünün hemen altında ne kadar güçlü filtreleneceğini seçersin. 2.48'den itibaren Discord “Voice Chat Mic” üzerinden çalıştığı anda (aşağıya bak) **Hafif**, **Orta** ve **Güçlü** de Pegel'in yapay zekâsıyla filtrelenir: Hafif yumuşaktır, Orta klavye ve fareyi çok daha kısık yapar, Güçlü ek olarak mikrofonu yalnızca konuştuğunda açan bir kapıya sahiptir. Mikrofonun kendi filtresi yalnızca sabit gürültüyü (fanlar, uğultu) kaldırır, yazma ve tıklama seslerine karşı işe yaramaz. Bu yol yoksa Pegel Hafif, Orta ve Güçlü'yü eskisi gibi doğrudan mikrofonda ayarlar (gürültü bastırma %35, %65 veya %100). Senden yine de çok şey duyuluyorsa **“Maksimum (YZ)”** seç: Pegel BEACN Mic'ini kaydeder, yukarıdaki aynı yapay zekâyla filtreler ve sesini **VB-CABLE** üzerinden Discord'a iletir. VB-CABLE yoksa Pegel onu tek tıkla kurar, ardından “Maksimum (YZ)” kendiliğinden açılır. Discord'da bir kez giriş cihazı olarak **“CABLE Output”** seçersin, kart bunun doğru olup olmadığını gösterir. Discord'da Krisp'e artık gerek kalmaz. Sonra tekrar Hafif, Orta veya Güçlü seçersen Pegel her şeyi geri alır ve Discord tekrar “Microphone (BEACN Mic)” olur. VB-CABLE'ın zaten yayın koruması için sessiz cihaz olarak kullanılıyorsa ikinci bir sanal kabloya ihtiyacın var (örn. “VB-CABLE A+B”). **BEACN Mix Create ile VB-CABLE'a hiç gerek yok:** Mix Create'in dahili bir yolu var. Pegel filtrelenmiş sesi “Mic Relay”e gönderir, Discord'da giriş cihazı olarak **“Voice Chat Mic (BEACN Mix Create)”** seçersin. Mix Create bu yolda sesi yaklaşık 14 dB kıstığı için Pegel onu önceden yükseltir, aşırı yüklenmeye karşı bir sınırlayıcıyla. 2.33'ten itibaren Pegel bu yolun gerçekte ne kadar kıstığını kendisi ölçer (Discord dinlerken çaldığını “Voice Chat Mic”e ulaşanla karşılaştırır) ve tam olarak bunu dengeler, yavaşça ve sıçramadan. Böylece ses, Mix Create olmayan BEACN Mic'te de ne çok kısık ne de sıkışık duyulur. **Tek başına BEACN Mic (Mix Create olmadan) de bu yola sahip:** Discord'da **“Voice Chat Mic (BEACN Mic)”** seçersin. Orada ses gelmiyorsa kartta “Bunun yerine VB-CABLE kullan”a dokun. **Discord sabit olarak “Voice Chat Mic” üzerinden:** Bu dahili yol varsa Pegel sesini her zaman oraya iletir, Kapalı, Hafif, Orta ve Güçlü'de de (o zaman kendi efektleri olmadan, sesi mikrofon yapar). Böylece Discord'u yalnızca bir kez “Voice Chat Mic” yaparsın ve “Maksimum (YZ)” için bir daha değiştirmen gerekmez. Ölçüm, ses, mesafe dengeleme ve “Oda açık” doğrudan mikrofonda çalışmaya devam eder. Bunun için Pegel'in çalışıyor olması gerekir. “Arka plan gürültüsünü kaldır” kartının altındaki anahtarla kapatılabilir, o zaman Discord tekrar “Microphone (BEACN Mic)” olur.

**Oda açık** (BEACN Mic ile ve olmadan): Odanda birkaç kişinin olduğu ve herkesin duyulması gereken akşamlar için. Tek tık (ya da klavye kısayolu, varsayılan Ctrl+Alt+F11) gürültü kapısını ve gürültü bastırmayı kapatır, kazancı biraz yükseltir ve kompresörü daha erken devreye sokar; böylece uzaktaki sesler de iyi duyulur. BEACN Mic olmadan ses dengeleyici ayrıca 18 dB'ye kadar yükseltir. Kart o sırada turuncu parlar. İkinci tık önceki ayarlarını aynen geri getirir. Kısayol, Pegel penceresi kapalıyken de çalışır.

**Mesafeyi otomatik dengele** (BEACN Mic ile ve olmadan): Arkana yaslanır ya da başını çevirirsen sesin daha kısık gelir. Anahtar açıkken Pegel konuşurken sesinin ne kadar yüksek geldiğini, mikrofona yakınken nasıl duyulduğunla sürekli karşılaştırır (Pegel bunu ilk birkaç saniyede kendisi öğrenir, alışık olduğun mesafede normal konuşman yeterli). Sesin daha kısık gelirse Pegel onu yavaşça 8 dB'ye kadar yükseltir, BEACN Mic'te doğrudan mikrofonda (kazanç, ayrıca gürültü kapısı biraz daha erken açılır). Tekrar yaklaşınca her şey eski haline döner, 2.33'ten itibaren yaklaşık 0,3 saniyelik konuşmadan sonra ve hızlıca (cümle sonunu beklemeden), böylece asla aniden çok yüksek olmazsın. Canlı gösterge **Yakın**, **Orta** ya da **Uzak** durumunu ve şu an ne kadar yükseltildiğini gösterir. Sadece sesin sayılır: tıklamalar, klavye, fare hareketleri ya da gıcırdayan bir sandalye ayıklanır ve ancak art arda birkaç cümle daha kısık gelirse Pegel seni “daha uzak” kabul eder. Bilmekte fayda var: Pegel sadece ses seviyesini duyar. Bu yüzden daha sessiz konuşmayı da kısmen dengeler ve mesafe arttıkça odanın sesi de hep daha çok duyulur. BEACN Mic olmadan sadece mikrofon efektleri açıkken çalışır. “Oda açık” sırasında ve ölçüm yapılırken duraklar. Kazancı kendin değiştirirsen Pegel bunu yeni temel olarak alır. Ölçümden veya ses değişikliğinden sonra Pegel yakın mesafeni yeniden öğrenir, kısa bir süre normal konuşman yeterli. “Yakın” tek bir gülme veya bağırma değil, alışık olduğun ses seviyendir.

**“Maksimum (YZ)” ile birlikte:** YZ kapısı yalnızca kendi sesini geçirir ve son saniyelerdeki normal ses seviyene göre ayarlanır. Ölçümden, ses değişikliğinden veya açıldıktan sonra yeniden öğrenir. Net konuşma yalnızca ses seviyesi yüzünden 1,5 saniyeden uzun engellenirse seni kesmek yerine açılmayı tercih eder. Yine de ara sıra kesiliyorsan: Discord'da Krisp'i ve kendi gürültü bastırmasını kapat, giriş hassasiyetinde “Otomatik olarak belirle”yi kapat ve kaydırıcıyı en sola çek (Discord tablosuna bak). Aksi halde iki program arka arkaya filtreler ve Discord kısık heceleri kendisi keser. Pegel'in mikrofon göstergesi sürekli hareket ettiği halde ses kesik kesik kalıyorsa, sebep genelde internet bağlantısıdır.

### Kulaklık
- Üstteki parlayan kart neyin üzerinden dinlediğini ve hangi sesin açık olduğunu gösterir. Müzikle birlikte sesin renginde parlar ve ışıldar.
- **Ön ayarlar:** Nötr, Daha fazla bass, Bas güçlendirme, Ayak seslerini duy, Net sesler, Müzik, Film ve diziler, Sinema: net sesler, Sıcak, Parlak, Daha yumuşak tizler ve Akşam sessiz. Her kutu kendi eğrisini gösterir.
- **Sinema modu** (Kapalı, Hafif, Orta, Güçlü, Maksimum) filmler ve diziler için. Sesler daha yüksek ve net, yüksek patlamalar ve müzik daha kısık, fısıltılar daha yüksek olur; böylece sürekli ses ayarıyla uğraşmazsın. Pegel üzerinden duyduğun her şeyi etkiler, yayını etkilemez ve ekolayzır kapalıyken de çalışır. 5.1/7.1'de orta kanalı, stereoda ortayı yükseltir. Yanlardan gelen müzik ve efektler, bas kanalı ve derin sesler (patlamalar) da kısılır; seviye ne kadar yüksekse o kadar çok. Müzik veya aksiyon hâlâ çok yüksekse  Kapalıysa “Sinema: net sesler” ön ayarı onu Orta seviyeye getirir.
  - **Filmlerde otomatik** (2.38.0’dan itibaren): Bir video programı (VLC, MPC, PotPlayer, Netflix uygulaması, Filmler ve TV …) ses çaldığında ya da tam ekran bir tarayıcı ses çaldığında (tarayıcıda Netflix, YouTube, Disney+) sinema modu kendiliğinden açılır. Bittikten 5 saniye sonra yine kapanır. Gücünü altta seçersin. Yukarıda elle seçilen seviye önceliklidir.
  - **Karşılaştır** (2.38.0’dan itibaren): “Basılı tut” düğmesine bastığın sürece her şeyi hiç işlenmeden duyarsın: sinema modu, ekolayzır, düzeltme, mekan ve “eşit ses” olmadan. Bırak, her şey yeniden açılır.
- **Eşit ses** (2.38.0’dan itibaren):
  - *Tüm programlar eşit seste:* YouTube, oyun, Spotify vb. benzer seste gelir. Sessiz programlar yavaşça yükselir (+9 dB’e kadar), yüksek olanlar alçalır. Sürgülerin çalışmaya devam eder, sessizlik yükseltilmez. Sadece senin için, yayın değişmez.
  - *Discord’daki arkadaşlar eşit seste:* Pegel Discord’daki kısık ve yüksek sesleri eşitler (+12 dB’e kadar). Bunun için Discord’un Pegel üzerinden çalışması, yani **“Kliplerde Discord tam ses”** açık olmalı (“Aç” düğmesi hemen yanında).
- **Kulaklığın için düzeltme** (2.38.0’dan itibaren): Her kulaklık farklı ses verir. [autoeq.app](https://autoeq.app) binlerce model için ölçülmüş düzeltmeler sunar. Kulaklığını seç, ekolayzır uygulaması olarak “EqualizerAPO ParametricEq” seç, “Preamp” ve “Filter 1 …” içeren metni kopyala, Pegel’e yapıştır ve “Uygula”ya tıkla. Hiçbir şey aşırı yüklenmesin diye Pegel önce preamp değeri kadar kısar. Anahtarla aç/kapat, “Kaldır” ile sil. Düzeltme ekolayzıra ek olarak çalışır.
- **Doğal mekan** (2.38.0’dan itibaren, Kapalı, Hafif, Orta, Güçlü): Kulaklıkta müzik çoğu zaman “kafanın içinde” gibi gelir. Bununla her kulak, hoparlörlerdeki gibi diğerinden biraz duyar. Uzun dinlemede daha rahat, en iyisi müzik ve eski stereo kayıtlar için.
- **Ön ayarlarım:** Mevcut sesi bir ad ve renkle kaydet, örneğin “Valorant”. Aynı ad üzerine yazar, × siler.
- Pegel üzerinden geçen her şey için **ekolayzır**, ister **çubuklar** (her bant için parlayan bir sürgü, müzikle ışıldar) ister **eğri** (noktaları sürükle, keskinlik için fare tekerleği). Altta değerleri yaz, nokta ekle veya kaldır. Bir çubuğa çift tıklamak onu 0 dB'ye getirir.
- **Basılı tut: öncesini dinle** tüm işlemeyi kısa süre kapatır (“Karşılaştır” gibi), farkı duyarsın.
- Pegel BEACN cihazlarını yönetiyorsa daha aşağıda **dinleme cihazı A/B** ve (BEACN Mic ile) **BEACN Mic'teki kulaklık** bulunur.
- **Ekstra yüksek:** kaydırıcılar sonuna kadar açıkken bile her şey çok kısık geliyorsa sekiz kata kadar daha yüksek. Bir sınırlayıcı cızırtıyı önler. Sadece senin için, yayın aynı kalır.

### Mix Create
Sadece bir BEACN Mix Create bağlıyken görünür. Üstte bir **“Mix Create algılandı”** kartı (bağlantı, yazılım, tasarım), altında ekran, düğme renkleri ile düğmeler ve tuşlar. Bkz. [8](#8-beacn-mic-ve-mix-create).

### Profiller
Ayarını kaydet, örneğin “Oyun” veya “Yayın” olarak. Bir profil belirli bir oyun çalışır çalışmaz **otomatik yüklenebilir**, sonrasında önceki profilin geri gelir. Bir klavye kısayoluyla profiller arasında sırayla geçersin. 2.49'dan beri favori profilleri **kalp** ile işaretlersin (bir sıvı gibi dolar), mikserde profil listesinin en üstünde görünürler. **Silmek** için düğmeyi kırmızıyla dolana kadar basılı tut. Kısa bir tıklama hiçbir şey silmez.

### Ayarlar
Ayarlar dört sekmeye ayrılmıştır. Pegel en son hangisini açık bıraktığını hatırlar.
- **Arama (2.49'dan beri):** Sekmelerin sağındaki büyütece dokun (veya Ctrl+F), bir arama alanına açılır. Pegel dört sekmenin hepsinde aynı anda arar ve yalnızca uyan ayarları gösterir, örneğin 
- **Durum ışığı (2.35.0'dan beri):** Ayarların en üstünde (2.35.1'den beri, önceden mikserde) her şeyin çalışıp çalışmadığını bir bakışta görürsün. **Yeşil**: yayın koruması açık, programlar korunuyor, sorun yok. **Turuncu**: çalışıyor ama bir şey hâlâ dikkat istiyor, örneğin yeniden başlatılması gereken bir program, Discord çalışınca oyunları kısan Windows veya yanlış Windows varsayılan cihazı. **Kırmızı**: şu anda bir şey çalışmıyor, örneğin bir ses hatası veya dinleme cihazı yok. Her maddenin yanında doğru düğme vardır. Ayrıca kurulum adımlarının kaçının bittiğini gösterir (“Kuruluma devam et” başlangıç kontrolüne gider). Korunan bir program Pegel'de %90'ın altındaysa durum ışığı bunu da söyler, “%100 yap” veya “Böyle kalsın” ile.
- **Ses:**
  - *Yayın koruması:* yayın korumasını aç, kapat veya değiştir. **Yayında ve kliplerde oyun:** oyunun ve programların yayında ve kliplerde ne kadar yüksek olduğu, senin için hiçbir şey değişmez. **Kliplerde Discord tam ses:** bkz. [7](#7-klip-kaydetmek). **NVIDIA ile klipler** (2.36.0'dan beri): bkz. [7](#7-klip-kaydetmek).
  - *Kayıttan yürütme:* **Neyle dinliyorsun?**, **Ek çıkışlar (aynı anda)** ve **Ekstra yüksek**. Ek çıkışlarla aynı sesi aynı anda birden fazla cihaza verirsin, ör. PC'deki hoparlörler ve monitördeki subwoofer. Her cihaz ayrı ayrı açılıp kapanabilir. Bu Pegel'in miksajı üzerinden çalışır, yani sadece yayın koruması açıkken.
  - *Sorun olursa:* daha zayıf bilgisayarlarda cızırtıya karşı **Ekstra kararlı**. **Sesi yeniden başlat** (2.38.0’dan itibaren) ses takıldığında ya da kaybolduğunda yalnızca ses kısmını yeniden başlatır; saatin yanındaki Pegel simgesine sağ tıklayarak da yapılabilir. Pegel bunu kendisi de yapar: Bir ses kısmı 5 saniye takılırsa ya da cihaz 3 saniye ses almazsa (ör. uyku modundan sonra), Pegel onu yeniden başlatır ve kısaca “Ses takıldı ve yeniden başlatıldı” gösterir. **Sorun bildir** masaüstüne bir “Pegel-Bericht” zip dosyası koyar (sürüm, Windows, cihazlar, programlar, ayarlar ve Pegel’in son mesajları, şifre yok). Bir şey çalışmazsa bunu birine gönderebilirsin.
- **Oyunda:**
  - *Klavye kısayolları:* mikrofon sessiz/açık (varsayılan Ctrl+Alt+F9), sonraki profil (Ctrl+Alt+F10) ve oda açık (Ctrl+Alt+F11). Oyunun ortasında bile çalışırlar.
  - *Otomatik kıs:* Discord'da biri konuşur konuşmaz oyun ve müzik senin için kısılır. Ne kadar kısılacağını sen ayarlarsın.
  - *Ekran üstü gösterge:* ekranın üstünde “Mikrofon sessiz”.
- **Görünüm:** **Dil** (Otomatik, Deutsch, English, Türkçe; “Otomatik” Windows'un dilini kullanır, Pegel simgesindeki menü, oyun içi bildirimler ve Mix Create ekranı için de), açık/koyu, stil (Cam, Sade, Oyuncu, Kontrast), renk (lavanta, eflatun, leylak, macenta, fuşya, gül pembesi ve ahududu dahil birçok ton, ayrıca Galaksi, Pamuk şeker, Kutup ışığı, Gün batımı ve Okyanus gibi renk geçişleri), **kenar çubuğu** (Renkli: her sayfanın efektlerle parıldayan kendi renkli karosu var, sayfa değiştirirken, üzerine gelince ve sesle; Vurgu rengi: tüm karolar senin renginde; Sade: yalnızca simgeler), arka plan (yeni: Lavanta, Galaksi, Pamuk şeker ve Neon; koyu modda **Siyah (OLED)** gri perde olmadan gerçek siyahtır), **efektler** (ses çalarken kaydırıcılar parlar ve ses ne kadar yüksekse o kadar çok sim saçar; düğmeler dokununca içe çöker; 2.49'dan beri ayrıca: anahtarlar açılıp kapanırken esner, sekme hapı seçilen sekmeye kayar, önemli düğmeler fareye doğru hafifçe çekilir, pencereler dokunduğun düğmeden açılır, „Rapor oluştur“ gibi uzun işlemlerin düğmeleri ilerleme olarak dolar ve ardından bir onay işareti gösterir, açılışta her şey yüklenene kadar parlayan bir yer tutucu görünür ve Mix Create önizlemesinde sürüklenen kaydırıcı kartı hareketle birlikte eğilir) hafif görünüm (grafik gücünden tasarruf sağlar, efektleri de kapatır) ve **oyun modu** (varsayılan: açık): bir oyun çalışırken, kenarlıksız tam ekranda (borderless) da, ya da oyun simgeli kanaldaki bir program ses çalarken, Pegel açık pencereyi kendiliğinden tasarruf moduna alır (hafif görünüm gibi, göstergeler 60 yerine saniyede 30 kare). Sonrasında her şey eskisi gibi olur. Genel olarak Pegel pencereyi saniyede en fazla 60 kez çizer, 144 veya 320 Hz'lik hızlı ekranlarda da. Pencere simge durumuna küçültülmüşse ya da tamamen örtülüyse 3 saniye sonra tamamen durur ve Pegel göstergeleri hesaplamayı bırakır. “Yok” arka planında kenar çubuğu ve kartların arkasındaki bulanıklık kaldırılır, çünkü orada görünmez.
- **Program:** güncellemeler (sürüm, güncellemeleri denetle, yenilikler), kurulum kontrolü, Windows ile başlat, masaüstü kısayolu, **Pegel'e güven** ve Pegel'den çık.
- **Ses kartı** soldaki ayrı bir sekmedir. Pegel gerçek bir ses kartı algılar algılamaz görünür (dahili veya harici; sanal kablolar, BEACN cihazları ve HDMI üzerinden ses sayılmaz). Üstte aktif kayıttan yürütme cihazını canlı seviyesiyle, örnekleme hızı/bit/kanalları kutucuklar hâlinde, ses seviyesini, özel modu ve ses geliştirmelerini görürsün. Altında algılanan her ses kartı bağlantı türü (USB, PCIe, HD Audio …), üretici, tarihiyle sürücü sürümü ve durumuyla birlikte kendi kutucuğunda gösterilir. Değiştirmek için bir düğme doğrudan Windows ses ayarlarına götürür. Bu güvenlidir, arka planda hiçbir şey değiştirilmez.
- **Pegel'e güven** (Program altında): “Pegel'e güven” ile Pegel'in imzasını bilgisayarında bir kez güvenilir olarak kaydedersin. Windows kendisi onay ister, “Evet” ile onayla. Bu, virüs tarayıcısının yanlış alarmlarına karşı yardımcı olur. Zaten yapıldıysa orada bir onay işareti görünür.

### Ekstralar (2.50'den itibaren, sen açana kadar hepsi kapalı)
Güncellemeden sonra hiçbir şey kendiliğinden değişmez. Bunların her birini tek tek açarsın:
- **Ses paneli** (Ayarlar → Oyunda): MP3, WAV veya OGG dosyalarını (en fazla 30 saniye) tıklayarak veya kısayolla çal: **senin için**, **Discord için** ya da **ikisi için**. Solda **Sesler** sayfası belirir. Discord'un duyması için “Discord için sesler şuradan” altında Discord'un mikrofon olarak kullandığı cihazı seç (ör. “CABLE Input”). “Otomatik” mikrofon efektlerinin yolunu kullanır. Tekrar basmak sesi durdurur.
- **Bas-konuş / öksürük tuşu** (Ayarlar → Oyunda): Bas-konuşta mikrofonun yalnızca tuşu basılı tuttuğun sürece açıktır. Öksürük tuşunda tuttuğun sürece sessizdir. Tek bir tuş yeterli, Boşluk, Caps Lock veya farenin yan tuşu da olur. Oyun tuşu yine de alır.
- **Gece modu** (Ayarlar → Ses): İki saat arasında (varsayılan 23–07) duyduğun her şey yumuşakça kısılır (varsayılan 6 dB). “Geceleri her şey eşit seste” yüksek ve alçak programları ve Discord seslerini eşitler. Discord yayını tam seste kalır.
- **Kulak koruması** (Ayarlar → Ses): Bir sınırlayıcı ani yüksek sesleri kulaklığa ulaşmadan yakalar (üst sınır ayarlanabilir). Ayrıca Pegel bugün yaklaşık ne kadar ses dinlediğini ve bunun ne kadarının yüksek olduğunu sayar.
- **Ne yüksekti?** (Ayarlar → Ses): Son 15 dakikanın zaman çizelgesi her programın ne zaman ses çıkardığını gösterir. Yalnızca bellekte tutulur.
- **Uzaktan kumanda** (Ayarlar → Program): Pegel'i web adresleriyle kontrol et, örneğin adres çağıran bir Stream Deck eklentisiyle (“API Ninja”, “Web Requests”, yöntem GET) veya telefondan. Adresler gizli bir anahtar içerir, “Yeniden oluştur” eski adresleri geçersiz kılar. Varsayılan: yalnızca bu bilgisayardan. “Telefondan da (Wi-Fi'de)” ile gösterilen adresi telefonun tarayıcısında açarsın ve mikrofon sessiz, oda açık, sesler, profiller ve kanal sürgüleri olan bir kumanda elde edersin (Windows bir kez güvenlik duvarını sorar: “Özel ağlar”a izin ver). Komutlar: `mute`, `mikro-an`, `mikro-aus`, `naechstes-profil`, `raum`, `stille`, `sound/<id>`, `profil/<ad veya numara>`, `kanal/<kanal>/plus|minus|stumm|0–100`.
- **Mikrofon testi** (Mikrofon sayfası, her zaman var): Discord'un seni duyduğu gibi 5 saniye kaydeder ve sonra sana çalar.
- **Pegel'in kaynak kullanımı** (Ayarlar → Program): Pegel'in şu an ne kadar işlemci ve bellek kullandığını gösterir. İstersen Pegel bir süre alışılmadık derecede çok kullanırsa ekranın üstünde uyarır (en fazla 30 dakikada bir).
- **Ses kontrolü ve raporu kopyala** (2.51'den itibaren, sadece gösterir, hiçbir şeyi değiştirmez): Trafik ışığı çalma cihazının biçimini (örn. 48.000 Hz, 24 bit) gösterir ve çok düşükse uyarır. Pegel klip seslerini ortalama çok kısık ölçerse, ışık "Daha yüksek yap" (**Ekstra yüksek**'i artırır) veya "Böyle iyi" önerir. Ayarlar → Ses → Sorun olunca bölümünde **Kontrol → Kopyala**, yardım isteyen bir arkadaşına gönderebileceğin hazır bir metin kopyalar (sürüm, Windows, biçim, yayın koruması, kayıt programları, seviye).

---

## 5. Discord'u doğru ayarlamak

Discord'da sol alttaki **dişliye** → **Ses ve Görüntü**'ye tıkla:

| Ayar | Değer | Neden |
|---|---|---|
| Giriş cihazı | BEACN Mic ile: **“Microphone (BEACN Mic)”**. Pegel'in efektleriyle: **“CABLE Output”**. Aksi hâlde mikrofonun. “Voice Chat Mic (BEACN Mix Create)” veya “Varsayılan” **değil** | “Voice Chat Mic” **oyun/sistem sesi dahil bir karışımdır** – o zaman diğerleri “senden gelen her şeyi” duyar. Pegel bunu canlı kontrol eder ve seni uyarır |
| Çıkış cihazı | **“Varsayılan”** | Discord'u kulaklığından duyasın ve Pegel klipler için onu tam seste tutabilsin diye |
| Giriş hassasiyeti | “Otomatik olarak belirle” **kapalı**, kaydırıcı **en solda** | Ne zaman duyulacağına gürültü kapısı karar verir |
| Gürültü azaltma | **“Hiçbiri”** | İki kez filtrelenince ses teneke gibi çıkar |
| Yankı iptali | **açık** | Yankıya karşı ek koruma |
| Otomatik kazanç kontrolü | **kapalı** | Yoksa Discord ses seviyeni değiştirir |
| Zayıflatma | **%0** | Yoksa biri konuşur konuşmaz Discord oyunu ve müziği **yayında da** kısar. Senin için bunu Pegel'in “Otomatik kıs” özelliği üstlenir |

**Yayın yapmak:** ses kanalında **“Ekranını paylaş”**'a tıkla ve **oyunu uygulama olarak** seç. Oyun sesi tam seste yayına gider. İzleyiciler senin ve arkadaşlarının sesini ses kanalından duyar, iki kez değil.

**Tek tek arkadaşların ses seviyesi:** kişiye sağ tıkla → Kullanıcı Ses Seviyesi (%200'e kadar).

---

## 6. Windows'u doğru ayarlamak

Her şey **Windows Ses** içinde. Kurulum kontrolünde bunun için bir düğme var ya da: Windows tuşu, “Ses” yaz → “Ses ayarları” → “Diğer ses ayarları”.

- **Kayıttan yürütme:** kulaklığına sağ tıkla → **“Varsayılan Cihaz Olarak Ayarla”**.
- **Kayıt:** mikrofonunu varsayılan cihaz yap. BEACN ile: “Microphone (BEACN Mic)”, “Voice Chat Mic” değil. Pegel bu tür ara cihazları artık kendisi tanır.
- **Kayıt → Mikrofon → Özellikler → Dinle:** “Bu cihazı dinle” **kapalı** olmalı. Yoksa Windows sesini kendisi çalar ve sesin yayına karışır. Pegel bunu algılar ve tek tıkla kapatır.
- **Kayıt → Mikrofon → Özellikler → Düzeyler:** **%100**. Pegel'de bunun için bir düğme var.
- **İletişim:** **“Hiçbir şey yapma”**. Yoksa Discord çalışır çalışmaz Windows diğer tüm programları kısar. Pegel 2.24.1'den beri bu kısmayı kendisi tetiklemiyor (önceden Discord'un katılma seslerini kısık veya sessiz yapabiliyordu). 2.35.0'dan beri Pegel bu ayarı kendisi algılar ve **“Kapat”** düğmesiyle değiştirir (durum ışığında ve başlangıç kontrolünde).

---

## 7. Klip kaydetmek

Klip programları iki şekilde kaydeder. Hangisi olduğuna göre Pegel'de farklı bir şey ayarlarsın.

**Program program** (Discord Klipleri, Medal, Steam, Outplayed):
- Her programı Windows'un ona verdiği ses seviyesinde kaydederler. Yayın koruması sayesinde oyun ve müzik orada tam seste.
- **“Kliplerde Discord tam ses”** seçeneğini aç (Ayarlar → Ses). O zaman klipler arkadaşlarının seslerini her zaman tam seste alır, sen onları kendi ses seviyende duymaya devam edersin. Bunun için Discord'da çıkış cihazı **“Varsayılan”** olmalı.
- Klipte oyun seslere göre çok yüksekse: **“Yayında ve kliplerde oyun”** değerini düşür, örneğin %50'ye. Senin için hiçbir şey değişmez ve Discord tam seste kalır.
- **Discord Klipleri:** Discord → Ayarlar → Klipler: aç ve kısayolu not et.

**Duyduğun her şey** (NVIDIA, AMD, Xbox Game Bar):
- Bu programlar kulaklık sesini, yani tam olarak senin miksajını kaydeder.
- Pegel'deki ses seviyelerini klibin nasıl duyulmasını istiyorsan öyle ayarla. Pegel'deki kaydırıcılar daha yüksek, Windows ses seviyesi daha düşük olsun, o zaman klipler çok kısık olmaz.
- Pegel bu kayıt programlarını klibi daha da kısmasınlar diye kendisi %100'de tutar. Bunun için bir şey ayarlaman gerekmez.
- **NVIDIA kliplerinde sadece mikrofon mu var? (2.36.0'dan beri)** NVIDIA App, Pegel'in karışımını normalde gizlediği bir yolla kayıt yapar (Discord yayınında iki kez çıkmasın diye). O zaman klipte sadece mikrofonun olur. Çözüm: Ayarlar → Ses → **“NVIDIA ile klipler”** seçeneğini aç. Discord'da **oyun penceresini** yayınladığın sürece klipler ve Discord yayını aynı anda çalışır. **Bütün ekranı** yayınlarsan izleyiciler oyunu iki kez duyar, o zaman önce düğmeyi kapat.

Klip programında mikrofon olarak her zaman gerçek mikrofonunu seç (BEACN ile: “Microphone (BEACN Mic)”).

---

## 8. BEACN Mic ve Mix Create

Pegel **BEACN uygulamasının yerini alabilir**. Artık ayrı bir BEACN sayfası yok, her şey ilgili cihazın yanında:
- **Mikrofon:** “BEACN Mic algılandı” kartı, ses, **mikrofondaki ışık**, yedekler ve “BEACN uygulamasını tekrar kullan”
- **Kulaklık:** dinleme cihazı A/B ve BEACN Mic'teki kulaklık
- **Mix Create** (kendi sayfası, sadece bağlıyken): ekran, renkler, düğmeler ve tuşlar

Mikrofon ve Mix Create sayfalarının üstündeki kartlar mikrofonunun ışık renginde veya vurgu renginde parlar. **Efektler** açıkken konuştuğunda veya ses çalarken daha parlak olur ve ışıldarlar. BEACN bölümleri küçük bir **BEACN** etiketiyle işaretlidir.

**Devralmak:** Mikrofon veya Mix Create → **“Pegel devralsın”** → neyle dinlediğini seç. Bu iki cihaz için birlikte geçerlidir.
- Pegel cihazları yönettiği sürece BEACN uygulamasını kapatır. İkisi aynı anda olmaz.
- Mikrofon ayarların ilk bağlantıda **otomatik olarak yedeklenir**.
- En iyisi bir Discord görüşmesinin ortasında değiştirme, ses kısa süre kesilir.
- İstediğin zaman “Geri ver” ile **geri dönebilirsin**. BEACN uygulaması o zaman yeniden başlar.

**BEACN Mic ile mikrofon sayfası:** mikrofonla ilgili her şey tek yerde ve sanal kabloya hiç gerek olmadan **doğrudan mikrofonda** ayarlanır:
- Kazanç, çıkış
- Gürültü azaltma, gürültü kapısı, kompresör
- S sesleri, netlik, bass ve mikrofondaki ekolayzır
- **Ses:** Doğal, Net, Basslı, Sıcak, Podcast veya Stüdyo (Shure SM7B'den esinlenen), tek tıkla. Pegel bunun için ekolayzırı, kompresörü, S seslerini ve netliği doğrudan mikrofonda ayarlar (önce bir kez yedek alınır). Ekolayzırı sonra elle ince ayarlayabilirsin. Yazılım 1.3 veya üzeri gerekir.

**“Otomatik ayarla”** BEACN Mic'ini ölçer:
- Önceden hiçbir şeyi değiştirmen gerekmez. Gerekirse Pegel mikrofonu BEACN uygulamasından kendisi devralır, tam olarak BEACN Mic'i ölçer (Windows varsayılanı hangi mikrofon olursa olsun), Windows'ta sesini açar, %100'e getirir ve yönetici hakları olmadan mümkün olduğu kadar Windows'ta mikrofon erişimine izin verir.
- Her zaman gerçek mikrofon “Microphone (BEACN Mic)” ölçülür, asla BEACN uygulamasının “Audience Mix”, “Voice Chat Mic” veya “VOD Track” gibi ara yolları değil. Mix Create yoksa bunlar da BEACN Mic'e bağlıdır.
- Ölçümden önce yedek alınır.
- 12 saniye boyunca gürültü azaltma, kapı ve kompresör, Pegel gerçek mikrofonunu duyabilsin diye kısa süre kapalıdır. Sonrasında kendiliğinden yeniden açılırlar.
- Ardından Pegel kazancı, çıkışı, gürültü azaltmayı, gürültü kapısını ve kompresörü uygun şekilde ayarlar. Ton, ekolayzır ve ışık olduğu gibi kalır. Yani seçtiğin ses yeniden ölçümden sonra da korunur.

**Ne nerede:**
- Bağlantı ve yazılım: Mikrofon veya Mix Create sayfasının üstündeki kartta
- Geçiş için **dinleme cihazı A/B**, örneğin AirPods ve mikrofondaki kulaklık (Kulaklık)
- Mikrofondaki kulaklık: ses seviyesi, kendi sesin, kulaklık türü (Kulaklık)
- Renklerinde önizleme halkalı **mikrofondaki ışık** (Mikrofon)
- On tasarımda Mix Create ekranı (Mix Create sayfası) (Cam, Cam + çubuklar, Doluluk, Neon, Analog, LED, Pegel, Çubuklar, Minimal, Canlı). **Cam**, Pegel'deki durum kutucukları gibi görünür. **Cam + çubuklar** ses seviyesini büyük, parlayan bir çubuk olarak gösterir. **Doluluk** (2.45'ten beri) her kartı kanal rengiyle bir bardak gibi doldurur, üstte bir dalga ile. **Neon**, kartın etrafında parlayan bir tüp dolaştırır; ses ne kadar yüksekse o kadar uzağa, retro bir ızgaranın önünde. **Analog**, eski mikserlerdeki gibi sıcak ışıklı ibreli göstergeler gösterir. **LED**, profesyonel bir mikserdeki gibi ışık segmentleri gösterir. Ekran yalnızca bir şey değiştiğinde (ör. bir düğmeyi çevirdiğinde) yeni bir görüntü alır, o zaman da yalnızca değişen kaydırıcılar için. Bu işlem süresinden tasarruf sağlar (2.22'den beri simsiz).
- **Düğme renkleri:** her kanal ve çıkış, ekran ve tuş ışığı için kendi rengini alır, ör. Oyun yeşil. Sondaki renkli alan serbest renk seçimini açar. Kanal rengi mikserde de geçerlidir.
- Geri yüklemek için **yedekler** ve **“BEACN uygulamasını tekrar kullan”** (Mikrofon; mikrofon yoksa Mix Create sayfası)

**Mix Create:**

| Kontrol | Ne yapar |
|---|---|
| Döner düğmeler | Pegel kanallarının ses seviyesi, sonuncusu çıkıştır |
| Düğmeye basmak | Sessiz aç ve kapat |
| Mikrofon düğmesi | BEACN uygulamasındaki gibi mikrofonun için ayrı bir düğme: çevirmek = Windows'taki mikrofon ses seviyesi, basmak = mikrofonu sessize al (her yerde geçerli, Discord'da da). Varsayılan olarak en başta, “Düğmeler ve tuşlar” altında açılıp kapatılabilir, rengi “Düğme renkleri” altında |
| Düğme sıralaması | Ekran önizlemesinde (Mix Create sayfasının üstünde) bir düğmeyi fare veya parmağınla Mix Create'te durması gereken yere sürükle, örneğin mikrofonu üçüncü sıraya. Dörtten fazla düğme varsa her ekran sayfası ayrı bir resim olarak görünür ve sayfalar arasında da sürükleyebilirsin. Çıkış her zaman en sağda kalır. “Sıralamayı sıfırla” normal sırayı geri getirir. Pegel mikserindeki sıralama bundan etkilenmez |
| Ok tuşları | Sonraki kanal sayfası |
| Mix tuşu | Dinleme cihazı A/B değiştir |
| Düğmelerin altındaki tuşlar | **Serbestçe atanabilir** (profil yükle, sonraki profil, mikrofon sessiz, dinleme cihazını değiştir). Mix Create sayfasında ayarlanır; bir **tuş testi** basınca hangi tuş olduğunu gösterir |

---

## 9. Güncellemeler

Pegel her 10 dakikada bir kendiliğinden güncelleme arar. Yeni bir sürüm olduğunda, hangi sayfada olursan ol pencerenin üstünde bir bildirim kayarak gelir ve Windows sağ alttaki Pegel simgesinde kısa bir mesaj gösterir. Bildirimde **“Yenilikler neler?”** bulunur. **“Şimdi güncelle”**'ye tıklamak güncellemeyi indirir, kontrol eder ve Pegel'i yeniden başlatır. Ayarların korunur. Kendin aramak için: Ayarlar → Program → “Güncellemeleri denetle”.

Her sürümde nelerin değiştiği Pegel klasöründeki **AENDERUNGEN.md** dosyasında (Almanca) ve [GitHub'daki sürümlerde](https://github.com/kaeyner/pegel/releases) yazar.

---

## 10. Bir şey çalışmazsa

| Sorun | Çözüm |
|---|---|
| Bir program sessiz veya Pegel “yeniden başlat” gösteriyor | Programı bir kez kapat ve yeniden aç |
| Oyunlar Pegel ile Pegel olmadan daha kısık | Ayarlardaki **durum ışığına** bak: Discord çalışınca Windows oyunların sesini kısıyor mu? O zaman “Kapat”. Oyun Pegel'de %100'ün altında mı? O zaman “%100 yap”. 2.34'e kadar Pegel bir programı ilk algıladığında Windows ses seviyesini yanlış çeviriyordu (%50 duyulur şekilde %25 oluyordu), 2.35.0'da düzeltildi |
| Yayında bir şey çok kısık | Yayın koruması açık mı? Discord'da **zayıflatma %0** mı? Windows Ses → İletişim altında “Hiçbir şey yapma” seçili mi? |
| Sesim yayında iki kez duyuluyor | Pegel'de mikrofonda “Yayın kapalı” ve Windows'ta “Bu cihazı dinle” kapalı (Pegel bunun için bir uyarı gösterir) |
| Biri kendini iki kez duyuyor / yankı | Mikrofonda “Otomatik ayarla”, kulaklığı biraz kıs, hoparlör kullanma, Discord'da yankı iptali açık |
| Kliplerde sesler kısık | Bkz. [Klip kaydetmek](#7-klip-kaydetmek) |
| Ses cızırdıyor veya takılıyor | Ayarlar → Ses → “Ekstra kararlı”yı aç |
| Discord çubuğu sürekli yeşil kalıyor / diğerleri arka plan gürültümü duyuyor | Gürültü kapısı aralarda kapanmalı. BEACN Mic: bir kez **“Yeniden ölç”** ya da Mikrofon → **Gürültü kapısı** → “Başlangıç” eşiğini sessizlikte çubuk düşene kadar yükselt. Alternatif olarak Discord hassasiyet kaydırıcısını sessizlikte tetiklenmeyecek kadar sağa kaydır |
| Sesim bazen yüksek, bazen alçak ulaşıyor | BEACN Mic: bir kez **“Yeniden ölç”**. Pegel'in mikrofon efektleriyle: **ses seviyesi dengelemeyi** aç (varsayılan olarak açık) |
| Sesim kesik kesik geliyor / kelime sonları eksik | Genelde gürültü kapısı çok erken kesiyor. BEACN Mic: bir kez **“Yeniden ölç”**. Discord'da hassasiyet kaydırıcısını **çok fazla sağa kaydırma** |
| Bir süre sessiz kalınca Discord “mikrofonundan ses algılanmıyor” diyor (hata 3002) | 2.45'e kadar gürültü kapısı tamamen kapandığında Pegel duraklamalarda tam sessizlik gönderiyordu. Discord bunu bozuk mikrofon sanıyor. 2.46.0'dan itibaren Pegel duyulmayacak kadar hafif bir taban gürültüsü ekliyor, böylece mesaj gelmiyor. Yine de çıkarsa: Discord'da mikrofon olarak Pegel'in yolunun seçili olduğunu kontrol et (“Mic Relay” veya “CABLE Output”) |
| “Otomatik ayarla” beni duymuyor | 2.23.1'den beri sesinin gelip gelmediğine yalnızca asıl ölçüm karar veriyor. Mikrofona uzakken ya da odada iki kişiyken bile toleranslı. Mesaj yine de çıkarsa: önce **mikrofon izni**: Windows Ayarları → Gizlilik → Mikrofon: “Mikrofon erişimi”ni ve en altta “Masaüstü uygulamalarının mikrofonunuza erişmesine izin verin”i aç. Pegel bunun için bir düğme sunar. Sonra: Windows varsayılanı olarak doğru mikrofon, sessizde/0'da değil, daha yakın (yaklaşık bir el genişliği) ve normal sesle konuş |
| Discord sesleri (biri katılınca/ayrılınca) kısık veya hiç yok, konuşmalar normal | Pegel'i 2.24.1 veya daha yeni sürüme güncelle ve sohbet kanalında **“Sesler”** çubuğunu yükselt. Discord → Ayarlar → Bildirimler → Sesler: “Katılma”/“Ayrılma” açık mı? Sesler her zaman **Windows varsayılan cihazında** çalar, Discord'un çıkış cihazında değil: Windows başka bir cihazdaysa onları orada duyarsın. İşe yaramazsa: Windows Ses → İletişim → **“Hiçbir şey yapma”** ve Discord'u yeniden başlat |
| Discord: “Çıkış cihazını Varsayılan yap” | Discord'da Ses ve Görüntü altında çıkış cihazını “Varsayılan” yap ve Discord'u yeniden başlat |
| Mix Create ekranı donuyor | Mix Create → “Ekranı yeniden bağla”, gerekirse USB kablosunu kısa süre çıkarıp tekrar tak |
| Pegel hiç tepki vermiyor | Sağ altta saatin yanında Pegel simgesine sağ tıkla → Çık, sonra “Pegel starten” |
| Virüs koruması Pegel'i bildiriyor veya kendiliğinden kapatıyor | Pegel (henüz) yaygın tanınmadığı için yanlış alarm. Defender penceresinde bir kez **“Cihazda izin ver”**'i seç. Pegel imzalıdır. **Ayarlar → Program → Pegel'e güven** altında imzayı tek tıkla bilgisayarında güvenilir olarak kaydedersin |

Pegel çıkarken, oturumu kapatırken ve hatta bir çökmeden sonra tüm programları kendiliğinden eski hâline getirir.

---

## 11. Pegel'den çıkmak veya kaldırmak

- **Çıkmak:** saatin yanındaki Pegel simgesine sağ tıkla → Çık, ya da Ayarlar → Program altında „Pegel'den çık“ düğmesini basılı tut. Tüm programlar yine her zamanki gibi çalar.
- **Kaldırmak:**
  1. Ayarlarda “Windows ile başlat”ı kapat.
  2. Pegel'den çık.
  3. Pegel klasörünü sil.
  4. İstersen `%APPDATA%\Pegel` klasörünü de sil. Ayarların ve BEACN yedeklerin orada durur.

Pegel Windows'a hiçbir şey kurmaz ve hiçbir veri göndermez. Sadece GitHub'a yeni bir sürüm olup olmadığını sorar.

---

## 12. Meraklılar için: kendin geliştir

Pegel klasörünü yapay zekâ aracında (Claude Code, Cursor, Copilot vb.) aç ve ne istediğini anlat. Yapay zekâ için tüm teknik bilgiler **AGENTS.md** dosyasında (Claude için ayrıca **CLAUDE.md**'de). Kaynak kod ve açıklamaları Almancadır.

| Dosya | İçerik |
|---|---|
| `index.html` | Arayüz (görünüm, sayfalar, kurulum kontrolü) |
| `motor/Programm.cs` | Kontrol: programları tanıma, yönlendirme, kaydetme, sorun bildirme |
| `motor/Programm.Server.cs`, `Programm.Extras.cs`, `Programm.Beacn.cs` | küçük sunucu; profiller, otomatik sinema modu, mesafe; BEACN bağlantısı |
| `motor/Audio.cs` | Ses: yakalama, karıştırma, kulaklık sesi, eşit ses, mikrofon efektleri, ölçüm |
| `motor/test/klangtest.ps1` | Ses testi: sinema modunu, eşit sesi ve mekanı test sinyalleriyle kontrol eder |
| `motor/Beacn.cs`, `motor/Pult.cs` | BEACN Mic ve Mix Create |
| `motor/Extras.cs` | Klavye kısayolları ve ekran üstü gösterge |
| `motor/Update.cs` | Güncellemeler |
| `motor/bauen.cmd` | `Pegel.exe` dosyasını derler |
| `Pegel starten.vbs` | gerekirse derler ve başlatır |
| `sprachen/` | Çeviriler (İngilizce, Türkçe) `texte-*.tsv` içinde, araç `sprachen.mjs` |

**Dikkat:** bir güncelleme kendi değişikliklerinin üzerine yazar. Pegel onları önce `Sicherungen\` altında yedekler. Pegel'i sadece kendin için değiştiriyorsan `motor/update-quelle.txt` dosyasını sil, o zaman artık güncelleme gelmez.
