# System

* **Processor:** AMD EPYC 7451 24-Core Processor
* **Base frequency:** 2.3 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 4
* **Number of cores per socket:** 24
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/naples-2S24C-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/naples-2S24C-turbo.json).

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
| Single core   |  36.75 (Init)  |
| Memory domain |  40.35 (Init)  |
| Socket        | 159.85 (Init)  |
| Node          | 316.61 (Init)  |
+--------------------------------+
```

Summary results with Turbo:
```
+--------------------------------+
| Single core   |  38.65  (Init) |
| Memory domain |  40.45  (Init) |
| Socket        | 160.31  (Init) |
| Node          | 317.21  (Init) |
+--------------------------------+
```
Without turbo mode and fixed base frequency (2.3 GHz).
From 1-6 threads is scaling within one memory domain and with nt=12,18,24,30,36,42,48 across memory domains:
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	36.75	20.32	24.57	26.24	28.12	24.84	27.63	26.73
2	38.49	34.39	33.43	33.88	31.18	29.73	30.25	29.76
3	38.43	35.55	34.46	34.32	29.52	29.50	28.80	28.65
4	39.55	37.88	35.32	35.55	32.87	32.84	31.84	31.83
5	40.08	38.31	35.18	35.38	33.86	33.96	32.82	32.83
6	40.35	38.92	35.02	35.21	34.50	34.65	33.06	33.12
12	80.45	77.78	70.12	71.06	69.08	69.33	65.32	66.27
18	120.32	116.37	104.54	107.44	103.33	103.72	97.78	99.06
24	159.85	155.25	139.53	144.33	137.99	137.66	129.90	131.95
30	198.58	192.70	172.97	180.29	171.57	171.55	162.23	164.16
36	237.76	231.53	206.26	217.62	205.98	205.66	195.16	197.45
42	277.33	267.88	239.71	254.82	240.47	239.42	224.70	229.94
48	316.61	307.19	271.79	294.87	275.11	274.14	258.01	262.92
```

With turbo mode enabled. From 1-6 threads is scaling within one memory domain and with nt=12,18,24,30,36,42,48 across memory domains:
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	38.65	23.48	26.28	27.31	27.82	28.25	29.27	28.85
2	38.49	36.09	34.14	34.71	31.52	30.53	30.69	30.22
3	38.37	35.86	34.54	34.54	29.98	29.80	29.49	28.87
4	39.56	37.99	35.36	35.59	33.07	32.93	32.29	31.94
5	40.12	38.37	35.25	35.50	34.03	34.03	33.07	32.96
6	40.45	38.97	35.06	35.29	34.69	34.75	33.46	33.28
12	80.67	77.87	70.17	71.14	69.31	69.49	65.53	66.53
18	120.62	116.56	104.68	107.73	103.74	103.81	98.05	99.40
24	160.31	155.42	139.69	144.74	138.63	138.12	131.01	132.71
30	199.41	192.90	173.10	181.26	171.89	172.25	163.12	164.93
36	238.26	231.48	206.66	219.12	206.83	205.85	196.46	197.83
42	278.30	268.19	239.95	255.82	240.69	239.37	224.83	230.26
48	317.21	307.84	272.37	296.62	274.54	273.72	258.05	261.65
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.3 GHz):
![Main memory bandwidth scaling Naples without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/naples-2S24C-noturbo.png)

With turbo mode enabled:
![Main memory bandwidth scaling Naples with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/naples-2S24C-turbo.png)
