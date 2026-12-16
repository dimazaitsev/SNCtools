# Implementation of greedy semaphores with wait-for-all semantics in Linux kernel

## Files:

`sem-greedy-v2.c` - modified System V Semaphores (SVS) kernel module

`pvzm.c` - modified PVZ machine from directory bm5000x to work with greedy semaphores

## Tested on:

Raspberry Pi 5, processor ARM Cortex-A76 × 4, RAM 8Gb, under Linux Ubuntu 24.04.05 LTS, modified kernel 6.8.12-1068-raspi-greedy-v1

dima@hare:~$ uname -a

Linux hare 6.8.12-1068-raspi-greedy-v1 #1 SMP PREEMPT_DYNAMIC Tue Dec 15 23:08:12 GMT 2026 aarch64 aarch64 aarch64 GNU/Linux

## HOWTO 'greedy' kernel:

Just copy sem-greedy-v2.c to sem.c, rebuild, and boot 'greedy' Linux kernel.

## HOWTO test 'greedy' kernel:

1) Compile 'greedy' PVZ machine

  gcc -O3 -o pvzm pvzm.c

2) Second parameter equal to 1 switches to greedy mode of SVS

  ./pvzm 0 1

3) Try on .h files from bm5000x directory, add.h and mul.h, observing the trace

  ./pvzm 2 1

5) Run benchmarks from bm5000 directory comparing run times for usual and greedy SVS

  ./pvzm 0 0
  
  ./pvzm 0 1

6) Compute and approximate speed-up

## References

Zaitsev, D. A. (2026). Computing on semaphores of Dijkstra with place-transition nets. International Journal of Parallel, Emergent and Distributed Systems, 41(3), 291–320. 
https://doi.org/10.1080/17445760.2026.2615010

Zaitsev, Dmitry and Naluba, Richard, PVZ Machine as a Formal System Based on Unix-Linux fork() and semop() System Calls (July 08, 2026). IC3T-2026: 8th International Conference on Computer and Communication Technologies on Oct 14, 2026. Preprint: http://dx.doi.org/10.2139/ssrn.7606379 
