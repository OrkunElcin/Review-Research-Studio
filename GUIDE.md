[Downloads](README.md#download) · [Türkçe](GUIDE.tr.md)

# Install Review Research Studio

## Downloads

**Windows x64** — Open the installer. Choose English or Turkish, an installation folder and shortcuts. Use an empty folder or the registered folder for an update. An older 2.x installation can stay in its own folder. Close a project in one version before opening it in the other.

**Windows storage.** Studio places its models in `StudioData/Models` in the installation folder you choose. Downloads, CUDA files, optional search tools, caches and new projects use that drive by default. Select **Download model** to copy an existing compatible Qwen file after verification. Studio keeps the original for Paper Reader. You can still open existing projects in their original locations. Uninstalling preserves `StudioData`. Windows account credentials, shortcuts and shared Paper Reader timer settings stay in your profile.

**Hybrid laptops.** Use **Refresh** under Local AI to check both integrated and dedicated cards. Studio prefers a compatible NVIDIA GPU with enough free memory for Qwen. A detected adapter may still be unavailable to the inference engine. Check your NVIDIA driver and refresh again if only the integrated adapter appears.

**Linux x86-64** — Both packages were tested on Ubuntu 22.04. They require a compatible desktop environment, glibc 2.35 or later and system graphics libraries. Install libgomp1 and OpenSSL 3 for local Qwen in the portable archive. Python is bundled on both platforms.

| Package | Install | Remove |
| :--- | :--- | :--- |
| DEB | On Ubuntu or Debian, open the file in the software installer. Launch **Review Research Studio** from the applications menu. | Remove `review-research-studio-3` in your software manager. |
| TAR.GZ | Extract the archive. Open the **Review Research Studio** folder and run `review-research-studio`. Keep the folders next to it in place. | Close Studio. Check that you saved your projects elsewhere, then delete the extracted application folder. |

## Setup wizard

The wizard opens on first launch. Choose **Not now** to postpone it. Reopen it from **AI → Setup steps**.

[![Custom setup with a recommended Qwen model, semantic ranking and optional GPU acceleration](images/setup.png)](images/setup.png)

Windows can use CUDA on supported NVIDIA systems or Vulkan on compatible GPUs, including AMD and Intel Arc. Setup can download the matching CUDA components. CPU fallback is available. Install a Qwen model separately through setup or settings. To share the model, run both apps under the same Windows account and select the same GGUF file. Compatible requests with up to 8,192 tokens of context run one at a time. Loading the model after an idle period can add time. On Linux 3.0.2, the local Qwen3.5 4B engine runs on the CPU.

Windows 3.0.6 shares both Qwen timers with Paper Reader 2.2.3. Open **Sources & settings → Local AI · Qwen** to change them. By default, Qwen sleeps after 45 seconds of inactivity if memory is low and closes after 300 seconds of inactivity.

Both timers start when the last request finishes. Set the sleep delay to zero to disable automatic sleep, or the keep-alive time to zero to unload after each request. The apps also work independently. If you edit both windows at once, the second window shows the latest values for review before saving. Critical memory pressure can release the idle model sooner.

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

**Windows 3.0.6 · Linux 3.0.2**

**Windows x64** · [`ReviewResearchStudio-Windows-Setup.exe`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.6/ReviewResearchStudio-Windows-Setup.exe)

`6c27a6f902a1cee3b75e09c43a59e5fe150ced3dc3ab990d87595d74e271f5d2`

**Linux DEB** · [`ReviewResearchStudio-Linux.deb`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Linux.deb)

`64bf484a45780a5953357a98fe89a0339c8eef9d3c32e0368734679e464c61e3`

**Linux TAR.GZ** · [`ReviewResearchStudio-Linux.tar.gz`](https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Linux.tar.gz)

`c5651c59a854e2b57930db21c30032e7474495bee66e3fa7fb0dcf4c01cbc89a`
