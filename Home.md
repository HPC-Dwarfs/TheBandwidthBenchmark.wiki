# Result dungeon

The following results are created to the best of our knowledge. The results are created using [[this script|https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/util/benchmarkSystem.pl]] and afterwards reviewed for correctness. [[Here|Benchmarking-Manual]] is documentation how to use this script. In [[this article|Memory-Wall]] we share our take on the memory wall.

The results do not only depend on the architecture, but among other things also on the toolchain, the test case, the number of cores used (if applicable) as well as system and frequency settings. The following bar graphs show the best result for single core and single socket. For details have a look on the specific processor result pages below.

![Overview single core memory bandwidth](figures/single.png)
![Overview single socket memory bandwidth](figures/socket.png)


AMD processors:
* [[Interlagos 2S 2M 16C|AMD-Interlagos-S2-M2-C16]] (2011)
* [[Naples 2S 4M 24C|AMD-Naples-S2-M4-C24]] (2017)
* [[Rome NPS1 2S 32C|AMD-Rome-S2-M1-C32]] (2019)
* [[Rome NPS2 2S 32C|AMD-Rome-S2-M2-C32]] (2019)
* [[Rome NPS4 2S 32C|AMD-Rome-S2-M4-C32]] (2019)
* [[Rome NPS1 2S 64C|AMD-Rome-S2-M1-C64]] (2019)
* [[Rome NPS2 2S 64C|AMD-Rome-S2-M2-C64]] (2019)
* [[Rome NPS4 2S 64C|AMD-Rome-S2-M4-C64]] (2019)
* [[Milan NPS4 2S 32C|AMD-Milan-S2-M4-C32]] (2021)
* [[Genoa NPS4 2S 96C|AMD-Genoa-S2-M4-C96]] (2022)
* [[Turin Dense NPS1 2S 144C|AMD-Turin2-S2-M1-C144]] (2024)
* [[Turin NPS1 2S 64C|AMD-Turin1-S2-M1-C64]] (2024)

Intel processors:
* [[SandyBridge 2S 1M 8C|Intel-SandyBridge-S2-M1-C8]] (2012)
* [[IvyBridge 2S 1M 10C|Intel-IvyBridge-S2-M1-C10]] (2013)
* [[Haswell 2S 1M 14C|Intel-Haswell-S2-M1-C14]] (2014)
* [[Haswell CoD 2S 2M 14C|Intel-Haswell-S2-M2-C14]] (2014)
* [[Broadwell 2S 1M 18C|Intel-Broadwell-S2-M1-C18]] (2016)
* [[Broadwell CoD 2S 2M 18C|Intel-Broadwell-S2-M2-C18]] (2016)
* [[SkyLake 2S 1M 20C|Intel-SkyLake-S2-M1-C20]] (2017)
* [[SkyLake SNC 2S 2M 20C|Intel-SkyLake-S2-M2-C20]] (2017)
* [[CascadeLake 2S 1M 20C|Intel-CascadeLake-S2-M1-C20]] (2019)
* [[CascadeLake SNC 2S 2M 20C|Intel-CascadeLake-S2-M2-C20]] (2019)
* [[Icelake 2S 1M 36C|Intel-Icelake-S2-M1-C36]] (2021)
* [[SapphireRapids 2S 4M 52C|Intel-SapphireRapids-S2-M4-C52]] (2023)
* [[GraniteRapids 2S 1M 86C|Intel-GraniteRapids-S2-M1-C86]] (2025)

ARM processors:
* [[Fujitsu FX700 1S 4M 48C|Fujitsu-FX700-S1-M4-C48]] (2020)
* [[Fujitsu FX1000 1S 4M 48C|Fujitsu-FX1000-S1-M4-C48]] (2020)
* [[Ampere Altra Max 2S 1M 128C|Ampere-Altra-Max-S2-M1-C128]] (2023)
* [[Nvidia Grace 1S 1M 72C|NVIDIA-Grace-S1-M1-C72]] (2023)
