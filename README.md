**English** · [Türkçe](README.tr.md) 　/　 [Download](#download) · [Features](#features) · [Benchmark](#benchmark) · [Setup guide](GUIDE.md)

![Review Research Studio • Literature reviews for Windows and Linux](images/cover.svg)

**Review Research Studio** turns a research question into a searchable review plan. Edit the Boolean queries for each topic, search academic databases and export a ranked reading list to Excel. You can explore a sample project offline without an account.

## Download

<p align="center">
<a href="https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.4/ReviewResearchStudio-Windows-Setup.exe"><img src="images/windows.svg" width="32%" alt="Download the Windows installer"></a>
<a href="https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Linux.deb"><img src="images/debian.svg" width="32%" alt="Download the Linux DEB package"></a>
<a href="https://github.com/OrkunElcin/Review-Research-Studio/releases/download/v3.0.2/ReviewResearchStudio-Linux.tar.gz"><img src="images/archive.svg" width="32%" alt="Download the portable Linux TAR.GZ archive"></a>
</p>

**Windows 3.0.4** · x64 · **Linux 3.0.2** · x86-64 · [Requirements and SHA-256](GUIDE.md#downloads) · [Release notes](https://github.com/OrkunElcin/Review-Research-Studio/releases/tag/v3.0.4)

**Windows update** · Windows 3.0.4 shares both Qwen timers with Paper Reader 2.2.3. Open **Sources & settings → Local AI · Qwen** to change them. By default, Qwen sleeps after 45 seconds of inactivity if memory is low and closes after 300 seconds of inactivity.

For Ubuntu or Debian, choose **DEB** to add Studio to the applications menu. Choose **TAR.GZ** to run it from a folder. These packages have no verified publisher signature. A macOS build is currently unavailable. The planned Mac build requires macOS 15 or later with Apple Silicon (M1 or newer). Intel Macs are unsupported.

[![Research workspace with a sample review on nickel-based superalloys, its topics and editable Boolean queries](images/research.png)](images/research.png)

## Features

**Thesis search.** Enter a thesis title to check the first 100 candidates. Set **Records per query** to **0** to keep adding results as each page arrives. You can stop at any time and export the results already shown.

| Search multiple catalogues | Compare reading lists |
| :--- | :--- |
| [![Quick search results for fatigue life of rubber from OpenAlex and Crossref](images/search.png)](images/search.png) | [![Reading list audit showing how different ranking policies affect 12 records](images/reading-list.png)](images/reading-list.png) |
| **Quick search** runs a focused query. Here a search for *fatigue life of rubber* returned 12 records from OpenAlex and Crossref. | **Reading list audit** compares title-only ranking with ranking that includes abstracts. See which papers move down or drop out before you export a list. |

Click a screenshot to enlarge it.

- **Plan a review.** Enter a title, a question or an outline in English or Turkish. Review the proposed topics and edit the queries for articles, reviews and theses separately.
- **Organize results.** Search dissertations through NDLTD. Merge workbooks, check possible duplicates and keep the search plan with your project.
- **Read a paper.** Double-click a result or press **Enter** to open an available PDF in your default viewer. If Studio cannot find a PDF, it opens the publication page or searches for the title. [Paper Reader](https://github.com/OrkunElcin/Paper-Reader) is an optional, separate app.

## Benchmark

[![Time to score 5,000 records. BM25 took 532.95 ms in Python and 125.80 ms in C++. Scientific BM25 took 582.80 ms and 153.45 ms.](images/benchmark.svg)](BENCHMARK.md)

On one Windows 11 PC, Studio’s C++ scorer ranked 5,000 synthetic records **4.24× faster with BM25** and **3.80× faster with Scientific BM25** than the Python implementation. Both produced the same order in each test. These measurements cover local scoring only. Catalogue response times vary by service.

[Method and memory use](BENCHMARK.md) · [All timing runs (CSV)](ranking.csv)

## Try a first search

1. Open **Research → Try sample plan**. Select a topic to see how Studio groups synonyms with OR and combines concepts with AND.
2. For a live search, open **Quick search**, type `fatigue life of rubber`, select **Crossref** and **OpenAlex**, and set **Records per catalogue** to **6**.
3. Click **Search**, inspect the titles, then choose **Download Excel**. Open the workbook in **Reading list audit** to compare rankings.

Catalogue searches send your query to the selected services. Some require API keys or institutional access. Local Qwen, semantic ranking and cloud AI are optional. [See the setup wizard](GUIDE.md#setup-wizard) or press **F1** in Studio for the full user guide.

This repository hosts installers and documentation. The application source is private.
