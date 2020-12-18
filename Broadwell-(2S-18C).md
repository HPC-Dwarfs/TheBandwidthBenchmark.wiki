# System


* **Processor:** Intel(R) Xeon(R) CPU E5-2695 v3
* **Base frequency:** 2.3 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 1
* **Number of cores per socket:** 14
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/broadwell-2S14C-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/broadwell-2S14C-turbo.json).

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
| Single core   |  16.33 (Copy)  |
| Memory domain |  68.52 (Sum)   |
| Socket        |  68.52 (Sum)   |
| Node          | 135.28 (Sum)   |
+--------------------------------+
```

Summary results with Turbo:
```
+--------------------------------+
| Single core   |  19.24  (Copy) |
| Memory domain |  68.46  (Sum)  |
| Socket        |  68.46  (Sum)  |
| Node          | 135.43  (Sum)  |
+--------------------------------+
```
Without turbo mode and fixed base frequency (2.3 GHz).
From 1-18 threads is scaling within one memory domain and with nt=36 on the node.
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	13.32	11.10	16.33	13.10	15.31	14.06	14.25	13.44
2	26.63	21.82	31.94	25.70	29.25	27.17	27.08	25.99
3	39.82	31.64	46.28	38.34	41.37	39.02	38.33	37.46
4	52.80	40.35	54.47	48.39	49.95	48.83	47.15	46.60
5	57.75	48.38	58.23	54.33	54.78	54.77	52.84	52.62
6	57.49	56.38	59.39	58.30	58.05	58.43	56.89	56.77
7	57.34	62.34	59.41	59.71	59.99	60.80	59.34	59.64
8	57.16	66.34	59.48	59.56	60.99	61.68	60.81	61.12
9	56.89	68.43	59.32	59.26	61.63	62.66	61.74	61.99
10	56.66	68.52	59.12	59.19	62.08	62.92	62.07	62.59
11	56.33	68.16	59.16	58.81	62.40	63.31	62.78	63.22
12	55.96	68.26	59.13	58.96	62.73	63.58	63.18	63.67
13	55.75	68.24	58.77	58.69	62.75	63.53	63.22	63.74
14	55.34	68.07	58.74	58.69	62.86	63.70	63.46	63.84
15	54.83	68.17	58.65	58.25	62.83	63.47	63.45	63.74
16	54.57	67.87	58.49	58.32	62.71	63.31	63.35	63.58
17	54.17	67.93	58.36	58.08	62.68	63.37	63.37	63.54
18	53.22	67.97	58.15	58.12	62.47	63.14	63.16	63.39
36	84.35	135.28	116.62	117.60	125.81	125.92	127.20	126.88
```

With turbo mode enabled.
From 1-18 threads is scaling within one memory domain and with nt=36 on the node.
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	20.69	12.42	19.24	14.70	17.53	16.00	16.65	15.70
2	40.43	24.14	34.80	28.47	32.34	30.79	29.55	29.28
3	55.94	34.55	50.34	41.77	45.87	43.24	42.98	42.35
4	57.38	44.34	57.25	51.45	54.14	53.33	52.43	52.12
5	56.92	51.77	58.48	56.01	55.65	56.06	54.64	54.66
6	57.05	59.22	59.05	58.76	58.49	58.76	58.16	58.33
7	56.80	63.94	59.00	59.23	59.82	60.70	59.81	60.13
8	56.67	67.17	59.00	59.26	60.66	61.88	60.70	61.28
9	56.84	68.28	59.49	59.04	61.34	62.37	61.49	62.09
10	56.60	68.40	59.45	59.30	62.37	63.20	62.53	63.35
11	56.10	68.35	59.18	59.38	62.54	63.58	62.88	63.52
12	55.81	68.23	59.16	58.71	62.81	63.55	63.25	63.76
13	55.71	68.06	58.99	58.48	62.90	63.66	63.37	63.87
14	55.14	68.15	59.01	58.82	62.91	63.74	63.39	64.02
15	54.71	68.46	58.87	58.40	62.97	63.66	63.51	63.98
16	54.48	68.10	58.42	58.40	62.72	63.49	63.50	63.70
17	54.12	68.09	58.44	58.24	62.68	63.41	63.32	63.69
18	53.00	67.99	58.12	58.18	62.56	63.10	63.33	63.55
36	84.09	135.43	116.74	118.40	125.94	126.07	127.27	127.37
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.3 GHz):
![Main memory bandwidth scaling Broadwell without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/broadwell-2S14C-noturbo.png)

With turbo mode enabled:
![Main memory bandwidth scaling Broadwell with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/broadwell-2S14C-turbo.png)
