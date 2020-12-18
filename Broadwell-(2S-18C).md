# System


* **Processor:** Intel(R) Xeon(R) CPU E5-2695 v3
* **Base frequency:** 2.3 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 2
* **Number of cores per socket:** 14
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/haswell-2S14C-cod-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/haswell-2S14C-cod-turbo.json).

# Tool chain

```
+----------+-----------+
| Compiler | Intel icc |
|----------|-----------|
| Version  |  19.0.5   |
+----------+-----------+
```

Optimizing flags: ```-fast -xHost -qopt-streaming-stores=always -std=c99 -ffreestanding -qopenmp```

# Results

All results are in ```GB/s```.

Summary results without Turbo:
```
+--------------------------------+
| Single core   |  18.76 (Triad) |
| Memory domain |  32.32 (Sum)   |
| Socket        |  64.43 (Sum)   |
| Node          | 126.81 (Sum)   |
+--------------------------------+
```

Summary results with Turbo:
```
+--------------------------------+
| Single core   |  21.05  (Sum)  |
| Memory domain |  32.35  (Sum)  |
| Socket        |  64.40  (Sum)  |
| Node          | 126.64  (Sum)  |
+--------------------------------+
```
Without turbo mode and fixed base frequency (2.3 GHz).
From 1-7 threads is scaling within one memory domain and with nt=14,21,28 across memory domains.
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	13.36	13.88	18.06	15.69	18.76	17.50	18.19	17.42
2	21.94	24.27	25.40	24.81	26.01	25.62	25.04	25.15
3	22.35	29.92	26.21	25.69	27.78	27.36	28.63	28.04
4	22.40	31.55	25.92	25.71	28.31	27.81	29.11	28.70
5	22.37	32.06	25.97	25.53	28.46	28.16	29.10	28.91
6	22.52	32.25	26.12	25.38	28.42	28.14	29.07	28.85
7	22.37	32.32	25.98	25.59	28.25	28.13	28.83	28.83
14	31.87	64.43	49.91	48.91	55.05	55.25	56.23	56.78
21	62.00	95.61	74.51	75.55	82.11	82.55	83.94	84.46
28	79.25	126.81	98.92	96.62	108.87	108.65	111.39	111.22
```

With turbo mode enabled.
From 1-7 threads is scaling within one memory domain and with nt=14,21,28 across memory domains.
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	19.10	15.10	21.02	17.22	21.05	19.09	20.61	19.93
2	22.04	24.88	24.75	26.04	22.24	24.81	21.10	24.85
3	22.48	31.35	27.48	27.56	28.64	28.43	28.85	28.54
4	22.53	31.69	26.08	25.44	28.35	27.76	28.99	28.72
5	22.08	32.17	25.88	25.45	28.50	28.16	29.18	28.88
6	22.53	32.27	26.00	25.41	28.32	28.24	28.94	29.02
7	22.37	32.35	25.96	25.05	28.19	28.04	28.77	28.82
14	32.15	64.40	50.44	50.24	55.40	55.20	56.50	56.85
21	61.74	95.85	75.98	75.79	82.63	82.20	84.66	85.18
28	78.55	126.64	99.02	96.22	108.16	108.77	111.53	111.57
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.3 GHz):
![Main memory bandwidth scaling Haswell without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/haswell-cod-2S14C-noturbo.png)

With turbo mode enabled:
![Main memory bandwidth scaling Haswell with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/haswell-cod-2S14C-turbo.png)
