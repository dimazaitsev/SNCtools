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

## Switch to greedy mode of semop()

We've introduced a new flag

`#define SEM_GREEDY 0x2000`

that switches `semop()` to the greedy mode when applied to its first (with index 0) `sops`. Thus, we preserved the conventional functionality of `semop()` according to System V specifications. 

Within the kernel, in the greedy mode, we calculate the multiplicity koefficient

`k = min( s[ sops[ i ].sem_num ] / -sops[ i ].sem_op )` over P primitives of sops (`sops[ i ].sem_op < 0`) 

and then apply P and V primitives (`sops[ i ].sem_op < 0` and `sops[ i ].sem_op > 0`, respectively) with their values (`sops[ i ].sem_op`) multiplied by the koefficient `k`:

`s[ sops[ i ].sem_num ] += k * sops[ i ].sem_op;`

"Now, ain't this ee-e-e-e-ee-easy?" - Slim Harpoo

## Illustrative examples

A. For initial values of semaphores `s[]={10,0};` and `sops[]={{0,-3,0},{1,1,0}};` `semop()` results in `s[]={7,1};`\
while for `sops[]={{0,-3,SEM_GREEDY},{1,1,0}};` `semop()` results in `s[]={1,3};`

conventional: `s[0] = 10 - 3 = 7; s[1] = 0 + 1 = 1;`

greedy: `k = 10/3 = 3; s[0] = 10 - 3*3 = 1; s[1] = 0 + 3*1 = 1;`

B. For initial values of semaphores `s[]={10,10,0,0};` and `sops[]={{0,-3,0},{1,-2,0},{2,0,0},{3,1,0}};` `semop()` results in `s[]={7,8,0,1};`\
while for `sops[]={{0,-3,SEM_GREEDY},{1,-2,0},{2,0,0},{3,1,0}};` `semop()` results in `s[]=s[]={1,4,0,3};`

conventional: `s[0] = 10 - 3 = 7; s[1] = 10 - 2 = 8; s[2] = 0; s[4] = 0 + 1 = 1;`

greedy: `k = min(10/3,10/2) = min(3,5) = 3; s[0] = 10 - 3*3 = 1; s[1] = 10 - 3*2 = 4; s[2] = 0; s[4] = 0 + 3*1 = 3;`

C. For sops in example B, both, conventional and greedy `semop()`, block the process when applied to the following semaphore values:

`s[]={2,10,0,0};`  because for `s[0]`: `2 < 3`\
`s[]={10,10,1,0};` because for `s[2]`: `1 != 0`

## References

Zaitsev, D. A. (2026). Computing on semaphores of Dijkstra with place-transition nets. International Journal of Parallel, Emergent and Distributed Systems, 41(3), 291–320. 
https://doi.org/10.1080/17445760.2026.2615010

Zaitsev, Dmitry and Naluba, Richard, PVZ Machine as a Formal System Based on Unix-Linux fork() and semop() System Calls (July 08, 2026). IC3T-2026: 8th International Conference on Computer and Communication Technologies on Oct 14, 2026. Preprint: http://dx.doi.org/10.2139/ssrn.7606379 

AT&T: System V Interface Definition. AT&T, Indianapolis (1986)

