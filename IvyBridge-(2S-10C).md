# System

* **Processor:** Intel(R) Xeon(R) CPU E5-2660 v2
* **Base frequency:** 2.2 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 1
* **Number of cores per socket:** 10
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState)  output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/ivybridge-2S10C-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/ivybridge-2S10C-turbo.json).

# Tool chain

```
+----------+-----------+
| Compiler | Intel icc |
|----------|-----------|
| Version  |  19.0.5   |
+----------+-----------+
```

Optimizing flags: ```-Ofast -xHost -qopt-streaming-stores=always -std=c99 -ffreestanding -qopenmp```

# Results

All results are in ```GB/s```. The table contains the scaling inside a memory domain (nt 1-10) and then one measurement for the complete system (nt 20).

Summary results without Turbo:
```
+-------------------------------+
| Single core   |  11.91  (Sum) |
| Memory domain |  47.01  (Sum) |
| Socket        |  47.01  (Sum) |
| Node          |  93.04  (Sum) |
+-------------------------------+
```

Summary results with Turbo:
```
+-------------------------------+
| Single core   |  15.45  (Sum) |
| Memory domain |  47.41  (Sum) |
| Socket        |  47.41  (Sum) |
| Node          |  94.20  (Sum) |
+-------------------------------+
```

Without turbo mode and fixed base frequency (2.2 GHz).
From 1-10 threads is scaling within one memory domain and with nt=20 is the node result:
```
#nt	Init	Sum 	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	4.11	11.91	5.64	8.02	7.42	9.88	8.98	11.29
2	8.06	22.56	11.00	15.18	14.49	18.77	17.52	21.41
3	11.91	32.42	16.17	22.10	21.16	27.21	25.32	30.59
4	15.61	39.32	21.00	28.04	27.49	33.86	32.09	37.09
5	19.20	43.64	25.58	33.39	32.49	38.06	37.25	40.25
6	22.61	45.87	29.62	36.91	36.81	40.12	39.99	41.60
7	25.72	46.62	33.21	39.20	39.12	41.01	40.95	41.97
8	28.70	47.01	35.83	40.27	40.15	41.33	41.14	41.95
9	31.24	46.88	37.54	40.36	40.38	41.18	41.00	41.87
10	33.00	46.71	38.11	40.65	39.98	40.98	40.54	41.62
20	68.11	93.04	77.79	81.06	81.10	81.92	82.02	83.43
```

With turbo mode enabled.
From 1-10 threads is scaling within one memory domain and with nt=20 is the node result:
```
#nt	Init	Sum 	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	4.94	15.45	6.75	10.46	9.01	12.89	11.00	14.64
2	9.41	27.58	12.76	18.91	16.93	23.00	20.41	25.95
3	13.49	36.66	18.15	26.19	23.83	31.47	28.24	34.74
4	17.57	42.36	23.39	32.27	30.26	37.10	34.97	39.36
5	21.41	45.50	28.15	36.79	35.29	39.65	39.25	41.47
6	25.23	46.99	32.47	39.44	38.80	41.00	41.29	42.16
7	28.86	47.34	35.95	40.29	40.48	41.22	41.82	42.33
8	32.63	47.60	38.13	41.01	41.25	41.51	41.98	42.61
9	35.16	47.47	39.28	40.96	41.16	41.54	41.88	42.32
10	37.72	47.41	39.50	40.93	40.78	41.21	41.34	42.13
20	78.60	94.20	80.27	81.50	82.43	82.64	83.64	84.27
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.2 GHz):
![Main memory bandwidth scaling IvyBridge without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/ivybridge-2S10C-noturbo.png)

With turbo mode enabled:
![Main memory bandwidth scaling IvyBridge with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/ivybridge-2S10C-turbo.png)
