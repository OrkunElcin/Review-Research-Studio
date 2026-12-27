[Downloads](README.md#download) · [Türkçe](GUIDE.tr.md)

# Install Review Research Studio

## Downloads

**Windows x64** — Open the installer. Choose English or Turkish, an installation folder and shortcuts. Use an empty folder or the registered folder for an update. An older 2.x installation can stay in its own folder. Close a project in one version before opening it in the other.

**Linux x86-64** — Both packages were tested on Ubuntu 22.04. They require a compatible desktop environment, glibc 2.35 or later and system graphics libraries. Python is bundled on both platforms.

| Package | Install | Remove |
| :--- | :--- | :--- |
| DEB | On Ubuntu or Debian, open the file in the software installer. Launch **Review Research Studio** from the applications menu. | Remove `review-research-studio-3` in your software manager. |
| TAR.GZ | Extract the archive. Open the **Review Research Studio** folder and run `review-research-studio`. Keep the folders next to it in place. | Close Studio. Check that you saved your projects elsewhere, then delete the extracted application folder. |

## Setup wizard

The wizard opens on first launch. Choose **Not now** to postpone it. Reopen it from **AI → Setup steps**.

[![Custom setup with a recommended Qwen model, semantic ranking and optional GPU acceleration](images/setup.png)](images/setup.png)

On Windows, Automatic or CPU can use llama.cpp for Qwen3.5 4B. Download the weights separately. With the same model file, Studio can share Paper Reader’s local model for requests with contexts up to 8,192 tokens. Requests run one at a time.

1. **Components.** Full setup selects all supported options. Custom setup lets you choose local Qwen, semantic search and supported hardware acceleration separately. The recommended model depends on the computer. Optional downloads can add several GB.
2. **Catalogue keys.** Enter only the keys you have. Blank fields keep saved keys.
3. **Cloud AI.** Optional. Review what the selected provider receives before enabling access.
4. **Review.** Check your choices and choose **Apply** to begin downloading.
5. **Progress.** Watch the downloads. Use **Setup** later to install missing components.

Press **F1** for the full guide. To associate a local PDF with a result, add a **PDF Path** column in Excel with the full path or a path relative to the workbook. Studio caches downloaded PDFs for reuse and checks for copies older than seven days when you open another remote PDF.

## First launch and factory settings

Quick search checks 100 candidates per catalogue with Smart title and abbreviation checks on. Theses sends the original title directly to NDLTD and checks 100 candidates per query. Turn on **Smart title** for topic matching. Filtering and duplicate removal can reduce the final count.

Set **Records per query** to **0** to remove the local thesis limit. Matches appear as each page arrives. NDLTD may still limit requests. Stop at any time and export the records already received.

Research projects start with Balanced scope, 500 raw records per strategy and 100 Excel records per topic and catalogue. **Sources & settings → Factory reset** restores the recommended settings and turns Cloud AI off. Saved projects, keys and your custom preset stay intact. Resetting does not download any models.

Updates reuse the API keys for the same user account on the same computer. Leave key fields blank in the setup wizard to keep them. Windows stores an encrypted file outside the application folder. Linux needs an unlocked Secret Service keyring. If it is locked, unlock it and reopen Studio before changing any keys.

## SHA-256

These packages have no verified publisher signature. Compare the SHA-256 of your download with the value under its filename to check that it matches the published copy.

**Windows 3.0.2 · Linux 3.0.1**

**Windows x64** · [`ReviewResearchStudio-Windows-Setup.exe`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Windows-Setup.exe)

`16adde606097bea22fb84d29d2b6fb25eda6a38abe9ad93375dca64826a9e1ed`

**Linux DEB** · [`ReviewResearchStudio-Linux.deb`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.1/ReviewResearchStudio-Linux.deb)

`a0af5d0b4f750e5282cbf61914c63f3896a4df342a287b61707dc676bc59aa45`

**Linux TAR.GZ** · [`ReviewResearchStudio-Linux.tar.gz`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.1/ReviewResearchStudio-Linux.tar.gz)

`af39a751ba4fcc50bb3260feec2794eef934c540523c0fe42e202e168cf6c96b`
