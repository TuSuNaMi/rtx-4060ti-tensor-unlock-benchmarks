<!-- Dil: Türkçe | 🇬🇧 English: [README.md](README.md) -->

# RTX 4060 Ti 16 GB (AD106) Tensor Çekirdeği Kilidi — Kendi Ölçümlerim

🇬🇧 **English version: [README.md](README.md)**

Bu repo, bir **GeForce RTX 4060 Ti 16 GB (AD106)** kartında FP16 / BF16 / TF32 tensor hızının (FP32 toplama ile) tam hıza çıkarılmasının ardından aldığım **kendi önce/sonra ölçümlerimi** belgeliyor.

Bu bir **deneyim + benchmark yazısıdır**; herhangi bir NVIDIA firmware'i, kilit payload'ı, register adresi veya aracın kendisini **içermez / yeniden dağıtmaz**. Onlar için aşağıda bağlantısı verilen orijinal açık kaynak projelere bakın.

> [!WARNING]
> **Sorumluluk reddi.** Deneyseldir; kendi donanımımda araştırma/eğitim amacıyla yapılmıştır. **VBIOS/firmware değiştirilmez** — değişiklikler uçucudur ve tam (soğuk) kapatmada sıfırlanır. Bu, NVIDIA'nın sürücü EULA'sını ve/veya yerel anti-circumvention yasalarını ihlal edebilir ve garantini etkileyebilir. Avukat değilim, bu hukuki tavsiye değildir. **Kendi sorumluluğunda kullan.**

## Özet

- Tüketici Ada (RTX 40) kartları, FP16/BF16/TF32 tensor işlemlerini **FP32 toplama ile yarı hızda** çalıştırır. Açık kaynak *sürücü-öncesi* araçlar bunu tam hıza çıkarır — NVIDIA'nın profesyonel kartlarının aynı silikonda aldığı hıza.
- Benim 4060 Ti 16 GB kartımda kısıtlı yollar **yaklaşık 2 katına** çıktı, kısıtsız kontrol yolu **değişmedi**, ve çıktı doğruluğu her iki koşumda da doğrulandı.
- Hem **Linux hem Windows**'ta çalıştı. Değişiklik **uçucudur** (soğuk kapatmada sıfırlanır), karta **kalıcı yazma yoktur**.

## Benchmark

![Tensor hızı: stok vs. kilitsiz](benchmark_chart.png)

| Komut (hassasiyet) | Stok / kilitli | Kilitsiz | Değişim |
|---|---:|---:|---:|
| FP16 → FP32 toplama (FMLA32) | 48.3 TFLOP/s | 96.5 TFLOP/s | **2.00×** |
| BF16 → FP32 toplama (FMLA32) | 48.3 TFLOP/s | 96.5 TFLOP/s | **2.00×** |
| TF32 → FP32 toplama (FMLA32) | 24.2 TFLOP/s | 48.3 TFLOP/s | **2.00×** |
| FP8 (E4M3) → FP32 toplama | 96.5 TFLOP/s | 192.0 TFLOP/s | **2.00×** |
| FP16 → FP16 toplama (FMLA16, *kontrol*) | 96.6 TFLOP/s | 96.5 TFLOP/s | ~1.0× |
| INT8 → INT32 toplama (IMLA1) | 193 TOP/s | 192 TOP/s | ~1.0× |
| Skalar FP32 FMA (CUDA çekirdekleri, FFMA) | 23.6 TFLOP/s | 23.5 TFLOP/s | ~1.0× |

**Durum:** `MEASURED_THROTTLED` → `MEASURED_UNLOCKED` · FP16/FP32 oranı **2.00× → 1.00×** · her iki koşumda doğruluk teyitli.

`FP16 → FP16` satırı kontrol: kısıtlamadan **etkilenmez**, sabit kalması ölçümün tutarlı olduğunu doğrular. Yalnızca **FP32-toplama** yolları değişiyor.

## Test sistemi

| | |
|---|---|
| GPU | Gigabyte GeForce RTX 4060 Ti 16 GB |
| Die / mimari | AD106 · Ada Lovelace · `sm_89` |
| SM / boost | 34 SM · ~2565 MHz |
| VRAM | 16380 MiB · GDDR6 · 128-bit |
| Sürücü / CUDA | 620.73 · CUDA 13.5 |
| Test OS | Ubuntu 24.04 (Linux) ve Windows 11 |

## Kısıtlama nedir, kısaca

NVIDIA, GeForce kartlarında FP16/BF16/TF32 tensor hızını **FP32 toplama ile** aynı silikonun yapabildiğinin yarısıyla sınırlar. Bu yol, neredeyse tüm AI eğitimi ve kuantize-olmayan çıkarımın kullandığı yoldur. Aynı die üzerine kurulu profesyonel/workstation kartlar bunu tam hızda çalıştırır. Kilit, bu yazılım/firmware sınırını **sürücü karta bağlanmadan önce** kaldırır; GPU o oturum boyunca tam (pro) hızda çalışır.

## Pratikte ne anlama geliyor

- **Tensor matmul'de (FP16/BF16) ~2×.** Matmul-ağırlıklı işlere yarar: diffusion görsel üretimi (ComfyUI / SDXL) ve LoRA / fine-tune eğitimi.
- **Kuantize GGUF LLM çıkarımında neredeyse değişiklik yok** — o yol bu komutları aynı şekilde zorlamaz.
- **Kartı büyütmez.** Bellek bant genişliği (128-bit, ~288 GB/s), SM sayısı, oyun ve ışın izleme değişmez. *Yalnızca* tensor-matmul yolunda kilitsiz hız kabaca stok bir RTX 4080'in tensor hızına ulaşır, ama kart genel olarak hâlâ bir 4060 Ti'dir — banda takılan aşamalar 2×'in çok altını görür.

