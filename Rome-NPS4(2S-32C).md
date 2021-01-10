# System

* **Processor:** AMD EPYC 7502 32-Core Processor
* **Base frequency:** 2.5 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 4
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
| Single core   |  35.97 (Triad) |
| Memory domain |  38.16 (Copy)  |
| Socket        | 152.72 (Update) |
| Node          | 317.01 (Update)  |
+--------------------------------+
```
Wit fixed base frequency (2.5 GHz).
From 1-8 threads is scaling within one memory domain and with nt=16,24,32,40,48,56,64 across memory domains:
```
#nt	Init	Sum  	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	23.43	8.24	33.47	32.73	35.97	35.71	35.38	35.03
2	23.41	16.47	40.64	41.73	41.23	40.00	40.52	39.60
3	23.27	24.56	40.53	39.76	39.66	38.19	38.69	37.89
4	23.43	32.06	40.16	39.16	38.81	37.41	37.78	36.87
5	23.44	37.08	39.79	39.07	38.49	37.08	37.53	36.63
6	23.44	36.30	39.20	38.66	37.74	36.39	36.89	35.91
7	23.44	36.41	38.70	38.00	37.08	35.82	36.33	35.39
8	23.45	36.87	38.16	37.41	36.43	35.06	35.59	34.74
16	46.89	73.79	76.47	75.26	73.16	70.55	71.33	69.44
24	70.33	110.42	114.37	113.66	109.17	105.14	106.65	103.76
32	93.74	146.81	151.87	152.72	145.20	139.93	141.94	138.00
40	117.11	182.77	189.91	192.65	181.52	174.74	177.37	172.63
48	140.51	215.71	227.57	233.25	218.19	209.94	212.67	206.99
56	163.96	257.64	265.94	274.82	254.41	244.66	248.09	241.18
64	187.32	292.66	303.61	317.01	291.09	279.32	283.28	275.34
```

# Scaling

Memory bandwidth scaling within memory domain.

With fixed base frequency (2.5 GHz):
![Main memory bandwidth scaling Rome](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/rome-NPS4-2S32C-noturbo.png)
