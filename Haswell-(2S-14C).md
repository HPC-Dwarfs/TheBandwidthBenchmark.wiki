# System

* **Processor:** Intel(R) Xeon(R) CPU E5-2695 v3
* **Base frequency:** 2.3 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 2
* **Number of cores per socket:** 14
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/haswell-2S14C-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/haswell-2S14C-turbo.json).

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
| Single core   |  16.19 (Triad) |
| Memory domain |  62.86 (Sum)   |
| Socket        |  62.86 (Sum)   |
| Node          | 125.51 (Sum)   |
+--------------------------------+
```

Summary results with Turbo:
```
+--------------------------------+
| Single core   |  19.04  (Init) |
| Memory domain |  62.83  (Sum)  |
| Socket        |  62.83  (Sum)  |
| Node          | 125.21  (Sum)  |
+--------------------------------+
```
Without turbo mode and fixed base frequency (2.3 GHz). From 1-14 threads is scaling within one memory domain and with nt=28 is the node result:
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	13.35	9.76	15.63	12.96	16.19	14.55	15.84	15.09
2	26.68	19.12	30.45	25.14	31.01	28.36	30.50	29.04
3	39.95	30.62	41.42	37.04	41.94	39.39	42.03	40.64
4	45.62	38.64	47.25	43.73	48.06	46.24	48.63	47.35
5	45.69	47.31	50.43	48.23	51.67	50.15	52.77	51.64
6	46.08	54.28	51.90	50.18	53.70	52.44	54.55	53.81
7	45.89	59.70	51.59	50.30	54.60	53.91	55.44	55.35
8	45.84	61.21	51.89	50.47	55.26	54.25	56.14	55.83
9	46.15	62.29	51.83	50.56	55.56	54.74	55.96	56.16
10	45.97	62.42	51.51	50.95	55.67	55.05	56.09	56.05
11	46.08	62.41	52.12	50.03	55.75	55.70	55.96	56.33
12	46.03	62.53	52.09	50.59	55.58	55.25	55.68	56.06
13	46.15	62.68	51.98	50.13	55.14	55.09	55.49	55.90
14	45.80	62.86	51.86	50.34	55.05	54.88	54.75	55.45
28	92.04	125.51	103.26	101.31	109.70	109.12	110.57	110.67
```

With turbo mode enabled. From 1-14 threads is scaling within one memory domain and with nt=28 is the node result:
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	19.04	10.35	17.27	13.95	17.68	15.78	17.75	16.73
2	37.36	20.26	32.40	26.97	29.59	29.43	29.32	30.26
3	45.74	30.01	43.61	38.65	42.79	41.22	43.21	42.28
4	45.72	39.78	48.24	44.75	48.85	47.01	49.59	48.12
5	45.66	48.56	50.89	48.81	52.24	50.92	53.21	52.11
6	46.17	55.77	51.53	50.44	53.80	53.15	54.90	54.04
7	46.08	60.15	51.79	50.48	54.71	54.22	55.51	55.36
8	46.36	61.63	51.88	51.20	55.32	54.68	56.09	55.71
9	46.10	62.15	51.82	50.41	55.05	55.00	55.92	55.96
10	46.23	62.02	52.14	50.46	55.68	55.27	56.20	56.10
11	45.87	62.53	51.63	50.63	55.39	55.12	55.68	55.90
12	46.15	62.24	52.06	50.27	55.46	55.25	55.54	55.88
13	45.73	62.64	51.65	50.05	55.23	54.84	55.56	55.54
14	46.14	62.83	51.88	49.70	55.03	54.76	55.21	55.41
28	91.92	125.21	103.64	100.09	109.30	109.35	109.95	111.14
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.3 GHz):
![Main memory bandwidth scaling Haswell without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/haswell-2S14C-noturbo.png)

With turbo mode enabled:
![Main memory bandwidth scaling Haswell with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/haswell-2S14C-turbo.png)
