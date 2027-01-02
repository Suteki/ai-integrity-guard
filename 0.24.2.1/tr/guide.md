# AI Integrity Guard · 0.24.2.1

[Kullanım kılavuzu](https://suteki.github.io/ai-integrity-guard/0.24.2.1/tr/) · [Mac için indir](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)


### İlk adımlar

- [Genel bakış](#overview)
- [Yükle ve kapsamı kontrol et](#install)
- [Kod ajanlarıyla çalışma](#cases)
- [Yüksek güvenliğe sahip bir sistemde geri alma işlemi yapmadan önce dikkatli olunması gerekir](#limits)

### Örnek proje

- [Yolunu koru, yakıt değişikliğini geri al](#moonpost)

### Nasıl yapılır

- [Otomatik aracı koruması](#g-connect)
- [Korumalı çalıştırma](#g-run)
- [Etkinlik akışı](#g-activity)
- [İşleri takip edin](#pulse)
- [Yeniden oynat](#replay)
- [Oturum geçmişi](#g-history)
- [Geri yükleme noktaları](#g-points)
- [Guard tarihçesi](#g-storage)
- [Aracı güvenlik duvarı](#g-rules)
- [Hangi isteklerin devam edebileceğini belirle](#firewall)
- [Beceriler](#g-skills)
- [İstatistikler](#g-reports)
- [İzole](#g-isolation)
- [Durum denetimi](#g-recovery)
- [Veil ile eşleştirin](#connected)
- [Bir geri alma yolu tutun](#recovery)

### Başvuru

- [Kestirmeler ve tercihler](#shortcuts)
- [Erişilebilirlik](#accessibility)
- [Terminal ve MCP](#terminal)
- [CLI başvuru kılavuzu](#cli-reference)
- [MCP araçları](#mcp-tools)
- [Çevrimdışı modu](#offline)
- [Çalışan bir görevi kontrol edin](#cancel)
- [Sürüm notları](#release)

<a id="overview"></a>

## Genel bakış

**AI Integrity Guard**, yapay zekâ destekli kodlama ajanlarının yaptıklarını izlemenizi ve dosyalardaki istenmeyen değişiklikleri geri almanızı sağlayan bir macOS uygulamasıdır.

Guard, bir agent çalışmadan önce proje üzerine yerel bir snapshot alabilir. Agent çalışırken, hangi dosyaları değiştirip, hangi araçları çalıştırdığını ve nerede bağlanıldığını görebilirsiniz. Bir veya daha fazla oturumdan farkları inceleyin ve sadece seçtiğiniz dosyaları geri yükleyin.

Guard kendi başına çalışır. Kodunuzun bir maskeli örneğini izlemek için [Veil](https://suteki.github.io/veil/0.24.2.1/tr/) ile birlikte kullanın.

[GateCheck](https://github.com/Suteki/gatecheck) macOS güvenlik ayarlarını, DNS’i ve Git depolarını değişiklik yapmadan denetler.

![Kiro ve beş işçiden iki seçilen dosya ve bir geri alma kaydına kadar](../media/tr/moonpost.gif)

*Moonpost, uçuş MP-07. Gerçek Guard ekranları, sanal agent ve trafiğe sahiptir. Demo, diske beş dosyayı değiştirir ve iki dosyayı geri alır. CPU, kota ve token değerleri örneklerdir.*

<a id="install"></a>

## Yükle ve kapsamı kontrol et

[Mac için indir · 0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

Uygulamayı yeniden açtığınızda aynı macOS hesabının etkin penceresine dönersiniz. CLI ve MCP aynı anda çalışabilir.

Dil değiştirme için **Ayarlar**'ı açın ve sağ üstteki Dünya simgesi menüsünü kullanın.

![Ayarlar](../media/tr/appearance.png)

1. macOS 14 veya sonraki sürümlerde Apple silikon cihazlarında, imzalı ve onaylı DMG dosyasını açın. Uygulamalar bölümüne **AI Integrity Guard**'u sürükleyip orada başlatın. Aynı anda bir örneğini aktif tutun. Uygulamayı yeniden yüklemekten önce kayıtları tamamlayın.

   ![1 · AI Integrity Guard](../media/tr/welcome.png)

2. **Ayarlar → Koruma** bölümünde istemcinizi bağlayın. Codex Desktop ve CLI, Antigravity, Gemini CLI ve Claude Code kanca olayları gönderebilir. İstenirse istemcide güveni onaylayın ve yeni bir oturum başlatın. Başka bir araç için **Korumalı çalıştırma** seçeneğini ve çalıştırılacak komutu seçin.

   ![2 · Otomatik aracı koruması](../media/tr/protection.png)

3. **Sağlık Kontrolü**'nü açın ve **Yeniden Kurulum Testi**'ni kullanılamayan dosyalar üzerinde çalıştırın. Geri alım yapmadan önce proje klasörünü, depolama rezervini ve alım durumunu kontrol edin. Sadece bir bağlantılı hook'un var olması, bir kesit dosyasının mevcut olduğunu göstermez.

   ![3 · Durum denetimi](../media/tr/health.png)

[Aracı bağlantıları](../media/tr/protection.png) · [Oturum geçmişi](../media/tr/history.png) · [Canlı etkinlik](../media/tr/activity.png)

<a id="cases"></a>

## Kod ajanlarıyla çalışma

**Haritada Codex görünüyor. Sonraki değişikliği geri alabilir miyim?** [Ajan bağlantısını](../media/tr/protection.png) kontrol et ve proje klasöründe yeni bir sohbet aç. O klasörün anlık görüntüsünün hazır olmasını bekle. Yer yoksa görevi ertele. Sonradan yer açmak eski dosyaları geri getirmez.

![Otomatik aracı koruması](../media/tr/protection.png)

**Aynı projeyi iki ajan ve ben düzenledik.** [Oturum geçmişinde](../media/tr/history.png) iki çalıştırmayı da seç. Kendi değişikliğini korumak için `config.json` dosyasını seçme. Geri alma önizlemesinde yalnızca oluşturulan dosyaların bulunduğunu doğrula.

![Oturum geçmişi](../media/tr/history.png)

**Yeni bir beceri tanımadığım bir alan adına erişmek istiyor.** Guard izin isterse bekleyen isteği reddet. [Becerinin kaynağına ve onu kimin çağırdığına](../media/tr/skills.png) bak. Alan adını beklediğin hizmetle karşılaştır. Paylaşılan IP adresi tek başına isteği kimin gönderdiğini göstermez.

![Beceriler](../media/tr/skills.png)

**Gece token kullanımı arttı.** [İstatistiklerde](../media/tr/statistics.png) günü seçip ajanları ve modelleri karşılaştır. Artış önbellekteki girdilerden kaynaklanıyorsa sağlayıcının faturasındaki gerçek tutarı kontrol et.

![İstatistikler](../media/tr/statistics.png)

<a id="limits"></a>

## Yüksek güvenliğe sahip bir sistemde geri alma işlemi yapmadan önce dikkatli olunması gerekir

- **Snapshot hazır** olarak tam projeniz için onaylayın. Düşük boşluk, eksik izinler veya kullanılamayan klasörler sadece bir etkinlik kaydı bırakabilir. Bağımsız bir yedekleyin.
- Bir klasör örneği, görünmeyen dosyalar ve kimlik bilgilerini de içerebilir. Dışa aktarılan arşivleri koruyun. Paylaştanızdan önce raporları okuyun. Tarih kaydını silme, geri alma için gerekli sürümleri kaldırabilir.
- Aynı klasördeki başka bir işlemin yaptığı değişiklikler aynı farkta görülebilir. Geri alma, yüklenen verileri hatırlamaz, uzak API çağrılarını geri alır veya Mac'in tamamını geri yüklemeyi sağlar.
- Bir bağlantı, birçok istek taşımak üzere olabilir. Şifreli trafiğin, çocuk süreçlerin ve desteklenmeyen dış araçların sadece kısmını görebilmesi mümkündür. İlgili verilerin orijinal sistemle ulaşmaması gereken işlerde, bir ayrılan guest kullanın.

![Sadece log · Kesit yok](../media/tr/space.png)

<a id="moonpost"></a>

## Yolunu koru, yakıt değişikliğini geri al

Moonpost örneğinde, bir agent, bir teslimat rotasını iyileştirirken aynı zamanda yakıt rezervini azaltır ve arka planda bir debug dosyası bırakır. Yeni rotayı koruyun ve iki istenmeyen değişimi geri alın.

[Moonpost'ı indir](../examples/moonpost-guard.zip) ve yeni bir klasörde çıkar. Bir model hesabı olmadan bu alıştırmayı çalıştırabilirsiniz. İçerikli README, kopyalama komutunu açıklar.

1. **⌘N** tuşuna basıp sadece `Moonpost/Before` seçin, ardından **Özel komut** seçeneğini seçip aşağıdaki satırı girin.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

![1 · Korumalı çalıştırma](../media/tr/launch.png)

2. **Hazırla Çalıştır** seçin. Yol ve başlangıç snapshot'ı kontrol edildikten sonra **Çalıştır** seçin. [Oturum](../media/tr/session.png)’u açın ve [dosya farkını](../media/tr/files.png) inceleyin. 48 parsel ve üç durak var, ancak rezervde sadece 5% yakıt vardır.

   ![2 · Oturum geçmişi · Moonpost](../media/tr/session.png) ![2 · Dosyalar → Önceden / Sonra / Fark](../media/tr/files.png)

3. Sadece `flight.json` ve `debug.trace`'i seçin. **Önizleme Geri Al… → Güvenli**'yi seçin. Bir değiştirme ve bir silme beklenir. Diğer yollar görünüyorsa iptal edin.

   ![3 · Bir değiştirme ve bir silme işlemi içeren güvenli önizleme](../media/tr/rollback.png)

4. **Geri Al · 2** seçin. [Geriyi alma kaydı](../media/tr/result.png)’nı kontrol edin. Reserv, 20%’e döndü. İz, kayboldu. Yol, harita ve test hâlâ var.

   ![4 · Oturum geçmişi · Moonpost](../media/tr/result.png)

Bir live batch'ı da [Agent Pulse'da](../media/tr/batch.png) inceleyebilirsiniz. Birden fazla çalışmayı seçmek için **Session History**'de onları seçip birleştirilmiş önizleme ile inceleyin. Güvenli mod, çakışmaları, boşlukları ve belirsiz sahiplikleri atlar. Farklı bir politika seçmeden önce, ayni anda yapılan düzenlemeleri kontrol edin. Birden fazla agent arasında uzanan çalışmayı başlatmadan önce, bir restore point oluşturun.

![Oturumları seç → Değişiklikleri Görüntüle → Geri almayı önizle](../media/tr/batch.png)

<a id="g-connect"></a>

## Otomatik aracı koruması

**Ayarlar → Koruma → Otomatik aracı koruması** · Bağlı ajanlar için varsayılan olarak açıktır. İşareti kaldırmak otomatik kaydı ve adres kontrollerini duraklatır. Yeniden bağlanınca seçiminiz korunur.

![Ayarlar → Koruma → Otomatik aracı koruması](../media/tr/paused.png)

Önce geçici bir projede bağlantıyı deneyin. Ajandan yalnızca `check.txt` dosyasını oluşturmasını isteyin ve Guard’da ilgili kaydı açın.

1. **Ayarlar → Koruma → Otomatik aracı koruması → Bağlan** (⌘,). Kullandığınız istemcileri bağlayıp yeni bir oturum başlatın.

2. **Kanalı kontrol et**. Test yalnızca bağlantıyı doğrular. Anlık görüntü oluşturmaz.

   ![1–2 · Otomatik aracı koruması](../media/tr/protection.png)

3. Gerçek projede çalışmaya başlamadan önce şu durumu arayın **Anlık görüntü hazır**.

   ![3 · Anlık görüntü hazır](../media/tr/session.png)

### Müşteri

- **Codex Desktop / CLI** · Hooks bölümünde Guard komutlarını onaylayın. Kayıt, isteğin gönderilmesinden tamamlanma bildirimine kadar sürer.
- **Antigravity** · Birden fazla model çağrısı aynı kayda ait olabilir. Ana isteğin bitmesini bekleyin.
- **Gemini CLI** · Ajan turunun başlangıç ve bitiş olaylarını veya oturumun kapanışını kontrol edin.
- **Claude Code** · İsteği ve durma, hata veya oturum sonu olayını bulun.

**Sadece log · Kesit yok**. Ayrılmış boş alanı kontrol edin veya daha küçük bir klasör seçin. Günlük tek başına dosya kurtaramaz.

![Sadece log · Kesit yok](../media/tr/space.png)

**Bağlantıyı kes**. İstemcinin bağlantısını kesmeden önce geçerli görevin bitmesini bekleyin.

<a id="g-run"></a>

## Korumalı çalıştırma

Depo dışında boş bir klasör seçin. `touch check.txt` komutunu bir kez çalıştırın. Yalnızca bir yeni dosya görmelisiniz.

1. **⌘N → Klasör seçin → Özel komut**. Parola veya anahtar içermeyen, etkileşimsiz bir komut seçin.

   ![1 · Korumalı çalıştırma](../media/tr/launch.png)

2. **Başka bir klasörün korunması**. Gizli dosyaları ve ek klasörleri kontrol edin.

   ![2 · Başka bir klasörün korunması](../media/tr/folders.png)

3. **Çalıştır hazırla → Çalıştır** → Dosyalar → Fark

   ![3 · Dosyalar → Önceden / Sonra / Fark](../media/tr/files.png)

**Ayarlar → Entegrasyonlar → Özel Agent ekle**. Ajanın çalıştırılabilir dosyasını seçin. Node.js gibi ortak bir yorumlayıcı ilgisiz işlemleri de kapsayabilir.

**Cursor / GitHub Copilot** · **Entegrasyonlar → Olay Ayarlarını Kopyala**. Kod parçasını inceleyip gerekli girdileri istemci ayarlarına ekleyin. Yalnızca kopyalamak hiçbir şeyi değiştirmez. Tek başına olaylar anlık görüntü sağlamaz.

![Ayarlar → Entegrasyonlar → Özel Agent ekle](../media/tr/integrations.png)

**Ayarlar → İzleme → Arka planda agent süreçlerini tespit et**. Klasör olayları, bir dosyayı kimin değiştirdiğini belirleyemez. Değişiklik yapmadan önce bir restore noktası oluşturun.

![Ayarlar → İzleme → Arka planda agent süreçlerini tespit et](../media/tr/monitoring.png)

<a id="g-activity"></a>

## Etkinlik akışı

Bir işlem dosya okurken başka bir işlem veri gönderiyorsa olayları ilişkilendirmeden önce her işlemi kimin başlattığını belirleyin.

1. **⇧⌘L → Agent Pulse → Ağaç**. PID ile arayıp alt düğümü açın. Üst işlemi ve geçen süreyi kontrol edin.

   ![1 · Agent Pulse](../media/tr/tree.png)

2. **Kaynaklar**. Agent toplamları çocuk süreçleriyle birlikte içerir. Çubuklar her sütundaki en büyük değerle karşılaştırılmıştır.

   ![2 · Kaynaklar](../media/tr/resources.png)

3. **Hedefler**. Oklar trafiğin yönünü gösterir. Ortak bir adres, agent'ler arasında iletişim kurmaz.

   ![3 · Hedefler](../media/tr/destinations.png)

4. **⇧⌘A → Etkinlik akışı → 15 dakika → Duraklat**. Yalnızca görünüm duraklatılır. Kayıt devam eder.

5. **Sadece belirtilmiş girişleri göster** · Yol, agent ya da adres

   ![4–5 · Etkinlik akışı](../media/tr/activity.png)

**Ağ → Bu çalışmanın tanımları** · Alındı / Gönderildi / Bağlantılar / Entegrasyon istekleri

![Ağ → Bu çalışmanın tanımları](../media/tr/session.png)

<a id="pulse"></a>

## İşleri takip edin

![Agent Pulse](../media/tr/tree.png)

**Agent Pulse**’da bir düğümü, atasına, gözlenen aktiviteye, zaman ve mevcut dosya ya da ağ bilgilerine göre açın. Yeniden oynatma sırasında Kiro, RTK ve bir anonimizatöre üzerinden Codex, Antigravity, Claude Code ve iki yerel işleyici olan Qwen3 ve Qwen4’lere vekil eder. İndirilebilecek alıştırmada tek yerel komut kullanılır.

![Agent Pulse · PID](../media/tr/processes.png) ![Agent Pulse · İşleri takip edin](../media/tr/board.png)


- İşlemi karşılaştırmak için [resource use](../media/tr/resources.png)’u kullanın. Çalışmanın hangi zamanlarda çakıştığını görmek için Timeline’i, bağlantıları gruplamak için ise Destinations’ı kullanın. Kullanılmayan görünümü Ayarlar'da gizleyin.

![Kaynaklar](../media/tr/resources.png) ![Agent Pulse · Etkinlik akışı](../media/tr/timeline.png) ![Hedefler](../media/tr/destinations.png) ![Kestirmeler ve tercihler](../media/tr/views.png)

- [İstatistikler](../media/tr/statistics.png) bölümünde takvimi aracıya ve modele göre filtreleyin. Renk en çok kullanılan aracıyı, yoğunluk ise toplam etkinliği gösterir. Girdileri, önbellekteki belirteçleri, çıktıları ve bildirilen kotaları karşılaştırın. RTK tasarrufu yalnızca ölçüm varsa tahmin edilir. Boş değer Guard’ın ölçüm alamadığını gösterir.

![İstatistikler](../media/tr/statistics.png)

- [flagged activity](../media/tr/suspicious.png) ve [skills](../media/tr/skills.png)’ı inceleyin. Bir indirme, doğrudan bir yorumlayıcıya gönderildiğinde incelemeye değerdir. Bir beceriyi kaldırmadan önce kaynak, dosyalar ve çağrıcıyı inceleyin. Sadece bir uyarı, niyeti doğrulayamaz.

![Güvenlik → Etkinlik](../media/tr/suspicious.png) ![Beceriler](../media/tr/skills.png)

<a id="replay"></a>

## Yeniden oynat

**Tüm gruplar → Uygulamaya göre** · Tüm grupları karşılaştırın veya süreçleri uygulamaya göre gruplandırın. İki PID tek sohbete ait olabilir.

![Agent Pulse · İşleri takip edin](../media/tr/board.png)

**⌥⌘L** · **Tam ekranda izle** · Önce pencereyi istediğiniz ekrana taşıyın. Dönmek için Esc tuşuna basın.

### Agent Pulse → Harita → Yeniden oynat

Ajan, proje ve kanalları seçin. Zaman çizelgesine tıklayın veya çizelge odaktayken ← ve → tuşlarını kullanın. Boşluk tuşu oynatmayı başlatır ya da duraklatır. Görünümü değiştirdiğinizde konum korunur.

![Yeniden oynat](../media/tr/replay.png)

**Risklerde duraklat** · İşaretli olayda oynatmayı duraklatır. Kayıt sürer.

**Yer imi ekle → Yer imleri** · Geçerli olayı kaydedin ve yan menüden olaya geri dönün. Geçmişi temizlemek yer imlerini siler.

![Yeniden oynat](../media/tr/clock.png)

### Seçili aralık

**Karşılaştır → Olaylar** · A ve B noktalarını ayarlayın veya Shift ile sürükleyin. Olay filtreleri listeyi daraltır. Aralıktaki ilk ve son anlık görüntüyü karşılaştırın. Fark, dosyayı kimin ne zaman düzenlediğini kanıtlamaz.

**Karşılaştır → Anlık görüntüler → Geri almayı önizle** · Ana pencerede her iki anlık görüntüye sahip tam oturumları seçin. Olay filtreleri dosyaları sınırlamaz. Onaylamadan önce yolları kontrol edin ve korumak istediğiniz değişikliklerin işaretini kaldırın. Guard çakışmaları atlar.

![Karşılaştır → Olaylar](../media/tr/interval.png)

**Rapor** · Seçili veya görünür aralığı PDF ya da TXT olarak dışa aktarın.

![İstatistikler · PDF](../media/tr/summary.png)

<a id="g-history"></a>

## Oturum geçmişi

İki ajan `route.json` dosyasını değiştirdiyse ikisini de duraklatıp kendi değişikliklerinizi ayrı bir yere kaydedin.

1. **⌘2 → ⌘F** · Proje, dosya, agent ya da PID. Anlık görüntü olmayan oturumlar logda yer alır. Dosyaların değişmediğini doğrulayamaz.

   ![1 · Oturum geçmişi](../media/tr/history.png)

2. **Harita Değiştir** → `route.json`

   ![2 · Harita Değiştir](../media/tr/session.png)

3. **Dosyalar → Önceden / Sonra / Fark**. Daha yeni sürümde korumak istediğiniz değişiklikler olup olmadığına bakın.

   ![3 · Dosyalar → Önceden / Sonra / Fark](../media/tr/files.png)

4. **Oturumları seç → Değişiklikleri Görüntüle → Geri almayı önizle** (⇧⌘R). İki çalıştırmayı da seçin. Filtreleri temizleyin ve onaylamadan önce silinecekler dahil tüm seçili yolları kontrol edin.

   ![4 · Oturumları seç → Değişiklikleri Görüntüle → Geri almayı önizle](../media/tr/batch.png)

### Geri almayı önizle

- **Güvenli**. Çakışmaları, eksik geçmişi ve kimin yaptığı belirsiz değişiklikleri atlar.
- **Düzeltmeleri birleştir**. Uyumlu metin düzenlemelerini korur. Çakışmaları çözülemeyen dosyaları atlar.
- **Tam geri yükleme**. Her projenin seçili yollarını, seçili en eski oturumun başındaki durumuna getirir. Bu işlem daha yeni değişikliklerin üzerine yazabilir.

![Oturum geçmişi](../media/tr/rollback.png)

**Geri alınanları yinele**. Geri alma işlemini tersine çevirmek için yeni kaydı açıp ters planı inceleyin ve onaylayın. Birden fazla proje varsa her kaydı ayrı inceleyin.

![Oturum geçmişi · Moonpost](../media/tr/result.png)

<a id="g-points"></a>

## Geri yükleme noktaları

Taşıma öncesinde başlangıç durumunu kaydedin. Ada tarih ekleyin.

1. **⇧⌘S → Yedek noktası adı → Yedek Noktası Kaydet**. Yazma işlemlerinin bitmesini bekleyin. Klasörü ve atlanan öğeleri kontrol edin.

   ![1 · Geri yükleme noktaları](../media/tr/point.png)

2. **Geri yükleme noktaları → Mac ile karşılaştır**. Taşıma sonrası farkları inceleyin ve yalnızca geri yüklemek istediğiniz yolları seçin.

   ![2 · Dosyalar → Önceden / Sonra / Fark](../media/tr/files.png)

3. **Ayarlar → Depolama → Guard çalışırken planla → Planlama için Klasör Seç**. Aralık seçin ve Guard’ı açık bırakın.

   ![3 · Ayarlar → Depolama → Veri yönet](../media/tr/storage.png)

4. **Dış depolama seçin**. En az dahili disk kapasitesinde, desteklenen bir sürücü kullanın. Sürümleri okuyabilmek için bağlı tutun.

   ![4 · Dış depolama seçin](../media/tr/drives.png)

**Time Machine Yedeklemesini Başlat**. Sistem Ayarları'nda önce bir Time Machine diski ayarlayın. Guard restore noktaları bağımsız çalışır.

<a id="g-storage"></a>

## Guard tarihçesi

Mac değiştirmeden önce kayıtları bitirip kaydedilen sürümleri içeren diskleri bağlayın.

1. **Ayarlar → Depolama → Veri yönet** · Guard tarihçesi

   ![1 · Ayarlar → Depolama → Veri yönet](../media/tr/storage.png) ![1 · Guard tarihçesi](../media/tr/archive.png)

2. **Dışa aktar → Anahtar kaydedildi → Klasör seçin ve dışa aktarın**. Arşivi projenin dışında kaydedin.

   ![2 · Dışa aktar → Anahtar kaydedildi → Klasör seçin ve dışa aktarın](../media/tr/export.png)

3. **İçe aktar → Arşiv seçin → Arşiv anahtarı → Arşiv doğrulama**. Anahtarı arşivden ayrı tutun. Geçmişi temizlemeden önce arşivi doğrulayın.

4. **Dışa Aktar**. Sadece kendi arşivinizi içe aktarın. Projeler değişmez.

   ![3–4 · İçe aktar → Arşiv seçin → Arşiv anahtarı → Arşiv doğrulama](../media/tr/import.png)

**Tümünü temizle**. Temizlik, sabitlenmiş noktaları ve bağlı disklerdeki ilişkili sürümleri de siler.

![Tümünü temizle](../media/tr/clear.png)

<a id="g-rules"></a>

## Aracı güvenlik duvarı

Gerçek bir hizmete ne kadar süreyle izin vereceğinize karar vermeden önce örnek bir alan adıyla deneyin.

1. **Güvenlik → Aracı güvenlik duvarı → Akıllı koruma**. Yalnızca desteklenen araç çağrıları ve yönetilen tünel korunur.

   ![1 · Aracı güvenlik duvarı](../media/tr/firewall.png)

2. **Risk listesi → Sor**. `orbit.example` adresini ekleyin. Kural `data.orbit.example` için de geçerlidir.

   ![2 · Risk listesi → Sor](../media/tr/threats.png)

3. **Bir kez izin ver / Geçerli oturum**. Tek çağrı veya bağlantı için ya da tur veya korumalı çalıştırma bitene kadar geçerlidir.

   ![3 · Bir kez izin ver / Geçerli oturum](../media/tr/prompt.png)

4. **İstisnalar → İptal**. Açık engelleme kuralları önceliklidir.

   ![4 · İstisnalar → İptal](../media/tr/access.png)

**Kural ekle → Hedef → Port → Süre** · 1 saat / 24 saat

![Kural ekle → Hedef → Port → Süre](../media/tr/firewall.png)

**Risk listesi → Dosya** · İçe aktar / Kişisel liste dışa aktar / Tam listeyi dışa aktar

**HaGeZi TIF Mini** · İndirme → Uygula → Her 8 saatte bir güncelle

![HaGeZi TIF Mini](../media/tr/threats.png)

**HTTPS yönet → Bağlantıyı kapat**. Korumalı komut için kimlik doğrulamalı CONNECT vekil sunucusunu destekleyen bir istemci kullanın. Bu, bir aktarımı kesebilir. Agent tekrar bağlanabilir

![HTTPS yönet → Bağlantıyı kapat](../media/tr/connection.png)

**Aracı engelleme listesi → Klasörü engelle**. Klasör ve içeriği bir sonraki korumalı çalıştırmadan itibaren engellenir. Korunmuş başlatmalar için tüm agentlere uygulanır. Diğer uygulamaların izinleri değişmez.

![Aracı engelleme listesi → Klasörü engelle](../media/tr/blocks.png)

<a id="firewall"></a>

## Hangi isteklerin devam edebileceğini belirle

![Bir sanal alt alan isteği ana alanla eşleşir](../media/tr/prompt.png)

**Güvenlik → Agent Firewall** bölümünde **Zeka Koruma** seçin. **Güvenlik → Risk List** bölümünde **Sor** seçin. [hedef listesi](../media/tr/threats.png)’yi açın, `orbit.example`’i ekleyin ve desteklenen araç çağrıları için komut politikasını seçin. Bu örnekte `data.orbit.example` kurallarına uyan bir girişdir. Bu oturum için çağırma bloklanacak ya da izin verilecek, ya da bir kaydedilmiş kurallar üzerinden yapılacaktır. Gerekirse, artık gereksiz olduğunda geçici izin kaldırılacaktır.

![Aracı güvenlik duvarı](../media/tr/firewall.png) ![Risk listesi → Sor](../media/tr/threats.png)

- **İzleme** kullanarak maçları gözlemleyin, **İlk olarak Sorun** ile bilinmeyen hedeflere bakın ve **Kilitleme** ile kapsamlı istekleri açık izinlere sınırlayın. Kuralı, istenen ana bilgisayar, port, agent ve süre için kapsamaya uygulayın. **Dosya** kullanarak listeyi içeri aktarın veya dışarı aktarın. Bir URL, sadece ana bilgisayarını katkıda bulunur. Otomatik yenileme etkinleştirilmeden önce, seçili HaGeZi listesini inceleyin.
- Bir uyumlu korumalı komut için **HTTPS Yönet**'i etkinleştirin. Müşteri, bir CONNECT proxy'siyle kimlik doğrulaması gerektirir. [Bağlantıyı kapat](../media/tr/connection.png), yönetilen akışın sonunu belirler. Bir bloklama kuralları ekleyerek yeni bir korunmuş bağlantı engellenmeli. Resim, bir simülasyon akışını göstermektedir.
- [Dosya ve klasör kurallarını](../media/tr/access.png) ayrıca inceleyin. Aracıyı çalıştırmadan önce [etkin koruma modunu](../media/tr/firewall.png) kontrol edin.

![HTTPS yönet → Bağlantıyı kapat](../media/tr/connection.png) ![İstisnalar → İptal](../media/tr/access.png)

**Bu sürümde sistem genelinde çalışan bir ağ filtresi yoktur.** Kurallar, desteklenen istemci kancalarını ve yönetilen tüneli kapsar. Diğer trafik geçebilir. Kurumsal güvenlik araçlarını, VPN bağlantılarını ve aygıt yönetimini etkin bırakın.

<a id="g-skills"></a>

## Beceriler

Tanımadığınız bir betik çalışırsa olaydaki beceri yolunu yüklü kopyalarla karşılaştırın.

![Beceriler](../media/tr/groups.png)

1. **⇧⌘K → Beceriler → Kütüphane** · Beğenileri arama

   ![1 · ⇧⌘K → Beceriler → Kütüphane](../media/tr/library.png)

2. **Güvenlik → Beceriler → Şimdi denetle**. Guard, talimatları ve betikleri yerel olarak kontrol ederek çalıştırılmadan inceler. İlgili bağlamda uyarıları inceleyin. Eşleşen bir sonuç olmaması, güvenliği garantileyemez.

3. **Başlangıçta tarama**. Bir uyarıyı genişletin. Satırı bağlamı içinde okuyup atlanan dosyaları kontrol edin.

   ![2–3 · Beceriler](../media/tr/skills.png)

4. **Kütüphane → Geri dönüşüm kutusuna taşı**. Becerinin kullanımının bitmesini bekleyin. Kaldırma tüm klasörü ve onu paylaşan ajanları etkiler. Gerekirse klasörü Çöp Sepeti’nden geri yükleyin.

   ![4 · ⇧⌘K → Beceriler → Kütüphane](../media/tr/library.png)

**Güvenlik → Etkinlik** · İndirme, bir yorumlayıcıya yönlendirildi / Başlangıç veya hook değişiklikleri / Risk listesindeki adres

![Güvenlik → Etkinlik](../media/tr/suspicious.png)

<a id="g-reports"></a>

## İstatistikler

Kullanım aniden artarsa aynı günü önbellekteki girdiler dahil ve hariç olacak şekilde karşılaştırın.

1. **⇧⌘U → Agent ve modeller → Cache dışlanıyor**. Belirli token sayıları olmayan kaynaklar için tarih çubuğunda oturumları seçin.

2. **Faaliyet takvimi → Gündelik / Haftalık / Toplam** · Sıralama göster

3. **Veri kaynakları ve kesinlikler**. Kotalar seçili dönemden bağımsızdır.

   ![1–3 · İstatistikler](../media/tr/statistics.png)

4. **Rapor → İçerik hakkında rapor → Grafikleri göster → PDF / TXT**

   ![4 · İstatistikler · PDF](../media/tr/summary.png)

**Genel bakış → Rapor → Tam Rapor**. Gerekli bölümleri veya tam raporu seçin. Paylaşmadan önce önizlemeyi inceleyin.

![İstatistikler · TXT](../media/tr/text.png)

<a id="g-isolation"></a>

## İzole

64 GiB sanal disk ve çalışma kopyası için yer ayırın. Gizli veri içermeyen bir test projesi kullanın.

1. **İzole → IPSW'den oluştur → Boş Klasör → Temel Sistem Ayarla**. Araçlarınızı kurup konuk sistemi kapatın.

2. **Proje seçin → Ayrı bir kopya çalıştır**. `Input` içindeki gizli dosyaları kontrol edin. Ajanı konuk sistemde çalıştırın. Sonuçları `Export/Project` veya `Export/Other` altına kaydedip konuk sistemi kapatın.

   ![1–2 · İzole → IPSW'den oluştur → Boş Klasör → Temel Sistem Ayarla](../media/tr/isolation.png)

3. **Seçimi incele → Yalnızca proje dosyaları**. Onaylamadan önce göreli yolları ve içe aktarma planını kontrol edin.

4. **Tüm değişiklikler → Diğer sonuçlar için hedef seçin**. Ek sonuçlar için ayrı bir klasör seçin.

   ![3–4 · Seçimi incele → Yalnızca proje dosyaları](../media/tr/guest-import.png)

<a id="g-recovery"></a>

## Durum denetimi

Ajan görünmesine rağmen kullanılabilir bir anlık görüntü yoksa sonraki istekten önce korumayı kontrol edin.

1. **Ayarlar → Durum denetimi → Güven Puanı · 24 saat**. Tam anlık görüntüsü olan kayıtların tamamlanmış otomatik kayıtlara oranıdır.

2. **Kurtarma testi**. Test geçici bir proje kullanır. Başarılı bir test önceki anlık görüntüleri doğrulamaz.

3. **Tarih ve Anahtar Dizisi**. Anahtar ve günlük erişimine bakılıyor

   ![1–3 · Durum denetimi](../media/tr/health.png)

4. **Diagnozları dışa aktarılıyor**. Sadece sonuçlar ve sayılar. Yol, dosya içeriği veya anahtarlar içermez.

   ![4 · JSON · Durum denetimi](../media/tr/diagnostics.png)

**Ayarlar → Durum denetimi → Görüntü dışa aktar / Görüntüyü içe aktar**

<a id="connected"></a>

## Veil ile eşleştirin

Veil'de bir maskelenmiş kopya oluştur, Guard koruma özelliğini etkinleştir ve Agent Pulse'da oturumunu doğrula. [İşlemi incele](../media/tr/handoff.png) ile bildirilen komutları, orijinala erişme girişimlerini ve reddeleri kontrol et. Ayrı bir Codex örneği üç komut, bir orijinala erişme girişimi ve bir redden kaydetti. Erişim sayısı, istemci tarafından bildirilen yollarla değişir. Veil'de geri yüklenen isimleri incele ve öneriyi ayrı bir yerde kaydet. Kendi repo'nunda neyi kabul edeceğinizi kararlaştır.

![AI Integrity Guard · Agent Pulse](../media/tr/handoff.png)

<a id="recovery"></a>

## Bir geri alma yolu tutun

Uzun bir görevden önce **Geri yükleme noktaları** bölümünde klasörün durumunu kaydedin. **Ayarlar → Depolama** bölümünde saklama süresini ve boş alanı kontrol edin veya harici disk seçin. Zamanlanmış anlık görüntüler için Guard çalışıyor olmalıdır. Time Machine yedeği ayrı bir kurtarma seçeneğidir.

![Geri yükleme noktaları](../media/tr/point.png) ![Ayarlar → Depolama → Veri yönet](../media/tr/storage.png)

**Veri Yönet...** seçeneği ile şifreli tarihleri dışa aktarabilirsiniz. Anahtarları ayrı bir yere saklayıp arşivin doğrulamasını yapın, sonra hiçbir şeyi silmeden önce bu işlemi yapın. Güvenilir arşivlerin sadece onları içeren bölümleri seçerek rapor oluşturun, tarihleri dışa aktarmadan önce.

![Guard tarihçesi](../media/tr/archive.png) ![Veri Yönet...](../media/tr/export.png)

<a id="shortcuts"></a>

## Kestirmeler ve tercihler

Bu kestirmeleri uygulamada kullanın. Önce açık iletişim kutularını kapatın. Arama geçerli listeyi kapsar.

- `⌘,` · Ayarlar
- `⌘1` · Genel bakış
- `⌘2` · Oturum geçmişi
- `⌘N` · Korumalı çalıştırma
- `⇧⌘S` · Geri yükleme noktası oluştur
- `⌥⌘G` · Koruma merkezi
- `⌥⌘L` · Agent Genel Görünümünü Yeni Bir Pencere Aç
- `⇧⌘L` · Agent Haritası
- `⇧⌘A` · Etkinlik akışı
- `⇧⌘U` · İstatistikler
- `⇧⌘K` · Beceriler

![Kestirmeler ve tercihler](../media/tr/views.png)

### Ayarlar → Görünüm

Sistem · Açık · Koyu · MIL

![Ayarlar → Görünüm](../media/tr/appearance.png)

### AI Integrity Guard → Güncelleme aranıyor…

Güncellemeden önce görevleri bitirin ve çalışmanızı kaydedin. Uygulamayı Uygulamalar klasöründen tekrar açıp sürümü kontrol edin.

![AI Integrity Guard → Güncelleme aranıyor…](../media/tr/updates.png)

### AI Integrity Guard → Geri bildirim gönder…

Sürümü, adımları ve beklenen sonucu yazın. Göndermeden önce özel yolları, anahtarları ve proje metnini kaldırın.

![AI Integrity Guard → Geri bildirim gönder…](../media/tr/feedback.png)

<a id="accessibility"></a>

## Erişilebilirlik

**Ayarlar → Görünüm → Erişilebilirlik** · Renk görme profili veya tek renkli mod seçin. Şekilleri açın ve kontrastı artırın. Her uygulamanın ayarları ayrıdır.

![Erişilebilirlik](../media/tr/appearance.png)

**Renk paleti**

- Protanopi · kırmızı

- Döteranopi · yeşil

- Tritanopi · mavi

- Tek renkli

- Şekil ve desen kullan

- Kontrastı artır

<a id="terminal"></a>

## Terminal ve MCP

Çalışan kanalı sahip olan yürütülebilir dosyayı kullanın. Bu komutlar kaydı, depolama ve geri kazanma işlemlerini kontrol eder.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

![CLI · --help](../media/cli.png)

**Ayarlar → Durum denetimi → MCP'yi kur** bölümünü aç, istemciyi seç ve ayarları kontrol et. İstemciyi yeniden başlatıp `guard_status` çağrısını yap. `guard_preflight` için **Onayla birlikte korunmuş görevler** seçeneğini etkinleştirip istemciyi yeniden başlat. Korumalı başlatma için tam anlık görüntü ve 90 saniye içinde onayın gerekir. Rapor önizlemesinden PDF veya TXT olarak dışa aktarabilirsin.

![Durum denetimi](../media/tr/health.png) ![AI Integrity Guard · MCP](../media/tr/mcp.png)

<a id="cli-reference"></a>

## CLI başvuru kılavuzu

Örnekleri Terminal’de çalıştırın. Büyük harfli yer tutucuları kendi değerlerinizle değiştirin. Boşluk içeren yolları tırnak içine alın.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --version
"$guard" --help
"$guard" --activity "Claude Code"
"$guard" --usage
```

![CLI · --help](../media/cli.png)

| Komut | Sonuç |
| --- | --- |
| `--version` · `--help` | Yüklü sürümü ve kabul edilen bağımsız değişkenleri denetleyin. |
| `--status` | Kanal, kancalar ve disk alanı. `mismatch` görünürse çalışan kopyayı kullanın. |
| `--health-json` | Etkin kayıtlar ve anlık görüntü kapsamı. Günlük için Anahtar Zinciri erişimi gerekebilir. |
| `--activity [AGENT]` | Son 24 saat içinde başlayan ve tamamlanan otomatik kayıtlar. Bayt değerleri yoksa ölçüm yapılmamıştır. |
| `--usage` | Bugünkü token sayısı, etkin oturumlar ve önbellekteki kotalar. |
| `--recovery-test` | Geçici dosyalarla kurtarmayı sınayın. |
| `--report pdf NEW_FILE` · `--report txt NEW_FILE` | Özeti yeni bir dosyaya kaydedin. |
| `--mcp-config [--with-journal] [--workflow]` | İstemci yapılandırmasını gösterin. Değişiklikten sonra istemciyi yeniden başlatın. |
| `--mcp [--with-journal] [--workflow]` | Standart giriş ve çıkışı kullanan yerel sunucu. Elle başlatılan denemeyi Control-D ile bitirin. |

**AGENT** · Codex, Antigravity, Gemini CLI, Claude Code, Kiro, Ollama, OpenCode, Cursor, GitHub Copilot, LM Studio, Windsurf, Aider, Cline, Continue.

İki çalıştırmada değiştirilen aynı dosya iki kez sayılır. Başlangıç anlık görüntüsü olmadığında bazı değişiklikler sayılmayabilir. Sıfır değerini yorumlamadan önce kapsamı kontrol edin.

### --mcp-monitor

`--mcp-monitor NAME -- /absolute/server [ARGS...]`

Güvenilir bir yerel sunucuyu izlemek için eski yapılandırmayı saklayın. Yalnızca komutu ve bağımsız değişkenleri değiştirin, istemciyi yeniden başlatın ve Agent Pulse’u kontrol edin. Bağlantıyı kesmek için özgün kaydı geri yükleyin.

```json
{
  "command": "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp",
  "args": ["--mcp-monitor", "catalog", "--", "/absolute/path/to/catalog", "--stdio"]
}
```

İstemciler sonuçları iletebilir. Bağımsız değişkenlere gizli bilgi eklemeyin.

<a id="mcp-tools"></a>

## MCP araçları

İstemci yapılandırmasını gösterin. Değişiklikten sonra istemciyi yeniden başlatın.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --mcp-config
```

![AI Integrity Guard · MCP](../media/tr/mcp.png)

### Codex · TOML

```toml
[mcp_servers.guard]
command = "/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
args = ["--mcp"]
```

| Erişim | Sonuç |
| --- | --- |
| `guard_status` | Kanal, kancalar ve disk alanı. `mismatch` görünürse çalışan kopyayı kullanın. |

### --with-journal

```toml
args = ["--mcp", "--with-journal"]
```

| MCP | Sonuç |
| --- | --- |
| `guard_coverage` | Etkin kayıtlar ve anlık görüntü kapsamı. Günlük için Anahtar Zinciri erişimi gerekebilir. |
| `guard_activity {"agent":"Codex"}` | Son 24 saat içinde başlayan ve tamamlanan otomatik kayıtlar. Bayt değerleri yoksa ölçüm yapılmamıştır. |
| `guard_usage` | Bugünkü token sayısı, etkin oturumlar ve önbellekteki kotalar. |
| `guard_report {"format":"txt"}` · `guard_report {"format":"pdf"}` | Metin veya base64 biçiminde PDF. |

![İstatistikler · TXT](../media/tr/text.png)

### --workflow

```toml
args = ["--mcp", "--workflow"]
```

| MCP | Sonuç |
| --- | --- |
| `guard_preflight` | Düzenlemeden önce hazır olma durumunu kontrol edin. |
| `guard_start` | Klasörü seçip onaylayın. `"snapshot": "complete"` yanıtını bekleyin. |
| `guard_finish` | Aynı sunucuda bitirin ve değişiklikleri Guard’da inceleyin. Geri alma işlemi yapılmaz. |

![Oturum geçmişi](../media/tr/session.png)

`"ready": false` görünürse yeniden denemeden önce imzalı Guard uygulamasını, depolama alanını ve etkin kayıtları kontrol edin. Bağlantı koptuktan sonra Guard’da ilk anlık görüntüyü denetleyin. Veil görevleri için yalnızca `veil_start` yeterlidir.

İstemciler sonuçları iletebilir. Bağımsız değişkenlere gizli bilgi eklemeyin.

Bu ayarlar yalnızca bu sunucu için geçerlidir. İstemcinin diğer dosya ve kabuk izinlerini ayrıca kontrol edin.

### Bir araç eksikse

İkinci bir sunucu eklemeden mevcut kayıttaki bağımsız değişkenleri değiştirin. İstemciyi yeniden başlatın ve araçları listeleyin. Güncellemeden sonra çalıştırılabilir dosyanın yolunu kontrol edin. Bağlantıyı kesmek için kaydı kaldırın ve istemciyi yeniden başlatın.

<a id="offline"></a>

## Çevrimdışı modu

**Ayarlar → Gizlilik** bölümüne tıklayarak, uygulamanın bağlanma sırasında ne tür verilerin kalıcı olarak saklandığını, nasıl ve nerede bağlantı kurulduğunu ve kurulu sürümü nasıl kontrol edileceğini görebilirsiniz. **Çevrimdışı modu** etkinleştirerek, güncelleme kontrolü, indirme, uzak bütünlük kontrolü ve geri bildirim işlemleri durdurulur. Yine de yerel imza doğrulaması yapılabilir. Guard, tehdit listelerinin yeniden yüklenmesi, IP adreslerinin kontrol edilmesi ve yönetilen tunnel aracılığıyla yeni bağlantılar durdurulur.

![Çevrimdışı modu](../media/tr/privacy.png)

Her uygulamada ayrı ayrı etkinleştirin. Diğer agent'ler, tarayıcılar veya sistem hizmetleri arasında izole edilmez. Güncelleme almayı durdurmak için devre dışı bırakın.

<a id="cancel"></a>

## Çalışan bir görevi kontrol edin

- Etkinlik ve geri alma hazırlığı, mevcut adım ve geçiş süresini gösterir. Geri alma başlamadan önce iptal ya da Esc tuşuna basılmalıdır. Guard, bir günlük kaydı veya bir dosya geri yüklemesi başladığında bunu tamamlar.
- Bir korunmuş CLI veya MCP başlatması, tam bir temel ve 90 saniye içinde yerel bir karar gerektirir. Bağlı olmayan bir çağrı, beklenen isteği kaybeder.
- Bir Time Machine bekleme işlemi iptal edildiğinde kontrol, Guard'a döner. Yedekleme macOS'ta devam edebilir. Diğer agent'lerin kayıtları korunur.

![Çalışan bir görevi kontrol edin](../media/tr/cancel.png)

Çıkmadan önce etkin görevleri inceleyin. Korumayı sürdürmek için Guard’ı elle açın. Günlük özetlerini istemeden önce ana pencerede Anahtar Zinciri erişimine izin verin.

<a id="release"></a>

## Sürüm notları

[Sürüm notları · v0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1)

[Otomatik aracı koruması](#g-connect) · Bağlı ajanlar için varsayılan olarak açıktır. İşareti kaldırmak otomatik kaydı ve adres kontrollerini duraklatır. Yeniden bağlanınca seçiminiz korunur.

![Otomatik aracı koruması](../media/tr/protection.png)

[Yeniden oynat](#replay) · Tüm grupları karşılaştırın veya süreçleri uygulamaya göre gruplandırın. İki PID tek sohbete ait olabilir.

![Yeniden oynat](../media/tr/replay.png)

[Erişilebilirlik](#accessibility) · Renk görme profili veya tek renkli mod seçin. Şekilleri açın ve kontrastı artırın. Her uygulamanın ayarları ayrıdır.

![Erişilebilirlik](../media/tr/appearance.png)

### Yükle


Apple silikonu destekleyen Geliştirici Kimliği DMG'si ile macOS 14 veya sonraki sürümlerde çalıştırın. Kayıtları önce tamamlayın. Uygulama 0.24.2.1 sürümüne sahiptir. İndirme, otomatik güncellemeler için dört bileşenli sürüm 0.24.2.1'i kullanır. İndirme klasöründe görüntüyü, yanındaki kontrol dosyasıyla doğrulayın.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Yükleme sonrası boş alan ve snapshot kapsamını kontrol edin. Bir aktivite log'u yalnızca bir dosyayı geri yükleyemez.

![AI Integrity Guard → Güncelleme aranıyor…](../media/tr/updates.png)
