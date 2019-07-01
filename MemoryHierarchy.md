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
-------------------------------------------------------------
[pthread wrapper] 
[pthread wrapper] MAIN -> 0
[pthread wrapper] PIN_MASK: 0->1  1->2  2->3  
[pthread wrapper] SKIP MASK: 0x0
        threadid 140271463495424 -> core 1 - OK
        threadid 140271455102720 -> core 2 - OK
        threadid 140271446710016 -> core 3 - OK
OpenMP enabled, running with 4 threads
----------------------------------------------------------------------------
Function      Rate(MB/s)  Rate(MFlop/s)  Avg time     Min time     Max time
Init:          22111.53    -             0.0148       0.0145       0.0165
Sum:           46808.59    46808.59      0.0077       0.0068       0.0140
Copy:          30983.06    -             0.0207       0.0207       0.0208
Update:        43778.69    21889.34      0.0147       0.0146       0.0148
Triad:         34476.64    22984.43      0.0282       0.0278       0.0305
Daxpy:         45908.82    30605.88      0.0214       0.0209       0.0242
STriad:        37502.37    18751.18      0.0349       0.0341       0.0388
SDaxpy:        46822.63    23411.32      0.0281       0.0273       0.0325
----------------------------------------------------------------------------
Solution Validates
```

## Benchmarking skript

A perl wrapper script (bench.pl) is also provided to scan ranges of thread counts and determine the absolute highest sustained main memory bandwidth. In order to use it `likwid-pin` has to be in your path. The script has three required and one optional command line arguments:
```
$./bench.pl <executable> <thread count range>  <repetitions> [<SMT setting>] 
```
Example usage:
```
$./bench.pl ./bwbench-GCC 2-8 6
```
The script will always use physical cores only, where two SMT threads is the default. For different SMT thread counts use the 4th command line argument. Example for a processor without SMT:
```
$./bench.pl ./bwbench-GCC 14-24  10  1
```
