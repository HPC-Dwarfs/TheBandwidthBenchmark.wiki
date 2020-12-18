# System

* **Processor:** Intel(R) Xeon(R) Gold 6148
* **Base frequency:** 2.4 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 1
* **Number of cores per socket:** 20
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/skylake-2S20C-snc-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/skylake-2S20C-snc-turbo.json).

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
| Single core   |  18.53 (SDaxpy) |
| Memory domain |   60.38 (Sum)   |
| Socket        |  116.62 (Sum)   |
| Node          |  231.05 (Sum)   |
+---------------------------------+
```

Summary results with Turbo:
```
+--------------------------------+
| Single core   |  20.09  (Init) |
| Memory domain |  60.24  (Sum)  |
| Socket        | 117.06  (Sum)  |
| Node          | 232.13  (Sum)  |
+--------------------------------+
```

The table contains the scaling inside a memory domain (nt 1-10) and then scaling across memory domains (nt 20, 30, 40).
Without turbo mode and fixed base frequency (2.4 GHz):
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	7.32	14.74	10.49	15.63	13.53	17.87	15.24	18.53
2	14.62	28.64	20.72	30.70	26.48	34.45	29.69	35.67
3	21.84	40.69	30.59	42.51	38.74	46.81	42.68	47.24
4	28.92	50.52	39.99	49.01	47.04	51.18	48.81	50.97
5	35.98	56.56	46.18	52.18	49.95	52.38	50.80	51.91
6	42.66	59.08	49.00	52.86	50.82	52.26	51.07	51.82
7	47.73	59.84	50.26	52.06	50.94	52.13	50.99	51.68
8	47.99	60.38	50.35	52.12	50.72	51.82	50.68	51.55
9	46.99	59.73	49.97	51.39	50.46	51.55	50.55	51.29
10	45.92	59.26	49.90	50.96	50.33	51.16	50.42	51.04
20	89.50	116.62	97.91	100.58	98.16	100.13	97.82	99.29
30	133.55	175.20	146.74	152.23	146.75	149.71	146.24	148.65
40	165.34	231.05	194.98	203.32	195.34	199.01	194.05	197.37
```

With turbo mode:
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	7.72	15.76	11.03	17.17	14.35	19.39	16.22	20.09
2	15.28	30.02	21.58	33.07	27.75	36.75	31.23	37.88
3	22.90	42.39	31.86	45.20	40.42	48.17	44.18	48.27
4	30.07	51.31	41.07	50.13	47.59	51.30	49.05	51.20
5	36.67	57.19	46.64	53.02	50.22	52.66	50.96	52.19
6	44.25	59.29	49.31	53.15	50.98	52.64	51.17	52.12
7	48.04	60.06	50.28	52.46	50.92	52.22	50.91	51.78
8	48.21	60.24	50.20	51.57	50.36	51.59	50.35	51.29
9	46.54	59.69	50.03	51.31	50.30	51.46	50.51	51.28
10	45.67	59.22	49.65	50.79	50.17	51.10	50.24	51.05
20	89.77	117.06	97.70	101.22	98.35	100.47	97.93	99.66
30	133.42	174.54	146.90	152.51	146.82	149.19	146.50	148.56
40	164.47	232.13	194.47	204.32	195.31	199.64	194.48	197.53
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.4 GHz):
![Main memory bandwidth scaling SkyLake SNC without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/skylake-SNC-2S20C-noturbo.png)

With turbo mode:
![Main memory bandwidth scaling SkyLake SNC with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/skylake-SNC-2S20C-turbo.png)
