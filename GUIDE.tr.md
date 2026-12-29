[İndirme sayfası](README.tr.md#paketi-indir) · [English](GUIDE.md)

# Review Research Studio kurulumu

## Paketler

**Windows x64** için kurulum dosyasını açın. İngilizce veya Türkçeyi, ardından kurulum klasörünü ve kısayolları seçin. İlk kurulumda boş bir klasör, güncellemede kayıtlı klasörü kullanın. Eski 2.x sürümü ayrı bir klasörde kurulu kalabilir. Aynı projeyi iki sürümde aynı anda açmayın.

**Windows’ta dosya konumu.** Modeller seçtiğiniz kurulum klasöründeki `StudioData/Models` dizinine yerleşir. İndirmeler, CUDA dosyaları, isteğe bağlı arama araçları, önbellekler ve yeni projeler varsayılan olarak aynı sürücüde tutulur. Mevcut Qwen dosyasını doğrulayıp buraya kopyalamak için **Modeli indir** seçeneğini kullanın. Paper Reader’ın kullandığı asıl dosya korunur. Eski projeleri bulundukları yerden açabilirsiniz. Uygulamayı kaldırdığınızda `StudioData` korunur. Windows hesabına bağlı kimlik bilgileri, kısayollar ve Paper Reader ile ortak zamanlayıcı ayarları kullanıcı profilinde kalır.

**Çift ekran kartlı dizüstüler.** Yerel YZ bölümünde **Yenile** ile tüm kartları yeniden tarayın. Studio, Qwen için yeterli boş belleği olan uyumlu NVIDIA kartına öncelik verir. Sistem kartı algılasa bile model motoru kullanamayabilir. Yalnızca dahili kart görünüyorsa NVIDIA sürücüsünü kontrol edip yeniden tarayın.

**Linux x86-64** paketleri Ubuntu 22.04 üzerinde sınandı. Uyumlu bir masaüstü, glibc 2.35 veya üzeri ve sistem grafik kütüphaneleri gerekir. Taşınabilir arşivde yerel Qwen için libgomp1 ile OpenSSL 3 gerekir. Python pakete dâhildir.

| Seçenek | Kurulum | Kaldırma |
| :--- | :--- | :--- |
| DEB | Ubuntu veya Debian’da dosyayı yazılım kurucusuyla açın. Kurulumdan sonra uygulama menüsünden **Review Research Studio**’ü seçin. | Yazılım yöneticisinde `review-research-studio-3` paketini kaldırın. |
| TAR.GZ | Arşivi bir klasöre çıkarın. **Review Research Studio** klasöründe `review-research-studio` dosyasını çalıştırın. Yanındaki klasörleri birlikte tutun. | Programı kapatın. Projelerinizi ayrı bir yerde sakladığınızdan emin olduktan sonra çıkardığınız uygulama klasörünü silin. |

## Sihirbaz

İlk açılışta aşağıdaki beş adım gelir. **Şimdi değil** ile erteleyebilir, **Yapay zekâ → Kurulum adımları** ile tekrar açabilirsiniz.

[![İngilizce kurulum ekranında Qwen, anlamsal sıralama ve ekran kartı seçenekleri](images/setup.png)](images/setup.png)

Windows’ta desteklenen NVIDIA kartlarında CUDA, AMD ve Intel Arc dahil uyumlu kartlarda Vulkan kullanılabilir. Kurulum uygun CUDA bileşenlerini indirebilir. Gerekirse işlemci devreye girer. Qwen modelini kurulumda veya ayarlardan seçip indirin. Modeli paylaşmak için iki uygulamayı aynı Windows hesabında çalıştırıp aynı GGUF dosyasını seçin. En fazla 8.192 token bağlam isteyen uyumlu istekler sırayla işlenir. Bir süre kullanılmadığında modelin yeniden yüklenmesi zaman alabilir. Linux 3.0.2 yerel Qwen3.5 4B modelini işlemcide çalıştırır.

Windows 3.0.6 sürümünde iki Qwen süresini de **Kaynaklar ve ayarlar → Yerel YZ · Qwen** bölümünden değiştirebilirsiniz. Süreler Paper Reader 2.2.3 ile ortaktır. Varsayılan ayarlarda Qwen, bellek azsa 45 saniye boşta kaldığında uyur ve 300 saniye kullanılmadığında kapanır.

İki süre de son yanıt tamamlandığında başlar. Uyku süresini sıfırlarsanız otomatik uyku kapanır. Bellekte tutma süresini sıfırlarsanız model her istekten sonra kapanır. Uygulamalar ayrı ayrı da çalışır. İki pencerede aynı anda değişiklik yaparsanız ikinci pencere kaydetmeden önce güncel değerleri gösterir. Bellek kritik düzeye inerse boşta bekleyen model daha erken kapanabilir.

1. **Bileşenler.** Tam kurulum desteklenen seçenekleri işaretler. Özel kurulumda yerel Qwen, anlamsal sıralama ve desteklenen donanım hızlandırmasını ayrı ayrı seçebilirsiniz. Önerilen model bilgisayara göre değişir. Ek indirmeler birkaç GB tutabilir.
2. **Katalog anahtarları.** Yalnızca sahip olduğunuz anahtarları girin. Boş alanlar kayıtlı anahtarları silmez.
3. **Bulut YZ.** İsteğe bağlıdır. Etkinleştirmeden önce hangi verilerin hizmet sağlayıcısına gönderileceğini inceleyin.
4. **Gözden geçirme.** Seçimlerinizi denetleyin ve indirmeleri başlatmak için **Uygula**’ya basın.
5. **İlerleme.** İndirmeleri izleyin. Daha sonra **Kurulum** ekranından eksik bileşenleri kurabilirsiniz.

Programda **F1** ile tam kılavuzu açabilirsiniz. Bilgisayarınızdaki bir PDF’yi sonuçla eşleştirmek için Excel’de **PDF Path** sütununa dosyanın tam yolunu veya Excel dosyasına göre konumunu yazın. Studio, internetten açtığı PDF’leri yeniden kullanmak için saklar. Başka bir PDF bağlantısı açıldığında yedi günden eski kopyaları denetler.

## İlk açılış ve fabrika ayarları

Hızlı arama, katalog başına 100 adayı değerlendirir. Akıllı başlık ve kısaltma denetimi açıktır. Tez araması, yazdığınız başlığı doğrudan NDLTD’ye gönderir ve sorgu başına 100 adayı tarar. Konu bazında eşleşme aramak için **Akıllı başlık** seçeneğini açın. Sonuç sayısı, yinelenen kayıtlar ve filtreler nedeniyle daha düşük olabilir.

**Sorgu başına kayıt** değerini **0** yaparsanız tez aramasına üst sınır koymazsınız. Katalogdan her sayfa geldikçe eşleşmeler listeye eklenir. NDLTD kendi erişim sınırlarını uygular. Aramayı durdurup o ana kadar aldığınız sonuçları Excel’e aktarabilirsiniz.

Araştırma projeleri Dengeli kapsamla başlar. Her strateji için 500 ham kayıt, konu ve katalog başına 100 Excel kaydı kullanılır. **Kaynaklar ve ayarlar → Fabrika ayarlarına dön** ile önerilen ayarları geri yükleyebilirsiniz. Bulut AI kapanır. Kaydedilmiş projeler, anahtarlar ve özel ayar profili korunur. Sıfırlama yeni model indirmez.

Aynı bilgisayarda aynı kullanıcı hesabıyla güncelleme yaptığınızda API anahtarları korunur. Sihirbazdaki anahtar alanlarını boş bırakabilirsiniz. Windows anahtarları kurulum klasörünün dışında şifreli olarak saklar. Linux’ta Secret Service anahtarlığının kilidi açık olmalıdır. Kilitliyse yeni anahtar girmeden önce kilidi açıp Studio’yu yeniden başlatın.

## SHA-256

Paketlerin doğrulanmış yayıncı imzası yoktur. İndirdiğiniz dosyanın SHA-256 değerini aşağıdaki değerle karşılaştırın. Eşleşme dosyanın yayımlanan kopyayla aynı olduğunu kontrol etmenizi sağlar.

**Windows 3.0.6 · Linux 3.0.2**

**Windows x64** · [`ReviewResearchStudio-Windows-Setup.exe`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.6/ReviewResearchStudio-Windows-Setup.exe)

`6c27a6f902a1cee3b75e09c43a59e5fe150ced3dc3ab990d87595d74e271f5d2`

**Linux DEB** · [`ReviewResearchStudio-Linux.deb`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Linux.deb)

`64bf484a45780a5953357a98fe89a0339c8eef9d3c32e0368734679e464c61e3`

**Linux TAR.GZ** · [`ReviewResearchStudio-Linux.tar.gz`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Linux.tar.gz)

`c5651c59a854e2b57930db21c30032e7474495bee66e3fa7fb0dcf4c01cbc89a`
