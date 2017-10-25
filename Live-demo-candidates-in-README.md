This page is to write up the live demo candidates that can be shown in README.md at the beginning to help people to easily understand `uftrace` tool.

1. basic usage
1.1. show the source code (fibonacci.c)
```
$ ls
containers.cpp  fibonacci.c  hello.c

$ cat fibonacci.c
#include <stdio.h>
#include <stdlib.h>

int fib(int n)
{
  if (n <= 2)
    return 1;
  return fib(n-1) + fib(n-2);
}

int main(int argc, char *argv[])
{
  int n = 5;

  if (argc > 1)
    n = atoi(argv[1]);

  fib(n);
  return 0;
}
```
1.2. compile
```
$ gcc -pg fibonacci.c
```
1.3. run
```
$ uftrace a.out
# DURATION    TID     FUNCTION
   1.160 us [113321] | __monstartup();
   0.820 us [113321] | __cxa_atexit();
            [113321] | main() {
            [113321] |   fib() {
            [113321] |     fib() {
            [113321] |       fib() {
   0.166 us [113321] |         fib();
   0.130 us [113321] |         fib();
   1.183 us [113321] |       } /* fib */
   0.127 us [113321] |       fib();
   1.753 us [113321] |     } /* fib */
            [113321] |     fib() {
   0.103 us [113321] |       fib();
   0.127 us [113321] |       fib();
   0.740 us [113321] |     } /* fib */
   2.917 us [113321] |   } /* fib */
   3.287 us [113321] | } /* main */

```
2. arguments/return value display
2.1. fibonacci
```
$ uftrace -A fib@arg1 -R fib@retval a.out
# DURATION    TID     FUNCTION
   1.397 us [113369] | __monstartup();
   0.903 us [113369] | __cxa_atexit();
            [113369] | main() {
            [113369] |   fib(5) {
            [113369] |     fib(4) {
            [113369] |       fib(3) {
   3.523 us [113369] |         fib(2) = 1;
   0.166 us [113369] |         fib(1) = 1;
   5.420 us [113369] |       } = 2; /* fib */
   0.193 us [113369] |       fib(2) = 1;
   6.393 us [113369] |     } = 3; /* fib */
            [113369] |     fib(3) {
   0.147 us [113369] |       fib(2) = 1;
   0.240 us [113369] |       fib(1) = 1;
   1.170 us [113369] |     } = 2; /* fib */
   9.397 us [113369] |   } = 5; /* fib */
   9.997 us [113369] | } /* main */

```
2.1. time-filter
```
$ uftrace -t 1us -A fib@arg1 -R fib@retval a.out 7
# DURATION    TID     FUNCTION
   1.417 us [113961] | __monstartup();
            [113961] | main() {
   1.110 us [113961] |   atoi();
            [113961] |   fib(7) {
            [113961] |     fib(6) {
            [113961] |       fib(5) {
   4.830 us [113961] |         fib(4) = 3;
   6.896 us [113961] |       } = 5; /* fib */
   1.470 us [113961] |       fib(4) = 3;
   9.273 us [113961] |     } = 8; /* fib */
            [113961] |     fib(5) {
   1.300 us [113961] |       fib(4) = 3;
   2.774 us [113961] |     } = 5; /* fib */
  13.943 us [113961] |   } = 13; /* fib */
  16.227 us [113961] | } /* main */

```
2.2. string argument type
```
$ cat hello.c
#include <stdio.h>

int main()
{
  printf("Hello World!\n");
  fflush(stdout);
  return 0;
}

$ clang -pg hello.c

$ uftrace a.out
Hello World!
# DURATION    TID     FUNCTION
   1.040 us [113439] | __monstartup();
   0.857 us [113439] | __cxa_atexit();
            [113439] | main() {
   6.737 us [113439] |   printf();
   3.147 us [113439] |   fflush();
  10.914 us [113439] | } /* main */

$ uftrace -A printf@arg1/s a.out
Hello World!
# DURATION    TID     FUNCTION
   1.470 us [113453] | __monstartup();
   1.030 us [113453] | __cxa_atexit();
            [113453] | main() {
   5.381 us [113453] |   printf("Hello World!\n");
   8.030 us [113453] |   fflush();
  14.944 us [113453] | } /* main */

```
2.3. kernel tracing
```
$ sudo uftrace -k a.out
Hello World!
# DURATION    TID     FUNCTION
   1.034 us [113554] | __monstartup();
   0.860 us [113554] | __cxa_atexit();
            [113554] | main() {
            [113554] |   printf() {
   2.590 us [113554] |     sys_newfstat();
  11.938 us [113554] |     __do_page_fault();
   0.981 us [113554] |     smp_irq_work_interrupt();
  24.598 us [113554] |   } /* printf */
            [113554] |   fflush() {
  11.667 us [113554] |     sys_write();
   1.010 us [113554] |     smp_irq_work_interrupt();
  17.241 us [113554] |   } /* fflush */
  43.144 us [113554] | } /* main */

$ uftrace -K 2 a.out
Hello World!
# DURATION    TID     FUNCTION
   1.003 us [113623] | __monstartup();
   0.757 us [113623] | __cxa_atexit();
            [113623] | main() {
            [113623] |   printf() {
            [113623] |     sys_newfstat() {
   1.756 us [113623] |       vfs_fstat();
   0.916 us [113623] |       cp_new_stat();
   4.424 us [113623] |     } /* sys_newfstat */
            [113623] |     __do_page_fault() {
   1.164 us [113623] |       down_read_trylock();
   0.453 us [113623] |       _cond_resched();
            [113623] |       find_vma() {
   1.747 us [113623] |         smp_irq_work_interrupt();
   5.750 us [113623] |       } /* find_vma */
   9.874 us [113623] |       handle_mm_fault();
   0.463 us [113623] |       up_read();
  21.207 us [113623] |     } /* __do_page_fault */
  32.550 us [113623] |   } /* printf */
            [113623] |   fflush() {
            [113623] |     sys_write() {
            [113623] |       smp_irq_work_interrupt() {
   1.003 us [113623] |         irq_enter();
   0.597 us [113623] |         __wake_up();
   0.593 us [113623] |         irq_exit();
   5.164 us [113623] |       } /* smp_irq_work_interrupt */
   0.624 us [113623] |       __fdget_pos();
  11.260 us [113623] |       vfs_write();
   1.226 us [113623] |       smp_irq_work_interrupt();
  24.743 us [113623] |     } /* sys_write */
  27.550 us [113623] |   } /* fflush */
  61.410 us [113623] | } /* main */

```
3. containers
```
$ cat containers.cpp
#include <iostream>
#include <vector>
#include <deque>
#include <list>

std::vector<std::string> vec;
std::deque<std::string> deq;
std::list<std::string> lis;

void bench_vector_push_back(int iter) {
  while (iter--)
    vec.push_back(std::string("Hello"));
}

void bench_deque_push_back(int iter) {
  while (iter--)
    deq.push_back(std::string("Hello"));
}

void bench_list_push_back(int iter) {
  while (iter--)
    lis.push_back(std::string("Hello"));
}

int main()
{
  int iter = 2;
  bench_vector_push_back(iter);
  bench_deque_push_back(iter);
  bench_list_push_back(iter);
}
```
    or
