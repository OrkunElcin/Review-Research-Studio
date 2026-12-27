[English](README.md) · **Türkçe** 　/　 [İndir](#paketi-indir) · [Özellikler](#özellikler) · [Performans](#performans) · [Kurulum rehberi](GUIDE.tr.md)

![Review Research Studio • Windows ve Linux için literatür tarama aracı](images/cover-tr.svg)

**Review Research Studio** ile bir araştırma sorusundan yola çıkıp literatür taramanızı planlayabilirsiniz. Her konunun Boolean sorgusunu düzenleyin, akademik veri tabanlarında arama yapın ve sıralanmış okuma listenizi Excel’e aktarın. Örnek projeyi internet bağlantısı veya hesap olmadan deneyebilirsiniz.

## Paketi indir

<p align="center">
<a href="https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.4/ReviewResearchStudio-Windows-Setup.exe"><img src="images/windows-tr.svg" width="32%" alt="Windows kurulum dosyasını indir"></a>
<a href="https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Linux.deb"><img src="images/debian.svg" width="32%" alt="Linux DEB paketini indir"></a>
<a href="https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Linux.tar.gz"><img src="images/archive-tr.svg" width="32%" alt="Linux TAR.GZ arşivini indir"></a>
</p>

**Windows 3.0.4** · x64 · **Linux 3.0.2** · x86-64 · [Sistem gereksinimleri ve SHA-256](GUIDE.tr.md#paketler) · [Sürüm notları](https://github.com/OrkunElcin/Review-Research-Studio/releases/tag/v3.0.4)

**Windows güncellemesi** · Windows 3.0.4 sürümünde iki Qwen süresini de **Kaynaklar ve ayarlar → Yerel YZ · Qwen** bölümünden değiştirebilirsiniz. Süreler Paper Reader 2.2.3 ile ortaktır. Varsayılan ayarlarda Qwen, bellek azsa 45 saniye boşta kaldığında uyur ve 300 saniye kullanılmadığında kapanır.

Ubuntu veya Debian’da uygulama menüsüne eklemek için **DEB** paketini seçin. Bir klasörden çalıştırmak için **TAR.GZ** arşivini indirin. Paketlerde doğrulanmış yayıncı imzası yoktur. Bu sürüm için henüz macOS paketi bulunmuyor. Mac sürümü için Apple Silicon (M1 veya sonrası) ve macOS 15 ya da üzeri gerekiyor. Intel işlemcili Mac’ler desteklenmiyor.

[![Nikel bazlı süper alaşımlarla ilgili örnek proje, araştırma konuları ve düzenlenebilir Boolean sorguları](images/research.png)](images/research.png)

## Özellikler

**Tez araması.** Bir tez başlığını yazın. İlk 100 adayda bulunan eşleşmeler hemen görünür. Sorgu başına kayıt sayısını **0** yaparsanız diğer sonuçlar geldikçe listeye eklenir. **Durdur** ile aramayı kesip o ana kadar gelen kayıtları Excel’e aktarabilirsiniz.

| Birden fazla katalogda arama | Okuma listelerini karşılaştırma |
| :--- | :--- |
| [![Kauçuğun yorulma ömrüne ilişkin OpenAlex ve Crossref sonuçları](images/search.png)](images/search.png) | [![Okuma listesi denetiminde 12 kayıt için sıralama seçenekleri](images/reading-list.png)](images/reading-list.png) |
| **Hızlı arama** ile tek bir konuya odaklanın. Bu örnekte *fatigue life of rubber* sorgusuyla OpenAlex ve Crossref’ten 12 kayıt geldi. | **Okuma listesi denetimi** ile yalnızca başlıkları kullanarak elde ettiğiniz sıralamayı, özetleri de hesaba katan sıralamayla karşılaştırın. Hangi makalelerin geriye düştüğünü veya liste dışında kaldığını görün. |

Görselleri büyütmek için üzerlerine tıklayın.

- **Tarama planı oluşturun.** Türkçe veya İngilizce bir başlık, soru ya da taslak girin. Önerilen konuları gözden geçirin. Makaleler, derlemeler ve tezler için ayrı sorgular hazırlayın.
- **Sonuçlarınızı düzenleyin.** NDLTD üzerinden tez arayın, Excel dosyalarını birleştirin, olası çift kayıtları inceleyin ve arama planını projenizle birlikte saklayın.
- **Makaleyi açın.** Bir sonuca çift tıklayın veya **Enter** tuşuna basın. Studio erişebildiği PDF’yi varsayılan okuyucunuzda açar. PDF bulunamazsa yayın sayfasını açar ya da başlığa göre arama yapar. [Paper Reader](https://github.com/OrkunElcin/Paper-Reader) ayrı ve isteğe bağlı bir uygulamadır.

## Performans

[![5.000 kayıtta BM25 süresi 532,95 ms’den 125,80 ms’ye, bilimsel BM25 süresi 582,80 ms’den 153,45 ms’ye indi.](images/benchmark.svg)](BENCHMARK.md#yöntem)

Bir Windows 11 bilgisayarında 5.000 yapay kayıtla yaptığımız testte C++ sıralama motoru, Python sürümüne göre **BM25’te 4,24 kat**, **bilimsel BM25’te 3,80 kat** hızlı çalıştı. Her iki testte de kayıtların sırası korundu. Ölçüm yalnızca bilgisayarda yapılan puanlamayı kapsıyor. Katalogların yanıt süreleri hizmete göre değişir.

[Test yöntemi ve bellek kullanımı](BENCHMARK.md#yöntem) · [Tüm süre ölçümleri (CSV)](ranking.csv)

## İlk aramanızı yapın

1. **Araştırma → Örnek planı dene** seçeneğini açın. Bir konu seçerek eş anlamlı terimlerin OR, farklı kavramların AND ile nasıl birleştirildiğini inceleyin.
2. **Hızlı arama** bölümüne `fatigue life of rubber` yazın. **Crossref** ve **OpenAlex** kataloglarını seçip **Katalog başına kayıt** değerini **6** yapın.
3. **Ara** düğmesine basın. Sonuçları inceledikten sonra **Excel indir** seçeneğini kullanın. Sıralamaları karşılaştırmak için dosyayı **Okuma listesi denetimi** ile açın.

Arama yaptığınızda sorgunuz seçtiğiniz kataloglara gönderilir. Bazı kataloglar API anahtarı veya kurumsal erişim gerektirir. Yerel Qwen, anlamsal sıralama ve bulut yapay zekâ hizmetleri isteğe bağlıdır. [Kurulum sihirbazına göz atın](GUIDE.tr.md#sihirbaz) veya programda **F1** ile kullanım kılavuzunu açın.

Bu depoda kurulum paketleri ve belgeler yer alır. Uygulamanın kaynak kodu gizlidir.
