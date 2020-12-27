# System

* **Processor:** Intel(R) Xeon(R) CPU E5-2680
* **Base frequency:** 2.7 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 1
* **Number of cores per socket:** 8
* **Number of HWThreads per core:** 2
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/sandyBridge-2S8C-noturbo.json)/[turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/sandyBridge-2S8C-turbo.json).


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
| Single core   |  13.86 (SDaxpy) |
| Memory domain |  44.32 (Sum)    |
| Socket        |  44.43 (Sum)    |
| Node          |  89.41 (Sum)    |
+---------------------------------+
```

Summary results with Turbo:
```
+----------------------------------+
| Single core   |  21.05  (SDaxpy) |
| Memory domain |  45.93  (Sum)    |
| Socket        |  45.93  (Sum)    |
| Node          |  92.22  (Sum)    |
+----------------------------------+
```

Without turbo mode and fixed base frequency (2.7 GHz).
From 1-8 threads is scaling within one memory domain and with nt=16 is the node result:
```
#nt	Init	Sum 	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	5.47	13.10	7.36	9.44	10.17	11.78	12.32	13.86
2	10.83	24.98	14.21	18.29	18.44	22.56	22.29	26.44
3	16.05	35.14	20.74	26.51	26.50	31.93	31.20	35.85
4	21.12	41.67	26.66	32.50	32.94	36.18	36.67	38.22
5	26.09	44.38	31.80	36.69	36.17	38.50	37.23	38.77
6	30.79	44.56	34.93	38.29	36.74	38.79	36.99	38.49
7	35.01	44.48	35.94	38.95	36.60	38.56	36.87	38.37
8	37.77	44.32	36.13	38.85	36.35	38.12	37.22	38.32
16	79.42	89.41	74.12	78.61	73.76	77.08	74.19	76.81
```

With turbo mode enabled.
From 1-8 threads is scaling within one memory domain and with nt=16 is the node result:
```
#nt	Init	Sum 	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	7.18	17.15	9.22	11.68	11.95	14.52	14.58	17.17
2	12.37	28.35	16.11	22.41	21.02	27.23	25.42	31.60
3	18.11	38.85	23.09	31.28	29.47	35.58	34.45	38.33
4	23.30	44.09	29.17	35.86	35.55	38.55	38.47	39.73
5	28.72	45.88	33.98	38.84	37.43	39.52	38.11	39.76
6	33.71	45.66	36.24	39.48	37.42	39.28	37.72	39.21
7	37.92	45.50	37.09	39.57	37.31	39.36	37.52	39.21
8	44.54	45.93	37.36	39.48	37.83	38.96	37.99	39.02
16	87.56	92.22	76.31	79.88	75.54	78.39	76.07	78.37
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.7 GHz):
![Main memory bandwidth scaling SandyBRidge without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/sandybridge-2S8C-noturbo.png)

With turbo mode enabled:
![Main memory bandwidth scaling SandyBRidge with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/sandybridge-2S8C-turbo.png)
