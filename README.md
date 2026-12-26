# Review Research Studio

**Plan a literature review, search scholarly catalogues and build a ranked reading list in Excel.**

[Download for Windows x64](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.0/ReviewResearchStudio-3.0.0-Windows-Setup.exe) · [Release notes and checksum](https://github.com/OrkunElcin/Review-Research-Studio/releases/tag/v3.0.0) · [Türkçe](#türkçe)

![Research workspace showing a sample review on nickel-based superalloys and its editable Boolean search](images/research.png)

## Start with a question

1. Choose **Try sample plan** to explore without using an account. Or type a title, research question or outline in English or Turkish.
2. Select **Preview plan**. Review the topics, edit the Boolean searches for articles, reviews and theses, then choose the catalogues you want to search.
3. Choose **Search literature**. Studio saves your project locally and prepares an Excel workbook. Open **Browse papers** to inspect the reading list and compare rankings.

For a single topic, choose **Quick search**. You can also search theses through NDLTD or merge several exported workbooks and inspect possible duplicates. Some catalogues require a key or an institutional subscription.

## Open a paper

Double-click a result or press **Enter**. Studio opens a local or directly accessible PDF in your system's default viewer. If the PDF is unavailable, Studio opens the publication page. If only the title is known, it searches for that title.

[Paper Reader](https://github.com/OrkunElcin/Paper-Reader) is an optional, separate PDF viewer. You can keep your current viewer. Direct PDF downloads are cached locally for reuse. Studio checks for copies older than seven days when opening another remote PDF. For your own files, add a **PDF Path** column in Excel with the full path or a path relative to the workbook.

## Install on Windows

Choose English or Turkish, an installation folder and shortcuts. Run the example before adding optional models. Python is included. Studio 3 installs separately from Studio 2. Both can read the same projects, so close a project in one version before opening it in the other.

- **Local AI** can install Ollama and a Qwen model. Semantic ranking and GPU acceleration are optional and may require several gigabytes of additional downloads.
- **Cloud AI** is optional. Check what will be shared and the provider's terms before enabling it. Catalogue searches send your queries to the selected services.
- **Help → User guide** explains the settings, project files and search options. Use **F1** to open the guide.

Version 3.0.0 is available for Windows x64 only. This installer is unsigned. Compare its SHA-256 checksum with the release notes. This repository hosts downloads and documentation. The application source is private.

## Türkçe

**[Windows x64 için indir](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.0/ReviewResearchStudio-3.0.0-Windows-Setup.exe)** · [Sürüm notları ve SHA-256](https://github.com/OrkunElcin/Review-Research-Studio/releases/tag/v3.0.0)

Review Research Studio ile literatür taraması planlayabilir, makale ve tez arayabilir, sonuçları sıralayıp Excel’e aktarabilirsiniz. Bir başlık, soru veya araştırma planıyla başlayın. Aramadan önce konuları ve Boolean sorgularını gözden geçirin. Hesap gerektirmeyen örnek planla programı deneyebilirsiniz.

Yayına çift tıklayın veya **Enter** tuşuna basın. Doğrudan erişilebilen bir PDF varsa varsayılan okuyucunuz açılır. PDF yoksa yayın sayfasına, yalnızca başlık varsa başlık aramasına geçilir. [Paper Reader](https://github.com/OrkunElcin/Paper-Reader) ayrı ve isteğe bağlı bir uygulamadır. Excel’de **PDF Path** sütununa bilgisayarınızdaki dosyanın yolunu da yazabilirsiniz. İnternetten açılan PDF’ler yerel olarak saklanır. Yeni bir PDF bağlantısı açıldığında yedi günden eski kopyalar temizlenir.

Kurulum dilini, konumu ve kısayolları seçebilirsiniz. Python paketle birlikte gelir. Yerel yapay zekâ, anlamsal sıralama, donanım hızlandırma ve bulut hizmetleri isteğe bağlıdır. Bazı kataloglar anahtar veya kurumsal erişim gerektirir. **F1** ile Türkçe kullanım kılavuzunu açabilirsiniz.

3.0.0 sürümü şu anda yalnızca Windows x64 için sunuluyor. Kurulum dosyası dijital imzasızdır. SHA-256 değerini sürüm notlarından kontrol edebilirsiniz. Studio 2 kurulu kalabilir. Aynı projeyi iki sürümde aynı anda açmayın. Bu depoda kurulum ve tanıtım dosyaları bulunur. Kaynak kodu gizlidir.
