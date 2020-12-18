# System


* **Processor:** Intel(R) Xeon(R) CPU E5-2697 v4
* **Base frequency:** 2.3 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 2
* **Number of cores per socket:** 18
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/broadwell-2S18C-cod-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/broadwell-2S18C-cod-turbo.json).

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
| Single core   |  17.47 (Copy)  |
| Memory domain |  36.19 (Sum)   |
| Socket        |  71.25 (Sum)   |
| Node          | 140.98 (Sum)   |
+--------------------------------+
```

Summary results with Turbo:
```
+--------------------------------+
| Single core   |  20.23  (Copy) |
| Memory domain |  35.93  (Sum)  |
| Socket        |  71.25  (Sum)  |
| Node          | 140.98  (Sum)  |
+--------------------------------+
```
Without turbo mode and fixed base frequency (2.3 GHz).
From 1-9 threads is scaling within one memory domain and with nt=18,27,36 across memory domains.
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	13.35	12.34	17.47	14.91	16.18	15.22	15.06	14.30
2	26.51	22.75	29.42	27.10	27.74	26.97	26.35	25.92
3	27.70	30.74	31.50	31.61	32.30	32.14	31.76	31.56
4	27.21	35.15	30.81	31.09	32.87	33.02	33.06	33.32
5	27.01	36.19	30.39	30.75	32.85	33.05	33.20	33.32
6	26.69	36.15	30.10	30.49	32.38	32.90	32.82	33.23
7	26.52	35.93	29.92	30.20	32.34	32.76	32.72	33.15
8	26.17	35.76	29.83	29.95	32.25	32.65	32.61	32.96
9	26.01	35.66	29.68	29.78	32.09	32.55	32.53	32.78
18	34.83	71.25	56.88	59.58	62.59	64.40	63.87	65.07
27	61.03	106.03	85.55	90.38	94.23	96.72	96.17	97.95
36	61.06	140.98	111.51	121.12	124.23	127.98	127.76	129.44
```

With turbo mode enabled.
From 1-9 threads is scaling within one memory domain and with nt=18,27,36 across memory domains.
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	20.84	13.93	20.23	16.92	18.83	18.09	17.70	16.99
2	28.06	25.09	30.03	28.82	29.77	29.32	28.88	28.58
3	27.58	32.42	30.95	31.35	32.57	32.62	32.61	32.62
4	27.07	35.52	30.45	30.95	32.58	32.94	33.02	33.20
5	26.65	35.86	30.05	30.63	32.37	32.82	32.85	33.19
6	26.48	35.89	29.86	30.29	32.20	32.63	32.72	32.95
7	26.18	35.70	29.72	30.01	32.08	32.55	32.49	32.89
8	25.99	35.55	29.59	29.80	31.97	32.43	32.38	32.73
9	26.05	35.47	29.62	29.64	31.98	32.32	32.32	32.65
18	34.62	71.18	56.81	59.70	62.52	64.37	63.90	65.03
27	60.93	105.69	86.02	89.88	94.50	96.63	96.54	97.64
36	60.77	140.34	111.73	120.47	124.41	127.75	127.94	129.64
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.3 GHz):
![Main memory bandwidth scaling Broadwell CoD without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/broadwell-cod-2S18C-noturbo.png)

With turbo mode enabled:
![Main memory bandwidth scaling Broadwell CoD with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/broadwell-cod-2S18C-turbo.png)
