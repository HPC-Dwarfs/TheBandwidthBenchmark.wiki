# System

* **Processor:** Fujitsu A64FX FX700
* **Base frequency:** 1.8 GHz
* **Number of sockets:** 1
* **Number of memory domains per socket:** 4
* **Number of cores per socket:** 48
* **Number of HWThreads per core:** 1
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** NA

# Tool chain

```
+----------+----------------------------+
| Compiler | fcc (FCC)                  |
|----------|----------------------------|
| Version  |  fcc (FCC) 4.5.0 20210304  |
+----------+----------------------------+
```

Optimizing flags: ```-std=c99 -Kfast -Kopenmp -Klargepage -Kocl ```

# Results

All results are in ```GB/s```.

Summary results:
```
+----------------------------------------------------+
| Single core   |  	75.86 (SDaxpy)               |
| Memory domain |  	208.18 (Update with 8 cores) |
| Socket        |  	851.90 (Sum with 8 cores)    |
| Node          |  	851.90 (Sum with 8 cores)    |
+----------------------------------------------------+
```

Results for scaling within a memory domain:
```
#nt	Init	Sum	Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	29.45	46.08	48.57	66.69	59.13	74.01	64.06	75.86
2	58.17	91.46	93.44	117.02	115.21	142.67	123.43	149.46
3	78.03	132.49	123.37	156.33	144.29	186.50	154.53	192.57
4	93.72	161.07	133.03	184.43	149.53	200.67	157.02	199.16
5	100.77	176.38	134.48	198.71	150.26	205.00	159.99	200.75
6	104.03	183.04	134.32	207.22	147.75	206.57	157.21	198.42
7	103.94	186.07	134.15	202.39	147.29	200.84	157.27	197.85
8	103.73	186.51	133.18	208.18	146.40	200.35	155.13	195.25
9	102.60	187.05	134.42	204.82	148.39	202.44	158.12	198.00
10	103.51	189.22	135.76	207.34	149.83	204.03	160.18	200.85
11	103.22	187.62	135.49	206.88	149.28	203.35	159.13	199.43
12	102.82	185.05	133.65	205.55	146.98	200.59	156.09	195.79

```

Results for scaling across  memory domains. Shown are the results for the number of memory domains used (nm) with columns number of cores used per memory domain.

Init:
```
#nm	1	2	3	4
1	29.45	59.19	88.69	118.43
2	58.17	117.14	175.71	233.94
3	78.03	159.31	232.95	317.77
4	93.72	193.98	290.44	386.14
5	100.77	204.77	307.37	408.00
6	104.03	208.63	312.56	415.76
7	103.94	207.56	312.68	416.61
8	103.73	207.84	312.68	416.25
9	102.60	206.06	309.02	411.70
10	103.51	207.44	311.34	414.40
11	103.22	206.82	310.81	413.88
12	102.82	206.21	309.89	413.27

```

Sum:
```
#nm	1	2	3	4
1	46.08	94.60	141.59	188.54
2	91.46	185.59	276.97	368.28
3	132.49	277.06	363.44	541.68
4	161.07	362.10	535.10	699.89
5	176.38	411.44	607.59	795.02
6	183.04	432.00	605.19	831.13
7	186.07	423.30	622.78	820.30
8	186.51	441.96	656.53	851.90
9	187.05	437.46	644.17	837.78
10	189.22	439.66	647.66	840.21
11	187.62	438.58	646.17	842.53
12	185.05	437.62	647.15	842.08

```

Copy
```
#nm	1	2	3	4
1	48.57	98.08	147.11	195.83
2	93.44	189.87	284.36	378.35
3	123.37	256.69	344.64	512.18
4	133.03	279.45	415.20	550.64
5	134.48	279.35	417.88	549.44
6	134.32	281.59	421.77	562.71
7	134.15	280.89	422.10	562.05
8	133.18	280.63	421.22	560.52
9	134.42	280.61	421.72	559.71
10	135.76	281.48	422.35	562.05
11	135.49	280.44	421.32	559.35
12	133.65	280.88	421.16	561.04

```

Update
```
#nm	1	2	3	4
1	66.69	134.56	201.80	268.79
2	117.02	237.81	356.89	475.29
3	156.33	320.23	399.52	641.68
4	184.43	382.48	572.77	761.38
5	198.71	405.59	606.07	806.03
6	207.22	417.88	582.17	828.35
7	202.39	406.17	607.24	808.80
8	208.18	416.88	626.95	832.88
9	204.82	410.38	614.90	817.57
10	207.34	414.44	621.95	826.89
11	206.88	413.40	619.93	825.43
12	205.55	411.28	618.24	820.54

```

Triad
```
#nm	1	2	3	4
1	59.13	119.07	178.65	237.89
2	115.21	235.23	352.70	469.22
3	144.29	312.13	416.85	621.89
4	149.53	316.23	467.18	619.16
5	150.26	317.26	471.82	621.18
6	147.75	317.72	476.66	630.54
7	147.29	316.69	474.67	629.40
8	146.40	317.48	475.67	631.21
9	148.39	316.92	475.09	629.86
10	149.83	316.93	474.84	630.32
11	149.28	316.65	474.13	629.58
12	146.98	316.29	474.43	630.18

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
