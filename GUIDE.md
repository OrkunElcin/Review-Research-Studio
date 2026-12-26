[Downloads](README.md#download) · [Türkçe](GUIDE.tr.md)

# Install Review Research Studio 3.0.0

## Downloads

**Windows x64** — Open the installer. Choose English or Turkish, an installation folder and shortcuts. Use an empty folder or your existing Studio 3 folder. You can keep Studio 2 installed. Close a project in one version before opening it in the other.

**Linux x86-64** — Both packages were tested on Ubuntu 22.04. They require a compatible desktop environment, glibc 2.35 or later and system graphics libraries. Python is bundled on both platforms.

| Package | Install | Remove |
| :--- | :--- | :--- |
| DEB | On Ubuntu or Debian, open the file in the software installer. Launch **Review Research Studio 3** from the applications menu. | Remove `review-research-studio-3` in your software manager. |
| TAR.GZ | Extract the archive. Open the **Review Research Studio** folder and run `review-research-studio`. Keep the folders next to it in place. | Close Studio. Check that you saved your projects elsewhere, then delete the extracted application folder. |

## Setup wizard

The wizard opens on first launch. Choose **Not now** to postpone it. Reopen it from **AI → Setup steps**.

[![Custom setup with a recommended Qwen model, semantic ranking and optional GPU acceleration](images/setup.png)](images/setup.png)

1. **Components.** Full setup selects all supported options. Custom setup lets you choose local Ollama and Qwen, semantic search and supported hardware acceleration separately. The recommended model depends on the computer. Optional downloads can add several GB.
2. **Catalogue keys.** Enter only the keys you have. Blank fields keep saved keys.
3. **Cloud AI.** Optional. Review what the selected provider receives before enabling access.
4. **Review.** Check your choices and choose **Apply** to begin downloading.
5. **Progress.** Watch the downloads. Use **Setup** later to install missing components.

Press **F1** for the full guide. To associate a local PDF with a result, add a **PDF Path** column in Excel with the full path or a path relative to the workbook. Studio caches downloaded PDFs for reuse and checks for copies older than seven days when you open another remote PDF.

## SHA-256

These packages have no verified publisher signature. Compare the SHA-256 of your download with the value under its filename to check that it matches the published copy.

**Windows x64** · [`ReviewResearchStudio-3.0.0-Windows-Setup.exe`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.0/ReviewResearchStudio-3.0.0-Windows-Setup.exe)

`8357c1a01421a1b3db3fbd0515020240dea3fe101d8b1ad07bd4e0caca41bb49`

**Linux DEB** · [`ReviewResearchStudio-3.0.0-Linux.deb`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.0/ReviewResearchStudio-3.0.0-Linux.deb)

`68f2e8b35bc87b025da83f83e07de0846923c99acb428dacb94e64d663b4c4d9`

**Linux TAR.GZ** · [`ReviewResearchStudio-3.0.0-Linux.tar.gz`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.0/ReviewResearchStudio-3.0.0-Linux.tar.gz)

`a6d2caacbfb22cf15cc7254f557f8c14148bbe2273aaa36138c7bfe6501cba0f`