```
$ cat containers2.cpp
#include <iostream>
#include <vector>
#include <deque>
#include <list>

std::vector<std::string> vec;
std::deque<std::string> deq;
std::list<std::string> lis;

void bench_vector_push_back() {
  vec.push_back(std::string("Hello"));
}

void bench_deque_push_back() {
  deq.push_back(std::string("Hello"));
}

void bench_list_push_back() {
  lis.push_back(std::string("Hello"));
}

int main()
{
  bench_vector_push_back();
  bench_deque_push_back();
  bench_list_push_back();
}

```
3.2. compile with -O2
```
g++ -pg -O2 containers2.cpp
```
3.3. record and replay
```
# DURATION    TID     FUNCTION
            [113838] | main() {
            [113838] |   bench_vector_push_back() {
            [113838] |     std::__cxx11::basic_string::_M_construct() {
   1.860 us [113838] |       memcpy();
   3.507 us [113838] |     } /* std::__cxx11::basic_string::_M_construct */
            [113838] |     std::vector::_M_insert_aux() {
   0.310 us [113838] |       operator new();
            [113838] |       std::__cxx11::basic_string::_M_construct() {
   0.187 us [113838] |         memcpy();
   0.580 us [113838] |       } /* std::__cxx11::basic_string::_M_construct */
   1.956 us [113838] |     } /* std::vector::_M_insert_aux */
   6.520 us [113838] |   } /* bench_vector_push_back */
            [113838] |   bench_deque_push_back() {
            [113838] |     std::__cxx11::basic_string::_M_construct() {
   0.114 us [113838] |       memcpy();
   0.573 us [113838] |     } /* std::__cxx11::basic_string::_M_construct */
            [113838] |     std::__cxx11::basic_string::_M_construct() {
   0.114 us [113838] |       memcpy();
   0.454 us [113838] |     } /* std::__cxx11::basic_string::_M_construct */
   1.567 us [113838] |   } /* bench_deque_push_back */
            [113838] |   bench_list_push_back() {
            [113838] |     std::__cxx11::basic_string::_M_construct() {
   0.114 us [113838] |       memcpy();
   0.470 us [113838] |     } /* std::__cxx11::basic_string::_M_construct */
   0.193 us [113838] |     operator new();
            [113838] |     std::__cxx11::basic_string::_M_construct() {
   0.113 us [113838] |       memcpy();
   0.454 us [113838] |     } /* std::__cxx11::basic_string::_M_construct */
   1.350 us [113838] |     std::__detail::_List_node_base::_M_hook();
   3.664 us [113838] |   } /* bench_list_push_back */
  13.013 us [113838] | } /* main */

```
3.4. report
```
$ uftrace report
  Total time   Self time       Calls  Function
  ==========  ==========  ==========  ====================================
   13.013 us    1.262 us           1  main
    6.520 us    1.057 us           1  bench_vector_push_back
    6.038 us    3.536 us           6  std::__cxx11::basic_string::_M_construct
    3.664 us    1.197 us           1  bench_list_push_back
    2.502 us    2.502 us           6  memcpy
    1.956 us    1.066 us           1  std::vector::_M_insert_aux
    1.567 us    0.540 us           1  bench_deque_push_back
    1.350 us    1.350 us           1  std::__detail::_List_node_base::_M_hook
    0.503 us    0.503 us           2  operator new
```
3.5. graph
```
#
# function graph for 'main' (session: a4016e70192f5080)
#

backtrace
=====================================
 backtrace #0: hit 1, time  13.013 us
   [0] main (0x400cc9)

calling functions
=====================================
  13.013 us : (1) main
   6.520 us :  +-(1) bench_vector_push_back
   3.507 us :  |  +-(1) std::__cxx11::basic_string::_M_construct
   1.860 us :  |  | (1) memcpy
            :  |  |
   1.956 us :  |  +-(1) std::vector::_M_insert_aux
   0.310 us :  |     +-(1) operator new
            :  |     |
   0.580 us :  |     +-(1) std::__cxx11::basic_string::_M_construct
   0.187 us :  |       (1) memcpy
            :  |
   1.567 us :  +-(1) bench_deque_push_back
   1.027 us :  | (2) std::__cxx11::basic_string::_M_construct
   0.228 us :  | (2) memcpy
            :  |
   3.664 us :  +-(1) bench_list_push_back
   0.924 us :     +-(2) std::__cxx11::basic_string::_M_construct
   0.227 us :     | (2) memcpy
            :     |
   0.193 us :     +-(1) operator new
            :     |
   1.350 us :     +-(1) std::__detail::_List_node_base::_M_hook

$ uftrace graph std::__cxx11::basic_string::_M_construct
#
# function graph for 'std::__cxx11::basic_string::_M_construct' (session: a4016e70192f5080)
#

backtrace
=====================================
 backtrace #0: hit 2, time   0.924 us
   [0] main (0x400cc9)
   [1] bench_list_push_back (0x40110e)
   [2] std::__cxx11::basic_string::_M_construct (0x401032)

 backtrace #1: hit 2, time   1.027 us
   [0] main (0x400cc9)
   [1] bench_deque_push_back (0x4012ee)
   [2] std::__cxx11::basic_string::_M_construct (0x401032)

 backtrace #2: hit 1, time   0.580 us
   [0] main (0x400cc9)
   [1] bench_vector_push_back (0x4011fe)
   [2] std::vector::_M_insert_aux (0x401626)
   [3] std::__cxx11::basic_string::_M_construct (0x401032)

 backtrace #3: hit 1, time   3.507 us
   [0] main (0x400cc9)
   [1] bench_vector_push_back (0x4011fe)
   [2] std::__cxx11::basic_string::_M_construct (0x401032)

calling functions
=====================================
   6.038 us : (6) std::__cxx11::basic_string::_M_construct
   2.502 us : (6) memcpy
```
3.6. dump
```
$ uftrace dump --chrome
{"traceEvents":[
{"ts":5064193607042.368,"ph":"B","pid":113838,"name":"main"},
{"ts":5064193607043.018,"ph":"B","pid":113838,"name":"bench_vector_push_back"},
{"ts":5064193607043.331,"ph":"B","pid":113838,"name":"std::__cxx11::basic_string::_M_construct"}
{"ts":5064193607043.691,"ph":"B","pid":113838,"name":"memcpy"},
{"ts":5064193607045.551,"ph":"E","pid":113838,"name":"memcpy"},
{"ts":5064193607046.838,"ph":"E","pid":113838,"name":"std::__cxx11::basic_string::_M_construct"}
    ...

$ uftrace dump --flame-graph
main 1
main;bench_list_push_back 1
main;bench_list_push_back;std::__detail::_List_node_base::_M_hook 1
main;bench_list_push_back;operator new 1
main;bench_list_push_back;std::__cxx11::basic_string::_M_construct 2
main;bench_list_push_back;std::__cxx11::basic_string::_M_construct;memcpy 2
main;bench_deque_push_back 1
main;bench_deque_push_back;std::__cxx11::basic_string::_M_construct 2
main;bench_deque_push_back;std::__cxx11::basic_string::_M_construct;memcpy 2
main;bench_vector_push_back 1
main;bench_vector_push_back;std::vector::_M_insert_aux 1
main;bench_vector_push_back;std::vector::_M_insert_aux;std::__cxx11::basic_string::_M_construct
main;bench_vector_push_back;std::vector::_M_insert_aux;std::__cxx11::basic_string::_M_construct;
main;bench_vector_push_back;std::vector::_M_insert_aux;operator new 1
main;bench_vector_push_back;std::__cxx11::basic_string::_M_construct 1
main;bench_vector_push_back;std::__cxx11::basic_string::_M_construct;memcpy 1
```
3.7. info
```
$ uftrace info
# system information
# ==================
# program version     : uftrace v0.8.1-4-g6cb80
# recorded on         : Thu Oct 26 01:52:14 2017
# cmdline             : uftrace record -F main a.out
# cpu info            : Intel(R) Xeon(R) CPU E5-2630 v4 @ 2.20GHz
# number of cpus      : 40 / 40 (online / possible)
# memory info         : 5.5 / 62.7 GB (free / total)
# system load         : 1.00 / 1.03 / 1.00 (1 / 5 / 15 min)
# kernel version      : Linux 4.4.0-92-generic
# hostname            : intel20
# distro              : "Ubuntu 16.04.3 LTS"
#
# process information
# ===================
# number of tasks     : 1
# task list           : 113838
# exe image           : /home/honggyu/uftrace/a.out
# build id            : 6726a4826b522c4fec461f5227d00c31af2dcbe8
# exit status         : exited with code: 0
# elapsed time        : 0.026891434 sec
# cpu time            : 0.000 / 0.024 sec (sys / user)
# context switch      : 1 / 1 (voluntary / involuntary)
# max rss             : 4652 KB
# page fault          : 0 / 435 (major / minor)
# disk iops           : 0 / 16 (read / write)

```