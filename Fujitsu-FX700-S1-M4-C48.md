# System

* **Processor:** Fujitsu A64FX FX700
* **Base frequency:** 1.8 GHz
* **Number of sockets:** 1
* **Number of memory domains per socket:** 4
* **Number of cores per socket:** 48
* **Number of HWThreads per core:** 1
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:**  NA

# Tool chain

```
+----------+----------------------------------------------+
| Compiler | gcc (GCC)                                    |
|----------|----------------------------------------------|
| Version  |  gcc (GCC) 8.3.1 20191121 (Red Hat 8.3.1-5)  |
+----------+----------------------------------------------+
```

Optimizing flags: ```-msve-vector-bits=512 -march=armv8.2-a+sve -Ofast -ffreestanding -std=c99 -fopenmp```

Please note that on this test system only gcc was available.
This compiler cannot yet make use of the SVE instructions as well as cacheline zero.

# Results

All results are in ```GB/s```.

Summary results:
```
+------------------------------------------------+
| Single core   |  55.59 (Daxpy)                 |
| Memory domain |  207.84 (Update with 12 cores) |
| Socket        |  833.48 (Update with 12 cores) |
| Node          |  833.48 (Update with 12 cores) |
+------------------------------------------------+
```

Results for scaling within a memory domain:
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	25.33	12.25	39.29	48.97	45.32	55.59	46.09	54.51
2	49.35	24.48	74.01	92.67	86.12	104.23	88.10	104.11
3	67.71	36.63	101.94	125.71	119.61	143.65	125.05	147.09
4	81.29	48.76	122.05	150.91	140.12	173.52	147.44	178.93
5	90.95	60.95	132.07	170.35	145.83	192.94	153.04	192.69
6	98.35	73.08	135.74	185.87	148.88	202.11	156.94	198.44
7	101.04	84.62	136.67	194.56	149.00	203.46	156.79	196.72
8	103.42	97.08	137.80	202.83	150.44	204.63	159.09	199.78
9	103.00	108.81	137.20	205.34	149.78	203.00	157.64	197.84
10	103.45	121.29	137.92	207.15	151.30	203.66	159.00	200.01
11	102.94	132.39	137.78	206.15	151.19	203.17	158.94	199.62
12	103.46	145.13	137.86	207.84	152.31	203.28	159.82	200.78

```

Results for scaling across  memory domains. Shown are the results for the number of memory domains used (nm) with columns number of cores used per memory domain.

Init:
```
#nm	1	2	3	4
1	25.33	50.60	75.92	101.14
2	49.35	98.57	147.98	197.04
3	67.71	136.08	201.21	271.76
4	81.29	163.17	244.33	326.55
5	90.95	182.34	273.41	366.07
6	98.35	196.63	292.72	393.78
7	101.04	202.24	305.24	406.45
8	103.42	207.28	310.92	409.94
9	103.00	206.96	310.44	413.18
10	103.45	207.58	311.27	415.35
11	102.94	206.65	310.28	413.83
12	103.46	207.60	311.73	416.00

```

Sum:
```
#nm	1	2	3	4
1	12.25	24.48	36.72	48.99
2	24.48	48.92	73.36	97.69
3	36.63	73.33	108.95	146.44
4	48.76	97.63	146.44	195.15
5	60.95	122.17	182.79	243.65
6	73.08	146.37	217.75	292.18
7	84.62	169.32	253.37	339.31
8	97.08	193.72	289.40	390.97
9	108.81	217.23	326.18	433.23
10	121.29	242.20	364.37	483.98
11	132.39	264.12	400.04	530.54
12	145.13	289.10	434.92	568.33

```

Copy
```
#nm	1	2	3	4
1	39.29	78.50	117.49	156.54
2	74.01	148.38	222.62	296.32
3	101.94	204.59	296.25	408.58
4	122.05	244.23	366.37	490.79
5	132.07	264.89	396.91	532.63
6	135.74	271.90	405.30	544.96
7	136.67	273.86	410.26	548.56
8	137.80	275.87	414.48	552.56
9	137.20	275.06	410.71	551.12
10	137.92	276.91	415.12	551.67
11	137.78	276.58	414.87	551.94
12	137.86	276.49	414.85	551.80

```

Update
```
#nm	1	2	3	4
1	48.97	97.79	146.55	195.07
2	92.67	185.29	278.00	370.55
3	125.71	252.45	370.16	504.45
4	150.91	302.91	453.86	610.38
5	170.35	341.24	513.54	691.04
6	185.87	372.35	556.45	756.46
7	194.56	389.37	589.39	789.05
8	202.83	407.21	613.23	808.15
9	205.34	409.32	618.56	825.39
10	207.15	414.80	622.97	831.23
11	206.15	413.79	621.44	828.71
12	207.84	416.31	624.91	833.48

```

Triad
```
#nm	1	2	3	4
1	45.32	90.53	135.53	180.36
2	86.12	172.35	257.75	343.48
3	119.61	239.12	343.49	476.67
4	140.12	279.10	418.77	556.65
5	145.83	290.24	433.52	577.24
6	148.88	296.11	437.84	586.04
7	149.00	297.18	444.97	590.52
8	150.44	299.58	447.99	596.62
9	149.78	299.02	446.37	590.82
10	151.30	301.50	451.66	600.71
11	151.19	301.21	452.08	600.28
12	152.31	302.35	451.13	601.81

```

# Scaling

Memory bandwidth scaling within one memory domain:
![Main memory bandwidth scaling plot](figures/FX700-S4-M1-C12-scaling.png)

The following plots illustrate the the performance scaling over multiple memory domains using different number of cores per memory domain.

Memory bandwidth scaling across memory domains for init:
![Memory domain scaling plot](figures/FX700-S4-M1-C12-domainsInit.png)

Memory bandwidth scaling across memory domains for sum
![Memory domain scaling plot](figures/FX700-S4-M1-C12-domainsSum.png)

Memory bandwidth scaling across memory domains for copy
![Memory domain scaling plot](figures/FX700-S4-M1-C12-domainsCopy.png)

Memory bandwidth scaling across memory domains for update
![Memory domain scaling plot](figures/FX700-S4-M1-C12-domainsUpdate.png)

Memory bandwidth scaling across memory domains for Triad
![Memory domain scaling plot](figures/FX700-S4-M1-C12-domainsTriad.png)
