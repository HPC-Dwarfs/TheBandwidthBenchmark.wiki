# System

* **Processor:** AMD EPYC 7502 32-Core Processor
* **Base frequency:** 2.5 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 2
* **Number of cores per socket:** 32
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** not available

# Tool chain

```
+----------+----------------+
| Compiler | AMD clang AOCC |
|----------|----------------|
| Version  |    10.0.0      |
+----------+----------------+
```

Optimizing flags: ```-Ofast -fnt-store=aggressive  -std=c99 -fopenmp```

# Results

All results are in ```GB/s```.
Frequency control was not available on this machine. Set to Performance govenor.

Summary results:
```
+--------------------------------+
| Single core   |  36.99 (Triad) |
| Memory domain |  69.53 (Copy)  |
| Socket        | 140.93 (Update)|
| Node          | 292.92 (Update)|
+--------------------------------+
```
Wit fixed base frequency (2.5 GHz).
From 1-16 threads is scaling within one memory domain and with nt=32,48,64 across memory domains:
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	23.40	8.30	33.02	32.37	36.99	36.17	36.92	35.87
2	23.43	16.50	42.94	43.88	47.07	44.83	45.86	43.10
3	23.27	24.59	43.32	43.46	47.01	44.20	44.98	42.70
4	23.41	32.52	43.97	44.17	46.71	43.70	44.63	42.31
5	23.41	36.98	43.57	44.10	46.34	43.49	44.37	42.09
6	23.44	36.33	43.77	44.59	45.92	42.95	43.82	41.59
7	23.44	36.70	43.79	44.47	45.30	42.28	43.30	41.02
8	23.44	38.29	43.91	44.58	45.44	42.17	43.32	40.89
9	26.37	42.06	48.21	48.45	49.26	46.00	47.17	44.54
10	29.30	46.66	51.63	51.70	52.98	49.69	51.10	48.24
11	32.22	50.40	55.09	55.06	56.32	53.13	54.61	51.66
12	35.16	54.00	58.20	58.07	59.41	56.27	57.73	54.71
13	38.08	57.67	61.07	60.65	62.34	59.25	60.74	57.65
14	41.00	60.77	63.99	63.40	64.86	61.69	63.25	60.24
15	43.92	64.33	66.66	65.75	67.32	64.22	65.80	62.79
16	46.85	67.91	69.53	69.32	69.64	66.78	68.21	65.26
32	93.69	135.42	138.03	140.93	138.55	132.30	135.41	129.85
48	140.43	202.45	208.06	216.24	208.04	198.46	203.08	194.56
64	187.19	271.12	274.59	292.92	277.79	264.85	271.27	259.72
```

# Scaling

Memory bandwidth scaling within memory domain.

With fixed base frequency (2.5 GHz):
![Main memory bandwidth scaling Rome](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/rome-NPS2-2S32C-noturbo.png)
