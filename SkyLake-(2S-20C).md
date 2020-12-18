# System

* **Processor:** Intel(R) Xeon(R) Gold 6148
* **Base frequency:** 2.4 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 1
* **Number of cores per socket:** 20
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/skylake-2S20C-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/skylake-2S20C-turbo.json).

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
+---------------------------------+
| Single core   |  17.64 (SDaxpy) |
| Memory domain |  115.08 (Sum)   |
| Socket        |  115.08 (Sum)   |
| Node          |  222.81 (Sum)   |
+---------------------------------+
```

Summary results with Turbo:
```
+--------------------------------+
| Single core   |  19.09  (Init) |
| Memory domain | 115.23  (Sum)  |
| Socket        | 115.23  (Sum)  |
| Node          | 224.80  (Sum)  |
+--------------------------------+
```

The table contains the scaling inside a memory domain (nt 1-20) and then one measurement for the complete system (nt 40).
Without turbo mode and fixed base frequency (2.4 GHz):
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	7.01	12.80	9.95	14.92	12.84	16.97	14.48	17.64
2	14.00	25.50	19.78	29.54	25.32	33.13	28.53	34.48
3	21.06	38.00	29.41	43.81	37.69	49.24	42.33	50.96
4	28.01	50.24	38.90	57.03	49.53	64.30	55.52	66.26
5	34.94	61.51	48.25	69.78	61.38	77.83	68.50	80.07
6	41.49	73.06	57.43	82.06	72.47	87.32	80.59	88.73
7	48.52	82.41	66.51	89.61	82.76	92.92	88.40	93.60
8	55.24	92.04	75.31	94.27	88.55	96.12	92.94	96.67
9	61.79	99.13	82.23	96.08	92.42	97.67	95.64	98.20
10	68.21	104.64	86.81	98.24	94.98	98.46	97.13	98.78
11	74.21	109.23	89.97	99.44	97.06	100.31	98.17	99.87
12	80.28	112.32	92.84	98.73	97.16	99.42	97.67	98.73
13	84.14	114.03	93.61	98.90	97.34	99.61	97.64	98.52
14	85.24	115.08	94.81	98.01	97.55	99.26	97.26	98.10
15	85.37	114.71	93.83	97.40	96.97	98.51	96.70	97.51
16	85.06	114.29	94.67	97.24	97.27	98.45	96.85	97.81
17	84.84	113.12	94.30	96.25	96.96	97.88	96.58	97.32
18	84.72	113.32	93.98	95.61	96.48	97.40	96.51	96.80
19	83.96	112.79	94.05	95.80	96.34	97.34	96.52	97.01
20	83.81	112.30	93.78	95.66	96.51	97.55	96.59	97.00
40	150.66	222.81	184.74	193.10	191.21	194.14	191.31	193.02
```

With turbo mode:
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	7.27	13.82	10.32	16.29	13.48	18.54	15.29	19.09
2	14.39	26.66	20.29	31.85	26.28	35.61	29.78	36.81
3	21.64	39.70	30.25	47.22	39.15	52.75	44.24	54.45
4	28.52	51.61	39.65	60.70	51.01	68.22	57.47	70.09
5	35.57	64.41	49.35	74.52	63.37	82.02	71.19	83.93
6	42.18	75.51	58.54	85.64	74.63	89.09	82.74	90.14
7	48.82	85.50	67.51	92.10	84.36	94.26	89.69	94.99
8	54.56	94.11	76.04	95.13	89.30	96.38	93.53	97.37
9	64.10	101.46	82.44	98.13	93.13	99.13	96.43	99.11
10	70.40	106.31	86.79	99.32	95.46	99.99	97.55	99.63
11	76.74	110.03	89.92	99.57	96.98	100.24	98.06	99.83
12	81.49	111.91	91.99	99.69	97.19	99.90	97.57	99.10
13	84.82	114.75	93.94	99.16	97.49	99.77	97.63	98.99
14	85.80	114.90	94.57	98.85	97.46	99.63	97.48	98.63
15	85.30	115.23	94.76	98.71	97.07	99.01	96.68	98.20
16	84.67	113.78	94.19	97.01	96.60	98.33	96.27	97.36
17	84.96	113.91	94.07	97.30	96.82	98.44	97.03	97.81
18	84.61	113.51	94.48	96.59	96.37	97.88	96.59	97.54
19	84.48	113.55	93.99	96.80	96.42	97.82	96.54	97.38
20	83.80	113.02	93.75	96.42	96.20	97.74	96.42	97.28
40	150.69	224.80	186.68	195.83	192.62	195.54	192.50	194.56
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.4 GHz):
![Main memory bandwidth scaling SkyLake without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/skylake-2S20C-noturbo.png)

With turbo mode:
![Main memory bandwidth scaling SkyLake with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/skylake-2S20C-turbo.png)
