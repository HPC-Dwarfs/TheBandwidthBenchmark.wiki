# System

* **Processor:** AMD Opteron(TM) Processor 6276
* **Base frequency:** 2.3 GHz
* **Number of sockets:** 2
* **Number of memory domains per socket:** 2
* **Number of cores per socket:** 16
* **Number of HWThreads per core:** 1
* **[MachineState](https://github.com/RRZE-HPC/MachineState) output:** [noturbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/mstate/interlagos-2S16C-noturbo.json).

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
| Single core   |   9.84 (Copy)  |
| Memory domain |  16.88 (Sum)   |
| Socket        |  33.78 (Sum)   |
| Node          |  67.38 (Sum)   |
+--------------------------------+
```

Without turbo mode and fixed base frequency (2.3 GHz).
From 1-8 threads is scaling within one memory domain and with nt=16,24,32 across memory domains.
```
#nt	Init	Sum	    Copy	Update	Triad	Daxpy	STriad	SDaxpy
1	8.49	8.91	9.84	7.39	9.41	9.46	8.76	8.58
2	8.20	10.40	11.98	7.35	10.61	10.20	9.37	9.48
3	10.84	13.96	14.61	10.33	12.57	13.02	11.59	11.74
4	13.28	16.69	16.97	13.38	13.82	15.19	13.31	13.33
5	14.44	16.78	16.39	14.18	14.62	15.08	14.36	14.42
6	14.51	16.86	16.24	14.88	14.89	14.91	13.88	14.31
7	15.41	16.89	16.15	15.50	14.71	15.03	14.51	14.53
8	15.37	16.88	16.49	16.23	14.98	15.45	14.57	15.28
16	30.81	33.78	31.93	31.20	30.17	29.77	28.69	28.86
24	45.33	50.59	48.66	48.80	46.33	45.87	44.48	44.64
32	60.34	67.38	64.14	63.58	60.27	59.37	57.30	57.28
```


# Scaling

Memory bandwidth scaling within memory domain.

Without turbo mode and fixed base frequency (2.3 GHz):
![Main memory bandwidth scaling Interlagos without turbo](https://github.com/RRZE-HPC/TheBandwidthBenchmark/wiki/figures/interlagos-2S16C-noturbo.png)
