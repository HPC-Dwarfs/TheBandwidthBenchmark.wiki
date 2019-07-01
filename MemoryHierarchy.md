## Overview

This is a minimal benchmark for measuring the bandwidth for the schoenauer triad (`a = b + c * d`) across the complete memory hierarchy. The application offers three variants:
* Sequential
* Throughput - OpenMP threaded but without work sharing
* Worksharing - OpenMP threaded with work sharing

## Build

1. Configure the toolchain and additional options in the `Makefile`:
```
#CONFIGURE TOOL CHAIN
CC  = gcc
OPENMP   = -fopenmp
#CFLAGS   = -O3 -xHost -qopt-zmm-usage=high -std=c99 $(OPENMP)
CFLAGS   = -O3 -std=c99 $(OPENMP)
LFLAGS   = $(OPENMP)
DEFINES  = -D_GNU_SOURCE
#DEFINES += -DVERBOSE
#DEFINES += -DLIKWID_PERFMON
DEFINES += -DNTIMES=5
DEFINES += -DARRAY_ALIGNMENT=64
```

2. Build with:
```
make
```

3. Clean up with:
```
make clean
```

4. (Optional) Generate assembler:
```
make asm
```
The assembler files will also be located in the `./build` directory.

## Usage

To run the benchmark call:
```
./striad  <test type>  <N>
Test types: 0 - sequential, 1 - OpenMP throughput, 2 - OpenMP worksharing
```
Test type may be:
* 0 - sequential
* 1 - OpenMP throughput
* 2 - OpenMP worksharing

and `N` is the length of the vectors.

We recommend to use likwid-pin for benchmarking:
```
likwid-pin -c S0:0-3 ./striad 1 800  
```

Example output for threaded execution and the VERBOSE define enabled:
```
[pthread wrapper] 
[1;34m[pthread wrapper] MAIN -> 0
[1;34m[pthread wrapper] PIN_MASK: 0->1  1->2  2->3
[pthread wrapper] SKIP MASK: 0x0
	threadid 22655864395520 -> core 1 - OK
	threadid 22655862294272 -> core 2 - OK
	threadid 22655860193024 -> core 3 - OK
----------------------------------------------------------------------------
Total allocated datasize:    25.60 KB
----------------------------------------------------------------------------
OpenMP enabled, running with 4 threads
	Thread 0 running on processor 0
	Thread 2 running on processor 2
	Thread 1 running on processor 1
	Thread 3 running on processor 3
Timer resolution 1.00e-09 Ticks used 9e+03
Using 544110 iterations 
----------------------------------------------------------------------------
Function      Rate(MB/s)  Rate(MFlop/s)  Avg time     Min time     Max time
striad_tp   275172.94    17198.31      0.2027       0.2025       0.2028
Flops 3.482304e+09
----------------------------------------------------------------------------
```

## Benchmarking skript

A perl wrapper script (bench.pl) is also provided to scan data set sizes. In order to use it `likwid-pin` has to be in your path. The script has three required arguments:
```
$./bench.pl <numcores> <seq|tp|ws> <SMT>
```
Example usage:
```
$./bench.pl 2  tp 2
```
The script will always use physical cores only. Example for a processor without SMT:
```
$./bench.pl 2 tp 1
```
