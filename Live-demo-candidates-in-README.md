This page is to write up the live demo candidates that can be shown in README.md at the beginning to help people to easily understand `uftrace` tool.

1. basic usage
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
1.1. compile
```
$ gcc -pg fibonacci.c
```
1.2. run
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

```
3. std::vector push_back()
```
$ cat vector.cpp 
#include <string>
#include <vector>

void bench_vector_push_back() {
  std::vector<std::string> vec;
  vec.push_back(std::string("Hello"));
  vec.push_back(std::string("Hello"));
}

int main()
{
  bench_vector_push_back();
}
```
3.2. compile with -O2
```
g++ -pg -O2 vector.cpp
```
3.3. record and replay
```
$ uftrace record a.out

$ uftrace replay
# DURATION    TID     FUNCTION
            [176266] | main() {
            [176266] |   bench_vector_push_back() {
            [176266] |     std::__cxx11::basic_string::_M_construct() {
   1.907 us [176266] |       memcpy();
   5.977 us [176266] |     } /* std::__cxx11::basic_string::_M_construct */
            [176266] |     std::vector::_M_insert_aux() {
   1.617 us [176266] |       operator new();
            [176266] |       std::__cxx11::basic_string::_M_construct() {
   0.194 us [176266] |         memcpy();
   0.596 us [176266] |       } /* std::__cxx11::basic_string::_M_construct */
   3.420 us [176266] |     } /* std::vector::_M_insert_aux */
            [176266] |     std::__cxx11::basic_string::_M_construct() {
   0.130 us [176266] |       memcpy();
   0.410 us [176266] |     } /* std::__cxx11::basic_string::_M_construct */
            [176266] |     std::vector::_M_insert_aux() {
   0.280 us [176266] |       operator new();
            [176266] |       std::__cxx11::basic_string::_M_construct() {
   0.104 us [176266] |         memcpy();
   0.373 us [176266] |       } /* std::__cxx11::basic_string::_M_construct */
            [176266] |       std::__cxx11::basic_string::_M_construct() {
   0.110 us [176266] |         memcpy();
   0.360 us [176266] |       } /* std::__cxx11::basic_string::_M_construct */
   2.487 us [176266] |       operator delete();
   4.800 us [176266] |     } /* std::vector::_M_insert_aux */
   0.317 us [176266] |     operator delete();
  16.347 us [176266] |   } /* bench_vector_push_back */
  16.754 us [176266] | } /* main */

$ uftrace replay -D 3
# DURATION    TID     FUNCTION
            [176266] | main() {
            [176266] |   bench_vector_push_back() {
   5.977 us [176266] |     std::__cxx11::basic_string::_M_construct();
   3.420 us [176266] |     std::vector::_M_insert_aux();
   0.410 us [176266] |     std::__cxx11::basic_string::_M_construct();
   4.800 us [176266] |     std::vector::_M_insert_aux();
   0.317 us [176266] |     operator delete();
  16.347 us [176266] |   } /* bench_vector_push_back */
  16.754 us [176266] | } /* main */
```
3.4. report
```
$ uftrace report
  Total time   Self time       Calls  Function
  ==========  ==========  ==========  ====================================
   16.754 us    0.407 us           1  main
   16.347 us    1.423 us           1  bench_vector_push_back
    8.220 us    2.507 us           2  std::vector::_M_insert_aux
    7.716 us    5.271 us           5  std::__cxx11::basic_string::_M_construct
    2.804 us    2.804 us           2  operator delete
    2.445 us    2.445 us           5  memcpy
    1.897 us    1.897 us           2  operator new
```
3.5. graph
```
$ uftrace graph
# Function Call Graph for 'main' (session: 5c9d9ba645bc91ba)
=============== BACKTRACE ===============
 backtrace #0: hit 1, time  16.754 us
   [0] main (0x400ae9)

========== FUNCTION CALL GRAPH ==========
  16.754 us : (1) main
  16.347 us : (1) bench_vector_push_back
   6.387 us :  +-(2) std::__cxx11::basic_string::_M_construct
   2.037 us :  | (2) memcpy
            :  | 
   8.220 us :  +-(2) std::vector::_M_insert_aux
   1.897 us :  |  +-(2) operator new
            :  |  | 
   1.329 us :  |  +-(3) std::__cxx11::basic_string::_M_construct
   0.408 us :  |  | (3) memcpy
            :  |  | 
   2.487 us :  |  +-(1) operator delete
            :  | 
   0.317 us :  +-(1) operator delete
```
3.6. dump
```
$ uftrace dump --chrome
{"traceEvents":[
{"ts":5137552724883.402,"ph":"B","pid":176266,"name":"main"},
{"ts":5137552724883.669,"ph":"B","pid":176266,"name":"bench_vector_push_back"},
{"ts":5137552724883.789,"ph":"B","pid":176266,"name":"std::__cxx11::basic_string::_M_construct"},
{"ts":5137552724884.219,"ph":"B","pid":176266,"name":"memcpy"},
{"ts":5137552724886.126,"ph":"E","pid":176266,"name":"memcpy"},
{"ts":5137552724889.766,"ph":"E","pid":176266,"name":"std::__cxx11::basic_string::_M_construct"},
{"ts":5137552724890.209,"ph":"B","pid":176266,"name":"std::vector::_M_insert_aux"},
{"ts":5137552724890.559,"ph":"B","pid":176266,"name":"operator new"},
{"ts":5137552724892.176,"ph":"E","pid":176266,"name":"operator new"},
{"ts":5137552724892.736,"ph":"B","pid":176266,"name":"std::__cxx11::basic_string::_M_construct"},
    ...

$ uftrace dump --flame-graph
main 1
main;bench_vector_push_back 1
main;bench_vector_push_back;operator delete 1
main;bench_vector_push_back;std::vector::_M_insert_aux 2
main;bench_vector_push_back;std::vector::_M_insert_aux;operator delete 1
main;bench_vector_push_back;std::vector::_M_insert_aux;std::__cxx11::basic_string::_M_construct 3
main;bench_vector_push_back;std::vector::_M_insert_aux;std::__cxx11::basic_string::_M_construct;memcpy 3
main;bench_vector_push_back;std::vector::_M_insert_aux;operator new 2
main;bench_vector_push_back;std::__cxx11::basic_string::_M_construct 2
main;bench_vector_push_back;std::__cxx11::basic_string::_M_construct;memcpy 2
```
3.7. info
```
$ uftrace info
# system information
# ==================
# program version     : uftrace v0.8.1-17-g7820
# recorded on         : Thu Oct 26 22:14:53 2017
# cmdline             : uftrace record a.out 
# cpu info            : Intel(R) Xeon(R) CPU E5-2630 v4 @ 2.20GHz
# number of cpus      : 40 / 40 (online / possible)
# memory info         : 0.6 / 62.7 GB (free / total)
# system load         : 1.00 / 1.03 / 1.06 (1 / 5 / 15 min)
# kernel version      : Linux 4.4.0-92-generic
# hostname            : intel20
# distro              : "Ubuntu 16.04.3 LTS"
#
# process information
# ===================
# number of tasks     : 1
# task list           : 176266
# exe image           : /home/honggyu/uftrace/a.out
# build id            : 72e92ed995a352f363f06692f01d171dcf558fde
# exit status         : exited with code: 0
# elapsed time        : 0.004628608 sec
# cpu time            : 0.000 / 0.000 sec (sys / user)
# context switch      : 2 / 1 (voluntary / involuntary)
# max rss             : 3308 KB
# page fault          : 0 / 191 (major / minor)
# disk iops           : 0 / 16 (read / write)
```