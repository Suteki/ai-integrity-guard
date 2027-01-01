# AI Integrity Guard 0.24.2.1

[English](NOTES.md) · [Українська](NOTES.uk.md) · [Deutsch](NOTES.de.md) · [Español](NOTES.es.md) · [Français](NOTES.fr.md) · [日本語](NOTES.ja.md) · [Português do Brasil](NOTES.pt-BR.md) · [简体中文](NOTES.zh-Hans.md) · [한국어](NOTES.ko.md) · [Italiano](NOTES.it.md) · [Polski](NOTES.pl.md) · [繁體中文](NOTES.zh-Hant.md) · **Türkçe** · [العربية](NOTES.ar.md) · [Nederlands](NOTES.nl.md)

**[Kullanım kılavuzu](https://suteki.github.io/ai-integrity-guard/0.24.2.1/tr/)** · [README](README.tr.md)

AI Integrity Guard, yapay zekâ destekli kodlama ajanlarının yaptıklarını izlemenizi ve dosyalardaki istenmeyen değişiklikleri geri almanızı sağlayan bir macOS uygulamasıdır.

## 0.24.2.1 sürümündeki yenilikler

- Kaydedilmiş bir zaman aralığını oynatın, uyarı içeren olaya yer imi ekleyin ve mevcut dosya sürümlerini karşılaştırın. Yeni rapor bu aralığı özetler.
- Birden fazla ajanı aynı ekranda izleyin, işlemleri uygulamaya göre gruplayın ve genel görünümü ikinci ekrana taşıyın. Yeni renk paletleri, desenler ve kontrast seçenekleri haritayı okumayı kolaylaştırır.
- Guard’ı yeniden açtığınızda mevcut pencereye dönersiniz. Geçmiş yenilemeyi iptal edebilir ve çıkmadan önce etkin kayıtları inceleyebilirsiniz. Codex yeniden bağlandığında otomatik koruma tercihiniz korunur.

## Güvenlik ve gizlilik denetimleri

**Testler** · 393 başarılı · 5 atlanan

**Güvenlik ve gizlilik** · 8/8 · `guard-privacy-0.24.2.1.zip`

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

Apple silikonu destekleyen Geliştirici Kimliği DMG'si ile macOS 14 veya sonraki sürümlerde çalıştırın. Kayıtları önce tamamlayın. Uygulama 0.24.2.1 sürümüne sahiptir. İndirme, otomatik güncellemeler için dört bileşenli sürüm 0.24.2.1'i kullanır. İndirme klasöründe görüntüyü, yanındaki kontrol dosyasıyla doğrulayın.

```sh
shasum -a 256 -c AI-Integrity-Guard-0.24.2.1-arm64-DeveloperID.dmg.sha256
```

Yükleme sonrası boş alan ve snapshot kapsamını kontrol edin. Bir aktivite log'u yalnızca bir dosyayı geri yükleyemez.
