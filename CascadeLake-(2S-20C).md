# System

* **Processor:** Intel(R) Xeon(R) Gold 6248
* **Base frequency:** 2.5 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 1
* **Number of cores per socket:** 20
* **Number of HWThreads per core:** 2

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
| Single core   |  16.24 (SDaxpy) |
| Memory domain | 119.02 (Sum)    |
| Socket        | 119.02 (Sum)    |
| Node          | 220.75 (Sum)    |
+---------------------------------+
```

Summary results with Turbo:
```
+---------------------------------+
| Single core   |  17.12 (SDaxpy) |
| Memory domain | 119.62 (Sum)    |
| Socket        | 119.62 (Sum)    |
| Node          | 222.24 (Sum)    |
+---------------------------------+
```

Without turbo mode and fixed base frequency (2.5 GHz).
The table contains the scaling inside a memory domain (nt 1-20) and then one measurement for the complete system (nt 40):
```
#nt	Init	Sum 	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	6.87	10.41	9.60	13.77	12.30	15.86	13.70	16.24
2	13.75	20.89	19.07	27.51	24.41	31.03	27.18	32.01
3	20.63	32.27	28.41	41.35	36.18	46.42	40.19	47.59
4	27.41	44.57	37.54	53.86	47.47	60.14	52.47	61.85
5	34.08	57.59	46.42	65.74	58.15	71.52	63.71	73.15
6	40.85	70.53	54.81	75.87	67.54	80.04	73.23	80.81
7	47.48	82.06	62.52	82.68	76.01	85.80	81.19	86.29
8	54.07	91.76	69.63	86.55	83.10	90.18	87.73	90.99
9	60.53	100.03	75.66	89.75	87.86	93.37	91.48	94.00
10	66.83	107.08	81.07	92.95	91.44	95.86	93.95	95.74
11	72.86	112.54	85.40	95.11	93.60	96.94	95.12	96.24
12	77.21	116.42	89.08	96.44	95.52	97.52	95.65	96.48
13	79.29	118.63	91.28	97.23	95.75	97.32	95.61	96.04
14	80.48	119.02	92.62	97.61	95.81	96.84	95.11	95.41
15	81.06	118.19	93.18	97.53	95.55	96.40	94.94	95.12
16	81.29	116.88	93.38	97.39	95.16	95.90	94.78	94.60
17	81.65	114.98	93.45	97.15	94.94	95.59	94.52	94.27
18	81.66	113.15	93.41	96.88	94.79	95.20	94.51	93.80
19	81.60	112.28	93.21	96.58	94.54	94.94	94.38	93.71
20	81.48	110.70	92.87	96.29	94.53	95.01	94.47	93.90
40	157.56	220.75	184.62	195.14	188.40	189.46	188.52	187.54
```

Without turbo mode and fixed base frequency (2.5 GHz).
The table contains the scaling inside a memory domain (nt 1-20) and then one measurement for the complete system (nt 40):
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	7.20	11.00	10.04	14.69	12.80	16.90	14.31	17.12
2	14.30	21.77	19.74	29.25	25.46	33.26	28.51	34.21
3	21.59	33.84	29.53	44.42	37.52	49.34	41.56	50.09
4	28.38	46.55	38.67	57.14	48.97	63.45	54.19	65.00
5	35.47	60.55	48.00	69.67	60.32	75.40	66.23	76.76
6	42.53	73.74	56.53	80.03	69.55	82.89	75.34	83.00
7	49.35	84.98	64.32	85.64	77.96	87.64	82.87	87.69
8	56.20	94.38	71.28	88.26	84.08	91.11	88.31	91.73
9	62.84	102.52	77.18	91.42	88.92	94.28	92.23	94.79
10	69.41	109.03	82.23	94.15	92.32	96.49	94.53	96.34
11	75.14	114.20	86.47	96.03	94.50	97.49	95.57	96.77
12	77.79	116.92	89.12	96.70	95.23	97.31	95.45	96.20
13	79.89	119.09	91.51	97.56	95.99	97.56	95.56	96.25
14	80.80	119.62	92.63	97.98	95.75	97.05	95.17	95.53
15	81.21	118.12	93.12	97.74	95.52	96.62	94.85	95.16
16	81.04	116.15	92.95	97.17	94.60	95.48	94.05	94.17
17	81.47	115.17	93.41	97.42	94.90	95.44	94.31	94.20
18	81.43	112.80	93.08	96.95	94.72	95.22	94.25	93.86
19	81.60	111.84	92.90	96.71	94.44	94.84	94.23	93.57
20	81.45	111.99	92.75	96.42	94.43	94.82	94.36	93.77
40	158.03	222.24	184.20	195.21	188.10	189.48	188.46	187.13
```

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.5 GHz):
![Main memory bandwidth scaling CascadeLake without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/cascadeLake-2S20C-noturbo.png)

With turbo mode:
![Main memory bandwidth scaling CascadeLake with turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/cascadeLake-2S20C-turbo.png)
