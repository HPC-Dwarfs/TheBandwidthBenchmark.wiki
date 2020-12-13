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

All results are in ```GB/s```. The table contains the scaling inside a memory domain (nt 1-20) and then one measurement for the complete system (nt 40).
Without turbo mode and fixed base frequency (2.5 GHz):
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

# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.5 GHz):
![Main memory bandwidth scaling IvyBridge without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/cascadeLake_2S20C-noturbo.png)
