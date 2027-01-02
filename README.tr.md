# AI Integrity Guard

[![Sürüm 0.25.1](badges/tr/release.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Testler 457/457](badges/tr/total.svg)](#güvenlik-ve-şeffaflık) [![Ayrı testler 5/5](badges/tr/separate.svg)](#güvenlik-ve-şeffaflık) [![Güvenlik ve gizlilik 8/8](badges/tr/checks.svg)](#güvenlik-ve-şeffaflık) [![macOS Onaylandı](badges/tr/apple.svg)](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) [![Raporlar İmzalı](badges/tr/reports.svg)](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip)

[Geliştirici denetimleri ve sürüm geçmişi](#güvenlik-ve-şeffaflık)

[English](README.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [Português do Brasil](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [한국어](README.ko.md) · [Italiano](README.it.md) · [Polski](README.pl.md) · [繁體中文](README.zh-Hant.md) · **Türkçe** · [العربية](README.ar.md) · [Nederlands](README.nl.md)

**[Kullanım kılavuzu](https://suteki.github.io/ai-integrity-guard/0.25.1/tr/)** · [Mac için indir](https://github.com/Suteki/ai-integrity-guard/releases) · [Sürüm notları · 0.25.1](NOTES.tr.md)

**AI Integrity Guard**, yapay zekâ destekli kodlama ajanlarının yaptıklarını izlemenizi ve dosyalardaki istenmeyen değişiklikleri geri almanızı sağlayan bir macOS uygulamasıdır.

Guard, bir agent çalışmadan önce proje üzerine yerel bir snapshot alabilir. Agent çalışırken, hangi dosyaları değiştirip, hangi araçları çalıştırdığını ve nerede bağlanıldığını görebilirsiniz. Bir veya daha fazla oturumdan farkları inceleyin ve sadece seçtiğiniz dosyaları geri yükleyin.

Guard kendi başına çalışır. Kodunuzun bir maskeli örneğini izlemek için [Veil](https://github.com/Suteki/veil) ile birlikte kullanın.

[GateCheck](https://github.com/Suteki/gatecheck) macOS güvenlik ayarlarını, DNS’i ve Git depolarını değişiklik yapmadan denetler.

[İlk açılış](#yükle-ve-kapsamı-kontrol-et) · [Kullanım örnekleri](#kod-ajanlarıyla-çalışma) · [Moonpost denemesi](#yolunu-koru-yakıt-değişikliğini-geri-al) · [Veil + Guard](#veil-ile-eşleştirin) · [CLI / MCP](#terminal-ve-mcp)

![Kiro ve beş işçiden iki seçilen dosya ve bir geri alma kaydına kadar](media/tr/moonpost.gif)

*Moonpost, uçuş MP-07. Gerçek Guard ekranları, sanal agent ve trafiğe sahiptir. Demo, diske beş dosyayı değiştirir ve iki dosyayı geri alır. CPU, kota ve token değerleri örneklerdir.*

Oturum ve kart kimlikleri dahil tüm Moonpost verileri kurgusaldır.

## Yükle ve kapsamı kontrol et

Dil değiştirme için **Ayarlar**'ı açın ve sağ üstteki Dünya simgesi menüsünü kullanın.

1. macOS 14 veya sonraki sürümlerde Apple silikon cihazlarında, imzalı ve onaylı DMG dosyasını açın. Uygulamalar bölümüne **AI Integrity Guard**'u sürükleyip orada başlatın. Aynı anda bir örneğini aktif tutun. Uygulamayı yeniden yüklemekten önce kayıtları tamamlayın.
2. **Ayarlar → Koruma** bölümünde istemcinizi bağlayın. Codex Desktop ve CLI, Antigravity, Gemini CLI ve Claude Code kanca olayları gönderebilir. İstenirse istemcide güveni onaylayın ve yeni bir oturum başlatın. Başka bir araç için **Korumalı çalıştırma** seçeneğini ve çalıştırılacak komutu seçin.
3. **Sağlık Kontrolü**'nü açın ve **Yeniden Kurulum Testi**'ni kullanılamayan dosyalar üzerinde çalıştırın. Geri alım yapmadan önce proje klasörünü, depolama rezervini ve alım durumunu kontrol edin. Sadece bir bağlantılı hook'un var olması, bir kesit dosyasının mevcut olduğunu göstermez.

[Aracı bağlantıları](media/tr/protection.png) · [Oturum geçmişi](media/tr/history.png) · [Canlı etkinlik](media/tr/activity.png)

**Ayarlar → Koruma → Otomatik aracı koruması**

Yeni kurulumda bu kutu işaretlidir. Her istemciyi ayrı bağlayın. Bu istemcilerin otomatik anlık görüntülerini ve adres denetimlerini duraklatmak için işareti kaldırın. Guard etkin kayıtları bitirmeden önce onay ister. Pencereyi kapatırken korumayı sürdürmek için **Arka planda tut** seçeneğini seçin. Guard’dan çıktıysanız otomatik başlatmayı yeniden etkinleştirmek için uygulamayı elle açın.

![Yükle ve kapsamı kontrol et](media/tr/protection.png)

[Otomatik aracı koruması](media/tr/integrations.png) · [İzleme](media/tr/monitoring.png)

## Kod ajanlarıyla çalışma

**Haritada Codex görünüyor. Sonraki değişikliği geri alabilir miyim?** [Ajan bağlantısını](media/tr/protection.png) kontrol et ve proje klasöründe yeni bir sohbet aç. O klasörün anlık görüntüsünün hazır olmasını bekle. Yer yoksa görevi ertele. Sonradan yer açmak eski dosyaları geri getirmez.

**Aynı projeyi iki ajan ve ben düzenledik.** [Oturum geçmişinde](media/tr/history.png) iki çalıştırmayı da seç. Kendi değişikliğini korumak için `config.json` dosyasını seçme. Geri alma önizlemesinde yalnızca oluşturulan dosyaların bulunduğunu doğrula.

**Yeni bir beceri tanımadığım bir alan adına erişmek istiyor.** Guard izin isterse bekleyen isteği reddet. [Becerinin kaynağına ve onu kimin çağırdığına](media/tr/skills.png) bak. Alan adını beklediğin hizmetle karşılaştır. Paylaşılan IP adresi tek başına isteği kimin gönderdiğini göstermez.

**Gece token kullanımı arttı.** [İstatistiklerde](media/tr/statistics.png) günü seçip ajanları ve modelleri karşılaştır. Artış önbellekteki girdilerden kaynaklanıyorsa sağlayıcının faturasındaki gerçek tutarı kontrol et.

![Etkinlik akışı](media/tr/suspicious.png)

## Güvenlik ve şeffaflık

**0.25.1 · 2027-01-02** · 457 testin tümü geçti. İlk çalıştırmada atlanan 5 test de ayrı olarak çalıştırıldı ve geçti. Aşağıdaki tabloda imzalı raporlardaki ilk sonuçlar yer alıyor.

Geliştirici bu yükleyicinin test sayılarını, yük testlerini, güvenlik ve gizlilik kontrollerini özetleyen raporu imzalar. Atlanan testler ayrı sayılır.

Geliştirici denetimleri yalnızca belirtilen derlemeleri ve senaryoları kapsar. Şifreli trafiğin içeriği incelenmemiştir. Diğer iş akışlarında veri aktarımı olasılığı göz ardı edilemez. Sonuçlar bağımsız bir sertifika niteliği taşımaz.

| Sürüm | Derleme | Testler · başarılı | Atlanan | Güvenlik ve gizlilik | Raporlar |
|---|---:|---:|---:|---:|---|
| [0.25.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.1.0) | 115 | 452 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.1.0/guard-privacy-0.25.1.zip) |
| [0.25.0](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.25.0.0) | 114 | 451 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.25.0.0/guard-privacy-0.25.0.zip) |
| [0.24.2.1](https://github.com/Suteki/ai-integrity-guard/releases/tag/v0.24.2.1) | 102 | 393 | 5 | 8/8 | [ZIP](https://github.com/Suteki/ai-integrity-guard/releases/download/v0.24.2.1/guard-privacy-0.24.2.1.zip) |

### Çevrimdışı modu

**Ayarlar → Gizlilik** bölümüne tıklayarak, uygulamanın bağlanma sırasında ne tür verilerin kalıcı olarak saklandığını, nasıl ve nerede bağlantı kurulduğunu ve kurulu sürümü nasıl kontrol edileceğini görebilirsiniz. **Çevrimdışı modu** etkinleştirerek, güncelleme kontrolü, indirme, uzak bütünlük kontrolü ve geri bildirim işlemleri durdurulur. Yine de yerel imza doğrulaması yapılabilir. Guard, tehdit listelerinin yeniden yüklenmesi, IP adreslerinin kontrol edilmesi ve yönetilen tunnel aracılığıyla yeni bağlantılar durdurulur.

Her uygulamada ayrı ayrı etkinleştirin. Diğer agent'ler, tarayıcılar veya sistem hizmetleri arasında izole edilmez. Güncelleme almayı durdurmak için devre dışı bırakın.

![Çevrimdışı modu](media/tr/privacy.png)

### Yükleme dosyasını doğrulayın

Aynı sürüme ait DMG ve `guard-privacy-0.25.1.zip` dosyalarını indirin. ZIP dosyasını boş bir klasöre çıkarın ve DMG dosyasını bu klasöre koyun. Açık anahtarın parmak izini başka bir güvenilir kanaldan doğrulayın. Terminal’de bu klasöre geçip komutları çalıştırın. Herhangi bir kontrol başarısız olursa durun.

```sh
printf '%s  public.pem\n' 70f05bfb3cfa498c35670783a370cc116f269df56aa7a1775878a423a0be71a5 | shasum -a 256 -c - &&
openssl dgst -sha256 -verify public.pem -signature SHA256SUMS.sig SHA256SUMS &&
shasum -a 256 -c SHA256SUMS
```

[Erişilebilirlik](media/tr/appearance.png)

## Yolunu koru, yakıt değişikliğini geri al

Moonpost örneğinde, bir agent, bir teslimat rotasını iyileştirirken aynı zamanda yakıt rezervini azaltır ve arka planda bir debug dosyası bırakır. Yeni rotayı koruyun ve iki istenmeyen değişimi geri alın.

[Moonpost'ı indir](examples/moonpost-guard.zip) ve yeni bir klasörde çıkar. Bir model hesabı olmadan bu alıştırmayı çalıştırabilirsiniz. İçerikli README, kopyalama komutunu açıklar.

1. **⌘N** tuşuna basıp sadece `Moonpost/Before` seçin, ardından **Özel komut** seçeneğini seçip aşağıdaki satırı girin.

```zsh
[[ $PWD == */Moonpost/Before ]] && /bin/cp ../After/{flight.json,debug.trace,route.json,map.svg,landing.test.ts} .
```

2. **Hazırla Çalıştır** seçin. Yol ve başlangıç snapshot'ı kontrol edildikten sonra **Çalıştır** seçin. [Oturum](media/tr/session.png)’u açın ve [dosya farkını](media/tr/files.png) inceleyin. 48 parsel ve üç durak var, ancak rezervde sadece 5% yakıt vardır.
3. Sadece `flight.json` ve `debug.trace`'i seçin. **Önizleme Geri Al… → Güvenli**'yi seçin. Bir değiştirme ve bir silme beklenir. Diğer yollar görünüyorsa iptal edin.
4. **Geri Al · 2** seçin. [Geriyi alma kaydı](media/tr/result.png)’nı kontrol edin. Reserv, 20%’e döndü. İz, kayboldu. Yol, harita ve test hâlâ var.

![Bir değiştirme ve bir silme işlemi içeren güvenli önizleme](media/tr/rollback.png)

Bir live batch'ı da [Agent Pulse'da](media/tr/batch.png) inceleyebilirsiniz. Birden fazla çalışmayı seçmek için **Session History**'de onları seçip birleştirilmiş önizleme ile inceleyin. Güvenli mod, çakışmaları, boşlukları ve belirsiz sahiplikleri atlar. Farklı bir politika seçmeden önce, ayni anda yapılan düzenlemeleri kontrol edin. Birden fazla agent arasında uzanan çalışmayı başlatmadan önce, bir restore point oluşturun.

[Korumalı çalıştırma](media/tr/launch.png)

## İşleri takip edin

![Kiro, RTK, bir anonimizator ve beş işçi dalı Agent Pulse'da](media/tr/tree.png)

**Agent Pulse**’da bir düğümü, atasına, gözlenen aktiviteye, zaman ve mevcut dosya ya da ağ bilgilerine göre açın. Yeniden oynatma sırasında Kiro, RTK ve bir anonimizatöre üzerinden Codex, Antigravity, Claude Code ve iki yerel işleyici olan Qwen3 ve Qwen4’lere vekil eder. İndirilebilecek alıştırmada tek yerel komut kullanılır.

- İşlemi karşılaştırmak için [resource use](media/tr/resources.png)’u kullanın. Çalışmanın hangi zamanlarda çakıştığını görmek için Timeline’i, bağlantıları gruplamak için ise Destinations’ı kullanın. Kullanılmayan görünümü Ayarlar'da gizleyin.
- [İstatistikler](media/tr/statistics.png) bölümünde takvimi aracıya ve modele göre filtreleyin. Renk en çok kullanılan aracıyı, yoğunluk ise toplam etkinliği gösterir. Girdileri, önbellekteki belirteçleri, çıktıları ve bildirilen kotaları karşılaştırın. RTK tasarrufu yalnızca ölçüm varsa tahmin edilir. Boş değer Guard’ın ölçüm alamadığını gösterir.
- [flagged activity](media/tr/suspicious.png) ve [skills](media/tr/skills.png)’ı inceleyin. Bir indirme, doğrudan bir yorumlayıcıya gönderildiğinde incelemeye değerdir. Bir beceriyi kaldırmadan önce kaynak, dosyalar ve çağrıcıyı inceleyin. Sadece bir uyarı, niyeti doğrulayamaz.

Canlı ağaçta **Tüm gruplar** veya **Uygulamaya göre** seçeneğini seçin. ⌥⌘L tuşlarına basın, genel görünümü istediğiniz ekrana taşıyıp **Tam ekranda izle** seçeneğini seçin. Esc ile geri dönün.

Görünmeyen düzenlemeleri bulmak için metin karşılaştırmasında **Yalnızca değişiklikler** ve **Boşlukları göster** seçeneklerini açın. **Görünüm → Erişilebilirlik** altında renk görme profili seçin veya şekil ve desenleri etkinleştirin.

**Tüm gruplar** görünümünde **Sadece aktif** seçeneğini açarak etkin dalları ve üst düğümlerini görün. Pencereyi istediğiniz ekrana taşıyıp kartı tam ekran açın. Esc ile geri dönün. **Şeride küçült** ile izleme sürer. Küçültülen gruba tıklayın veya **Tümünü geri yükle** seçeneğini kullanın.

RTK veya bash kartında komut özetini ve varsa test adını okuyun. Üç nokta gizlenen bağımsız değişkenleri belirtir. Bağlantının PID ve protokolünü kontrol edin. Adres ve bağlantı noktası eşleşmesi veya eşzamanlı bir model isteği yalnızca aktarım nedeni hakkında ipucu verir. Ekranı paylaşmadan önce **Agent Pulse içinde görev ayrıntılarını göster** seçeneğini kapatın.

![Komut özeti](media/tr/command.png)

![Ağ bağlantısı](media/tr/destination.png)

### İki olay arasındaki değişikliği inceleme

**Agent Pulse → Harita → Yeniden oynat**

Bir ajan veya proje seçin. İmleci dosya değişikliğine sürükleyip aynı andaki ağ etkinliğini görmek için görünümü değiştirin. Olaya yer imi ekleyin. **Risklerde duraklat** oynatmayı duraklatır, kayıt devam eder.

**Karşılaştır → Anlık görüntüler**

A ve B noktalarını işaretlemek için Shift tuşuyla sürükleyin. Olayları karşılaştırın veya **Rapor** ile toplamları PDF ya da TXT olarak dışa aktarın. Ana pencerede eksiksiz oturumları seçip geri alma önizlemesini inceleyin. Anlık görüntüler oturumların tümünü kapsar. Olay filtreleri dosya seçimini daraltmaz.

Yer imlerinden A ve B’yi belirleyin. **Karşılaştır → Dosyalar** bölümünde anlık görüntü olmasa bile bir dosya olayına tıklayarak o ana gidin. Risk sayısı ve rapor seçilen aralığı izler. İçeriği karşılaştırmak için anlık görüntüler gerekir. Filtreler geri almayı görünür dosyalarla sınırlamaz.

![Yeniden oynat](media/tr/review.gif)

[Genel bakış](media/tr/replay.png) · [Yeniden oynat · Karşılaştır](media/tr/interval.png) · [Yeniden oynat · Dosyalar](media/tr/interval-files.png) · [Kestirmeler ve tercihler](media/tr/views.png)

## Hangi isteklerin devam edebileceğini belirle

![Bir sanal alt alan isteği ana alanla eşleşir](media/tr/prompt.png)

**Güvenlik → Agent Firewall** bölümünde **Zeka Koruma** seçin. **Güvenlik → Risk List** bölümünde **Sor** seçin. [hedef listesi](media/tr/threats.png)’yi açın, `orbit.example`’i ekleyin ve desteklenen araç çağrıları için komut politikasını seçin. Bu örnekte `data.orbit.example` kurallarına uyan bir girişdir. Bu oturum için çağırma bloklanacak ya da izin verilecek, ya da bir kaydedilmiş kurallar üzerinden yapılacaktır. Gerekirse, artık gereksiz olduğunda geçici izin kaldırılacaktır.

- **İzleme** kullanarak maçları gözlemleyin, **İlk olarak Sorun** ile bilinmeyen hedeflere bakın ve **Kilitleme** ile kapsamlı istekleri açık izinlere sınırlayın. Kuralı, istenen ana bilgisayar, port, agent ve süre için kapsamaya uygulayın. **Dosya** kullanarak listeyi içeri aktarın veya dışarı aktarın. Bir URL, sadece ana bilgisayarını katkıda bulunur. Otomatik yenileme etkinleştirilmeden önce, seçili HaGeZi listesini inceleyin.
- Bir uyumlu korumalı komut için **HTTPS Yönet**'i etkinleştirin. Müşteri, bir CONNECT proxy'siyle kimlik doğrulaması gerektirir. [Bağlantıyı kapat](media/tr/connection.png), yönetilen akışın sonunu belirler. Bir bloklama kuralları ekleyerek yeni bir korunmuş bağlantı engellenmeli. Resim, bir simülasyon akışını göstermektedir.
- [Dosya ve klasör kurallarını](media/tr/access.png) ayrıca inceleyin. Aracıyı çalıştırmadan önce [etkin koruma modunu](media/tr/firewall.png) kontrol edin.

**Bu sürümde sistem genelinde çalışan bir ağ filtresi yoktur.** Kurallar, desteklenen istemci kancalarını ve yönetilen tüneli kapsar. Diğer trafik geçebilir. Kurumsal güvenlik araçlarını, VPN bağlantılarını ve aygıt yönetimini etkin bırakın.

## Veil ile eşleştirin

Veil → **Gizlilik denetimi → Proje istisnaları → .gitignore kurallarını uygula**

Kurallar alt klasörler ve Git’in izlediği dosyalar için de geçerlidir. Bu dosyaları da denetlemek için işareti kaldır.

Veil'de bir maskelenmiş kopya oluştur, Guard koruma özelliğini etkinleştir ve Agent Pulse'da oturumunu doğrula. [İşlemi incele](media/tr/handoff.png) ile bildirilen komutları, orijinala erişme girişimlerini ve reddeleri kontrol et. Ayrı bir Codex örneği üç komut, bir orijinala erişme girişimi ve bir redden kaydetti. Erişim sayısı, istemci tarafından bildirilen yollarla değişir. Veil'de geri yüklenen isimleri incele ve öneriyi ayrı bir yerde kaydet. Kendi repo'nunda neyi kabul edeceğinizi kararlaştır.

![Veil ile eşleştirin](media/tr/handoff.png)

## Terminal ve MCP

Çalışan kanalı sahip olan yürütülebilir dosyayı kullanın. Bu komutlar kaydı, depolama ve geri kazanma işlemlerini kontrol eder.

```sh
guard="/Applications/AI Integrity Guard.app/Contents/MacOS/GuardApp"
"$guard" --status
"$guard" --health-json
"$guard" --recovery-test
"$guard" --mcp-config
```

**Ayarlar → Durum denetimi → MCP'yi kur** bölümünü aç, istemciyi seç ve ayarları kontrol et. İstemciyi yeniden başlatıp `guard_status` çağrısını yap. `guard_preflight` için **Onayla birlikte korunmuş görevler** seçeneğini etkinleştirip istemciyi yeniden başlat. Korumalı başlatma için tam anlık görüntü ve 90 saniye içinde onayın gerekir. Rapor önizlemesinden PDF veya TXT olarak dışa aktarabilirsin.

![Durum denetimi](media/tr/health.png)

![GuardApp --help](media/cli.png)

`--workflow` · `guard_set_goal`

Her adımda aynı kartı güncelleyin. Kartın 24 karakterli kimliğini veya grupta yalnızca bir kez görünen bir türü belirtin. Sonra dönen kimliği kullanın. MCP sunucusu için `target` alanını boş bırakın. İsteğe bağlı `subject` en fazla 96 karakter ve 240 UTF-8 baytı alır. İstem, sır, yol ve kişisel veri eklemeyin. Etiket beş dakika sonra veya konu olmadan `clear` gönderildiğinde silinir.

![Aracı tarafından bildirilen hedef](media/tr/goal.png)

[İzole](media/tr/isolation.png)

## Bir geri alma yolu tutun

Uzun bir görevden önce **Geri yükleme noktaları** bölümünde klasörün durumunu kaydedin. **Ayarlar → Depolama** bölümünde saklama süresini ve boş alanı kontrol edin veya harici disk seçin. Zamanlanmış anlık görüntüler için Guard çalışıyor olmalıdır. Time Machine yedeği ayrı bir kurtarma seçeneğidir.

**Veri Yönet...** seçeneği ile şifreli tarihleri dışa aktarabilirsiniz. Anahtarları ayrı bir yere saklayıp arşivin doğrulamasını yapın, sonra hiçbir şeyi silmeden önce bu işlemi yapın. Güvenilir arşivlerin sadece onları içeren bölümleri seçerek rapor oluşturun, tarihleri dışa aktarmadan önce.

![Bir geri alma yolu tutun](media/tr/storage.png)

[Guard tarihçesi](media/tr/archive.png) · [Geri yükleme noktaları](media/tr/point.png)

## Yüksek güvenliğe sahip bir sistemde geri alma işlemi yapmadan önce dikkatli olunması gerekir

- **Snapshot hazır** olarak tam projeniz için onaylayın. Düşük boşluk, eksik izinler veya kullanılamayan klasörler sadece bir etkinlik kaydı bırakabilir. Bağımsız bir yedekleyin.
- Bir klasör örneği, görünmeyen dosyalar ve kimlik bilgilerini de içerebilir. Dışa aktarılan arşivleri koruyun. Paylaştanızdan önce raporları okuyun. Tarih kaydını silme, geri alma için gerekli sürümleri kaldırabilir.
- Aynı klasördeki başka bir işlemin yaptığı değişiklikler aynı farkta görülebilir. Geri alma, yüklenen verileri hatırlamaz, uzak API çağrılarını geri alır veya Mac'in tamamını geri yüklemeyi sağlar.
- Bir bağlantı, birçok istek taşımak üzere olabilir. Şifreli trafiğin, çocuk süreçlerin ve desteklenmeyen dış araçların sadece kısmını görebilmesi mümkündür. İlgili verilerin orijinal sistemle ulaşmaması gereken işlerde, bir ayrılan guest kullanın.

![Yüksek güvenliğe sahip bir sistemde geri alma işlemi yapmadan önce dikkatli olunması gerekir](media/tr/space.png)