## Adımlar (üst düzey)

Kilit kodunun **hiçbirini ben yazmadım** — mevcut açık kaynak projeleri kendi kartımda çalıştırıp sonucu ölçtüm. Aşağıdakiler üst düzey adımlardır; register adreslerini, firmware adımlarını ya da derleme yapılandırmasını burada **bilerek tekrar etmiyorum** — onlar orijinal projelerde.

**Linux (`gpu-unlock-ada`)**
1. Dağıtımın için kernel-modül projesini kur (sabitlenmiş NVIDIA girdilerini indirip SHA-256 ile doğruluyor).
2. Projenin, tam kartına özel opt-in boot seçeneğini (deneysel bayrak + PCI adresi) kernel komut satırına ekle.
3. Tam soğuk kapatma, sonra aç. Modül NVIDIA sürücüsünden *önce* çalışıp hızı geri açar.
4. Projenin PTX benchmark'ı ve `nvidia-smi` ile doğrula.

**Windows (`GPU-Tensor-Unlock-Universal`, USB modu)**
1. Aracı çalıştır; kartı algılayıp uygun profili otomatik üretiyor.
2. Önyüklenebilir **FAT32 USB** hazırla (USB modu — dahili disk modu *değil*).
3. Tam soğuk kapatma, USB'den aç, istemde onayla; kilidi uygulayıp sonra Windows'a zincirler.
4. Dahili tensor benchmark'ı ile doğrula.

Her iki durumda ölçüm, projelerin CUDA PTX tensor-çekirdeği benchmark'ı (CUDA Driver API üzerinden ham `mma` komutları), `THROTTLED` / `UNLOCKED` hükmü veriyor. Hiçbir yolda VBIOS flash yok; ikisi de soğuk kapatmada sıfırlanıyor.

## SSS

- **Kalıcı mı?** Hayır — uçucu. Tam soğuk kapatma kartı stoka döndürür. Her oturumda yeniden uygularsın (Windows'ta USB'den açarsın, Linux'ta modül açılışta çalışır).
- **Brick etti / bir şey bozdu mu?** Hayır. Kalıcı yazma yok, ve benchmark kilit sonrası çıktı doğruluğunu teyit etti.
- **Oyuna faydası var mı?** Yok. Oyun, FP32 ve ışın izleme etkilenmez.
- **Yerel LLM'lere faydası var mı?** Kuantize GGUF çıkarımında az. FP16/BF16 **matmul**'e yarar — diffusion ve eğitim.
- **Garanti / hukuki?** NVIDIA EULA'sını ve/veya yerel anti-circumvention yasasını ihlal edebilir, garantini etkileyebilir. Senin kararın, senin riskin.

## Güvenlik / geri alınabilirlik

- VBIOS / NVRAM / EEPROM'a yazma yok. Tüm değişiklikler uçucu BAR0 MMIO + PCI config.
- Tam **soğuk kapatma** kartı stoka döndürür. Windows'ta USB'den açmazsın; Linux'ta kernel komut-satırı seçeneğini kaldırırsın.
- Herhangi bir uyuşmazlıkta araçlar karta dokunmadan temiz şekilde durur; kilit sonrası çıktı doğruluğu teyit edildi.

## Orijinal projeler (emek + bağlantılar)

Araştırmanın ve araçların tüm emeği bu yazarlara aittir:

- **Zagitta/gpu-unlock** — temel aldığı Ampere (RTX 30) projesi → https://github.com/Zagitta/gpu-unlock
- **JustAResearcher/gpu-unlock-ada** — Linux'ta kullandığım Ada (RTX 40) çatalı → https://github.com/JustAResearcher/gpu-unlock-ada
- **MindAllik/GPU-Tensor-Unlock-Universal** — Windows'ta kullandığım birleşik Windows/UEFI + Linux paketi → https://github.com/MindAllik/GPU-Tensor-Unlock-Universal

Turing (RTX 20) ve KohakUnlock için de ilgili çalışmalar var — referanslar için yukarıdaki repolara bakın.

## Ek — ham benchmark çıktısı

Kartımdaki CUDA PTX tensor benchmark'ından tam medyan değerler.

**Stok (kilitli)**
```
FP16 -> FP16 toplama (FMLA16): 96.58 TFLOP/s
FP16 -> FP32 toplama (FMLA32): 48.29 TFLOP/s
BF16 -> FP32 toplama (FMLA32): 48.29 TFLOP/s
TF32 -> FP32 toplama (FMLA32): 24.15 TFLOP/s
FP8 (E4M3) -> FP32 toplama   : 96.52 TFLOP/s
INT8 -> INT32 toplama (IMLA1): 193.19 TOP/s
Skalar FP32 FMA (CUDA, FFMA) : 23.58 TFLOP/s
durum: MEASURED_THROTTLED   (FP16/FP32 oranı 2.00x)
```

**Kilitsiz**
```
FP16 -> FP16 toplama (FMLA16): 96.54 TFLOP/s
FP16 -> FP32 toplama (FMLA32): 96.54 TFLOP/s
BF16 -> FP32 toplama (FMLA32): 96.54 TFLOP/s
TF32 -> FP32 toplama (FMLA32): 48.27 TFLOP/s
FP8 (E4M3) -> FP32 toplama   : 191.95 TFLOP/s
INT8 -> INT32 toplama (IMLA1): 192.17 TOP/s
Skalar FP32 FMA (CUDA, FFMA) : 23.46 TFLOP/s
durum: MEASURED_UNLOCKED    (FP16/FP32 oranı 1.00x)
```

---

*Bu yazının lisansı: CC BY 4.0. Bağlantı verilen araçlar GPL-2.0'dır ve burada **yer almaz**.*
