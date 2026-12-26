[Review Research Studio](README.md#benchmark) · [Türkçe](#yöntem) · [CSV](ranking.csv)

# Ranking benchmark

How long does it take to score the same 5,000 records once they are on the computer? We compared the Python reference implementation with the C++ scorer in the Windows build of Studio 3.0.0.

![Side-by-side scoring times for BM25 and Scientific BM25](images/benchmark.svg)

| Local scoring | Python median | C++ median | Speedup |
| :--- | ---: | ---: | ---: |
| BM25 | 532.95 ms | 125.80 ms | 4.24× |
| Scientific BM25 | 582.80 ms | 153.45 ms | 3.80× |

## Method

We used a Windows 11 Pro PC with an Intel Core Ultra 7 155H. We generated 5,000 synthetic records using a fixed seed of 123 and 75 random choices per record from a list of 21 phrases, symbols and units. The query was *Tear strength and fatigue of aged rubber under thermal stress*. Scientific BM25 also used two groups of related terms, *fatigue / crack growth / FCG* and *stress / tension*.

Each implementation ran in its own process with the same bundled Python 3.11 runtime. We timed four scoring passes per method, first BM25 and then Scientific BM25. The median includes the first pass. Speedup is the Python median divided by the C++ median. The [raw results](ranking.csv) include a fingerprint of the final order for each method. The fingerprints matched across implementations.

The process peak working set over the two tests was **84.0 MiB for Python** and **30.9 MiB for C++**. That measurement includes the in-memory dataset. A separate startup check showed a higher idle working set for the compiled engine, **47.3 MiB** versus **39.05 MiB**. We measured it 400 ms after the engine reported ready, using the median of four launches after an initial warm-up.

These results describe one local workload. They exclude the desktop window, remote catalogue calls, AI inference and Excel export. They do not predict end-to-end search time, Linux performance or the relevance of results.

## Yöntem

[İndirme sayfası](README.tr.md#performans) · [Ham sonuçlar](ranking.csv)

Windows 11 Pro ve Intel Core Ultra 7 155H işlemcili tek bilgisayarda Python sürümünü Studio 3.0.0’ın C++ puanlama motoruyla karşılaştırdık. Sabit bir başlangıç değeriyle (123), 21 terim, sembol ve birimden her kayıt için 75 seçim yaparak 5.000 yapay kayıt oluşturduk. İki sürüm de aynı sorguyu kullandı. Bilimsel BM25’te ayrıca *fatigue / crack growth / FCG* ve *stress / tension* gruplarını kullandık.

Her sürüm ayrı işlemde, aynı Python 3.11 çalışma ortamında çalıştı. Önce BM25, ardından bilimsel BM25 ile dörder ölçüm yaptık. İlk koşuyu da içeren dört sürenin ortancasını aldık. Python süresini C++ süresine bölerek hız oranını hesapladık. Kayıtların son sırasından üretilen kontrol değerleri her iki testte de eşleşti.

İki test boyunca veriler dâhil en yüksek işlem belleği Python’da **84,0 MiB**, C++’ta **30,9 MiB** oldu. Ayrı bir açılış ölçümünde derlenmiş motor boşta daha fazla bellek kullandı (47,3 MiB ve 39,05 MiB). İlk açılıştan sonraki dört denemede motor hazır sinyali verdikten 400 ms sonra bellek kullanımını ölçüp ortanca değeri aldık.

Ölçümlere masaüstü arayüzü, internet üzerinden yapılan aramalar, yapay zekâ ve Excel’e aktarma işlemleri dâhil değildir. Bu testten toplam arama süresi, Linux performansı veya sonuçların bilimsel uygunluğu hakkında bir sonuç çıkarılamaz.
