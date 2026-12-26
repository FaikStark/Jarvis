# J.A.R.V.I.S

Android ve Windows için Türkçe konuşan sesli yapay zekâ asistanı. Beynini sen seçersin, kendi API anahtarınla çalışır.

> Proje geliştirme aşamasındadır. Bazı özellikler henüz tüm cihazlarda test edilmemiştir.

## İndir

**[⬇ Jarvis.apk (Android)](https://github.com/FaikStark/Jarvis/releases/download/android/Jarvis.apk)**

GitHub hesabı gerekmez. Android 8.0 veya üzeri. İndirdiğin dosyayı aç, istenirse "bilinmeyen kaynaklardan yükleme" izni ver. Eski sürüm kuruluysa önce kaldır.

## Özellikler

| Özellik | Android | Windows |
|---|:---:|:---:|
| Sesli ve yazılı sohbet, HUD arayüzü, açılış animasyonu | ✅ | ✅ |
| "Hey Jarvis" ile uyanma | ✅ | ✅ |
| İnternette arama (Gemini) | ✅ | ✅ |
| Yedekli çoklu yapay zekâ | ✅ | ✅ |
| Kalıcı notlar ve sohbet hafızası | ✅ | ✅ |
| Program/uygulama, YouTube, Spotify açma | ✅ | ✅ |
| Arama, SMS, onaylı WhatsApp mesajı | ✅ | — |
| Alarm, hatırlatıcı, navigasyon, el feneri | ✅ | — |
| Fotoğraf anlatma | ✅ | — |
| Jarvis, Friday ve Ultron kişilik çipleri | ✅ | — |
| Ekrandakini özetleme ve çevirme | ✅ | ✅ |
| Pano asistanı, sesle yazdırma, dosya bulma | — | ✅ |
| Sistem göstergeleri, YouTube stüdyosu | — | ✅ |
| Haber, döviz ve hava brifingi | — | ✅ |
| Çift alkışla uyanma, mesaj güvenlik kontrolü | — | ✅ |

## Desteklenen beyinler

- **Android:** Gemini, Groq, OpenRouter, Mistral, OpenAI uyumlu özel API
- **Windows:** yukarıdakiler ve OpenAI, Anthropic Claude

Kurulum için bir Gemini API anahtarı önerilir: [Google AI Studio](https://aistudio.google.com/apikey). Servislerin kota ve ücretleri kendi koşullarına bağlıdır.

## Android kurulumu

1. Yukarıdaki bağlantıdan `Jarvis.apk` dosyasını indirip kur.
2. İlk açılışta API anahtarını gir.

Kendin derlemek istersen: `main` dalında `jarvis.zip` değiştiğinde derleme kendiliğinden başlar ve APK [Releases](https://github.com/FaikStark/Jarvis/releases) sayfasında güncellenir (**Actions → APK → Run workflow** ile elle de başlatılabilir).

Her derleme farklı bir imza kullanır. Güncellemeden önce eski sürümü kaldır.

**İzinler** yalnızca kullandığın özellik için gereklidir: mikrofon, rehber, bildirim, diğer uygulamaların üzerinde gösterme ve erişilebilirlik. Play Protect veya Android, erişilebilirlik isteyen mağaza dışı uygulamayı engelleyebilir.

## Windows kurulumu

1. [Python 3.12](https://www.python.org/downloads/windows/) kur ve **Add to PATH** seçeneğini işaretle.
2. `jarvis-pc.zip` dosyasını bir klasöre çıkar.
3. `KUR.bat` dosyasını bir kez çalıştır.
4. `BASLAT.bat` ile başlat ve **Ayarlar**'dan API anahtarını gir.

Kısayollar: `F2` konuş, `Esc` sustur.

## Örnek komutlar

- "Hey Jarvis, saat kaç?" *(Android'de "Hey Friday" ve "Hey Ultron" da olur)*
- "YouTube'da lo-fi aç"
- "Sabah 7'ye alarm kur" *(Android)*
- "Aydınlat beni" *(Windows)*
- "Ekranda ne yazıyor?"
- "Jarvis dur"

## Gizlilik ve güvenlik

- API anahtarlarını **asla** depoya yazma veya paylaşma.
- Sorular seçtiğin yapay zekâ servisine gönderilir. Ücretsiz planlarda veriler model geliştirmek için kullanılabilir.
- Ses tanıma cihazın konuşma servisini (Windows'ta Google) kullanır. Windows'ta okunacak metin Microsoft ses servisine gider.
- "Ekran" veya "pano" komutlarında ilgili içerik yapay zekâ servisine gönderilir.
- Erişilebilirlik izni ekrandaki yazıları okuyabilir. Bankacılık uygulamalarını kullanırken kapat.

## Bilinen sınırlar

- "Hey Jarvis" pil tüketir ve bazı telefonlarda arka planda durdurulabilir.
- Uygulama arayüzü değişirse WhatsApp otomatik gönderimi bozulabilir.

## Not

Kişisel bir hayran projesidir. Marvel veya Iron Man ile resmî bir bağlantısı yoktur.
