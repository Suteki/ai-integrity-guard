# AI Integrity Guard 0.25.0

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · **Türkçe** · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Kullanım kılavuzu](https://suteki.github.io/ai-integrity-guard/0.25.0/tr/)** · [README](README.tr.md)

AI Integrity Guard, yapay zekâ destekli kodlama ajanlarının yaptıklarını izlemenizi ve dosyalardaki istenmeyen değişiklikleri geri almanızı sağlayan bir macOS uygulamasıdır.

## 0.25.0 sürümündeki yenilikler

- **Ajanları ayarla** · Guard, değişiklik yapmadan önce mevcut yapılandırma dosyalarını yedekler. Güncellemeden sonra istemciyi yeniden başlat veya MCP bağlantısını yeniden kur.
- **İzlemeyi duraklat** → **İzlemeyi sürdür** · Duraklatmadan önce korunan görevleri tamamlayın. Aracılar izleme, yeni anlık görüntüler veya denetimler olmadan çalışmaya devam eder. Yeniden başlattığınızda izleme duraklatılmış olarak kalır.
- 443 numaralı bağlantı noktası genellikle HTTPS için kullanılır. Adres ve bağlantı noktası tek başına kesin amacı göstermez.
- **Tüm gruplar** görünümünde **Sadece aktif** seçeneğini açarak etkin dalları ve üst düğümlerini görün. Pencereyi istediğiniz ekrana taşıyıp kartı tam ekran açın. Esc ile geri dönün. **Şeride küçült** ile izleme sürer. Küçültülen gruba tıklayın veya **Tümünü geri yükle** seçeneğini kullanın.
- RTK veya bash kartında komut özetini ve varsa test adını okuyun. Üç nokta gizlenen bağımsız değişkenleri belirtir. Bağlantının PID ve protokolünü kontrol edin. Adres ve bağlantı noktası eşleşmesi veya eşzamanlı bir model isteği yalnızca aktarım nedeni hakkında ipucu verir. Ekranı paylaşmadan önce **Agent Pulse içinde görev ayrıntılarını göster** seçeneğini kapatın.
- Yer imlerinden A ve B’yi belirleyin. **Karşılaştır → Dosyalar** bölümünde anlık görüntü olmasa bile bir dosya olayına tıklayarak o ana gidin. Risk sayısı ve rapor seçilen aralığı izler. İçeriği karşılaştırmak için anlık görüntüler gerekir. Filtreler geri almayı görünür dosyalarla sınırlamaz.
- `guard_set_goal` · Her adımda aynı kartı güncelleyin. Kartın 24 karakterli kimliğini veya grupta yalnızca bir kez görünen bir türü belirtin. Sonra dönen kimliği kullanın. MCP sunucusu için `target` alanını boş bırakın. İsteğe bağlı `subject` en fazla 96 karakter ve 240 UTF-8 baytı alır. İstem, sır, yol ve kişisel veri eklemeyin. Etiket beş dakika sonra veya konu olmadan `clear` gönderildiğinde silinir.

## Güvenlik ve gizlilik denetimleri

**Testler** · 451 başarılı · 5 atlanan

**Güvenlik ve gizlilik** · 8/8 · `guard-privacy-0.25.0.zip`

## Bir oturumu takip et

- Codex, Antigravity, Gemini CLI veya Claude Code'ı bağla. Özel bir komut için Protected Run kullan.
- Agent Pulse'da süreçleri, araçları ve bağlantıları takip edin. Gözlemlenen becerileri ve şüpheli aktiviteleri inceleyin. Raporlanan token kullanımı ve RTK tahminlerini karşılaştırın.
- Destinasyon bloklanmadan veya desteklenen bir ağ bağlantısı çağrılmasından önce sorun. Kurallar, desteklenen hook'ları ve yönetilen HTTPS tünelini kapsar. Bu build, sistem ağ filtresi içermez.
- Bir veya daha fazla oturum üzerinde bir geri alma işlemi öngörülür, PDF veya TXT raporu dışa aktarılır veya Veil ile birlikte bir gizlenmiş kopya izlenir.

## Çalışan bir görevi kontrol edin

- Etkinlik ve geri alma hazırlığı, mevcut adım ve geçiş süresini gösterir. Geri alma başlamadan önce iptal ya da Esc tuşuna basılmalıdır. Guard, bir günlük kaydı veya bir dosya geri yüklemesi başladığında bunu tamamlar.
- Bir korunmuş CLI veya MCP başlatması, tam bir temel ve 90 saniye içinde yerel bir karar gerektirir. Bağlı olmayan bir çağrı, beklenen isteği kaybeder.
- Bir Time Machine bekleme işlemi iptal edildiğinde kontrol, Guard'a döner. Yedekleme macOS'ta devam edebilir. Diğer agent'lerin kayıtları korunur.

## Dene

[Moonpost](examples/moonpost-guard.zip) ile beş dosya değişikliğini izleyin ve yalnızca ikisini geri alın. Kılavuzda hedef kuralları, işaretlenen beceriler ve Veil ile oturum aktarımı da açıklanmaktadır.

## Diller

Arayüz, uyarılar, raporlar, rehberler ve Moonpost demonstrasyonları 15 dilde mevcuttur. Bu sayfanın üst kısmında bulunan bağlantıları kullanarak dili değiştirebilirsiniz.

## Yükle

Apple silikonu destekleyen Geliştirici Kimliği DMG'si ile macOS 14 veya sonraki sürümlerde çalıştırın. Kayıtları önce tamamlayın. Uygulama 0.25.0 sürümüne sahiptir. İndirme, otomatik güncellemeler için dört bileşenli sürüm 0.25.0.0'i kullanır. İndirme klasöründe görüntüyü, yanındaki kontrol dosyasıyla doğrulayın.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.25.0.0-arm64-DeveloperID.dmg.sha256
```

Yükleme sonrası boş alan ve snapshot kapsamını kontrol edin. Bir aktivite log'u yalnızca bir dosyayı geri yükleyemez.
