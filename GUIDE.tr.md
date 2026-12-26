[İndirme sayfası](README.tr.md#paketi-indir) · [English](GUIDE.md)

# Review Research Studio 3.0.0 kurulumu

## Paketler

**Windows x64** için kurulum dosyasını açın. İngilizce veya Türkçeyi, ardından kurulum klasörünü ve kısayolları seçin. Studio 3 için boş bir klasör ya da mevcut Studio 3 klasörünü kullanın. Studio 2 kurulu kalabilir. Aynı projeyi iki sürümde aynı anda açmayın.

**Linux x86-64** paketleri Ubuntu 22.04 üzerinde sınandı. Uyumlu bir masaüstü, glibc 2.35 veya üzeri ve sistem grafik kütüphaneleri gerekir. Python pakete dâhildir.

| Seçenek | Kurulum | Kaldırma |
| :--- | :--- | :--- |
| DEB | Ubuntu veya Debian’da dosyayı yazılım kurucusuyla açın. Kurulumdan sonra uygulama menüsünden **Review Research Studio 3**’ü seçin. | Yazılım yöneticisinde `review-research-studio-3` paketini kaldırın. |
| TAR.GZ | Arşivi bir klasöre çıkarın. **Review Research Studio** klasöründe `review-research-studio` dosyasını çalıştırın. Yanındaki klasörleri birlikte tutun. | Programı kapatın. Projelerinizi ayrı bir yerde sakladığınızdan emin olduktan sonra çıkardığınız uygulama klasörünü silin. |

## Sihirbaz

İlk açılışta aşağıdaki beş adım gelir. **Şimdi değil** ile erteleyebilir, **Yapay zekâ → Kurulum adımları** ile tekrar açabilirsiniz.

[![İngilizce kurulum ekranında Qwen, anlamsal sıralama ve ekran kartı seçenekleri](images/setup.png)](images/setup.png)

1. **Bileşenler.** Tam kurulum desteklenen seçenekleri işaretler. Özel kurulumda yerel Ollama ve Qwen, anlamsal sıralama ve desteklenen donanım hızlandırmasını ayrı ayrı seçebilirsiniz. Önerilen model bilgisayara göre değişir. Ek indirmeler birkaç GB tutabilir.
2. **Katalog anahtarları.** Yalnızca sahip olduğunuz anahtarları girin. Boş alanlar kayıtlı anahtarları silmez.
3. **Bulut YZ.** İsteğe bağlıdır. Etkinleştirmeden önce hangi verilerin hizmet sağlayıcısına gönderileceğini inceleyin.
4. **Gözden geçirme.** Seçimlerinizi denetleyin ve indirmeleri başlatmak için **Uygula**’ya basın.
5. **İlerleme.** İndirmeleri izleyin. Daha sonra **Kurulum** ekranından eksik bileşenleri kurabilirsiniz.

Programda **F1** ile tam kılavuzu açabilirsiniz. Bilgisayarınızdaki bir PDF’yi sonuçla eşleştirmek için Excel’de **PDF Path** sütununa dosyanın tam yolunu veya Excel dosyasına göre konumunu yazın. Studio, internetten açtığı PDF’leri yeniden kullanmak için saklar. Başka bir PDF bağlantısı açıldığında yedi günden eski kopyaları denetler.

## SHA-256

Paketlerin doğrulanmış yayıncı imzası yoktur. İndirdiğiniz dosyanın SHA-256 değerini aşağıdaki değerle karşılaştırın. Eşleşme dosyanın yayımlanan kopyayla aynı olduğunu kontrol etmenizi sağlar.

**Windows x64** · [`ReviewResearchStudio-3.0.0-Windows-Setup.exe`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.0/ReviewResearchStudio-3.0.0-Windows-Setup.exe)

`8357c1a01421a1b3db3fbd0515020240dea3fe101d8b1ad07bd4e0caca41bb49`

**Linux DEB** · [`ReviewResearchStudio-3.0.0-Linux.deb`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.0/ReviewResearchStudio-3.0.0-Linux.deb)

`68f2e8b35bc87b025da83f83e07de0846923c99acb428dacb94e64d663b4c4d9`

**Linux TAR.GZ** · [`ReviewResearchStudio-3.0.0-Linux.tar.gz`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.0/ReviewResearchStudio-3.0.0-Linux.tar.gz)

`a6d2caacbfb22cf15cc7254f557f8c14148bbe2273aaa36138c7bfe6501cba0f`
