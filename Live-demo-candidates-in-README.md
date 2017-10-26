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
$ uftrace record a.out

$ uftrace replay
# DURATION    TID     FUNCTION
            [175379] | _GLOBAL__sub_I__Z3vecB5cxx11() {
 156.762 us [175379] |   std::ios_base::Init::Init();
   0.310 us [175379] |   __cxa_atexit();
   0.107 us [175379] |   __cxa_atexit();
 163.033 us [175379] | } /* _GLOBAL__sub_I__Z3vecB5cxx11 */
            [175379] | main() {
            [175379] |   bench_vector_push_back() {
            [175379] |     std::__cxx11::basic_string::_M_construct() {
   1.680 us [175379] |       memcpy();
   2.580 us [175379] |     } /* std::__cxx11::basic_string::_M_construct */
            [175379] |     std::vector::_M_insert_aux() {
   1.460 us [175379] |       operator new();
            [175379] |       std::__cxx11::basic_string::_M_construct() {
   0.180 us [175379] |         memcpy();
   0.560 us [175379] |       } /* std::__cxx11::basic_string::_M_construct */
   3.014 us [175379] |     } /* std::vector::_M_insert_aux */
   6.130 us [175379] |   } /* bench_vector_push_back */
   6.444 us [175379] | } /* main */
            [175379] | std::vector::~vector() {
   2.760 us [175379] |   operator delete();
   3.257 us [175379] | } /* std::vector::~vector */
  12.777 us [175379] | std::ios_base::Init::~Init();
```
3.4. report
```
$ uftrace report
  Total time   Self time       Calls  Function
  ==========  ==========  ==========  ====================================
  163.033 us    5.854 us           1  _GLOBAL__sub_I__Z3vecB5cxx11
  156.762 us  156.762 us           1  std::ios_base::Init::Init
   12.777 us   12.777 us           1  std::ios_base::Init::~Init
    6.444 us    0.314 us           1  main
    6.130 us    0.536 us           1  bench_vector_push_back
    3.257 us    0.497 us           1  std::vector::~vector
    3.140 us    1.280 us           2  std::__cxx11::basic_string::_M_construct
    3.014 us    0.994 us           1  std::vector::_M_insert_aux
    2.760 us    2.760 us           1  operator delete
    1.860 us    1.860 us           2  memcpy
    1.460 us    1.460 us           1  operator new
    0.417 us    0.417 us           2  __cxa_atexit
```
3.5. graph
```
$ uftrace graph
# Function Call Graph for 'main' (session: 288b94c6aa5da4fe)
=============== BACKTRACE ===============
 backtrace #0: hit 1, time   6.444 us
   [0] main (0x400b99)

========== FUNCTION CALL GRAPH ==========
   6.444 us : (1) main
   6.130 us : (1) bench_vector_push_back
   2.580 us :  +-(1) std::__cxx11::basic_string::_M_construct
   1.680 us :  | (1) memcpy
            :  | 
   3.014 us :  +-(1) std::vector::_M_insert_aux
   1.460 us :     +-(1) operator new
            :     | 
   0.560 us :     +-(1) std::__cxx11::basic_string::_M_construct
   0.180 us :       (1) memcpy
```
3.6. dump
```
$ uftrace dump --chrome
{"traceEvents":[
{"ts":5136678066882.806,"ph":"B","pid":175379,"name":"_GLOBAL__sub_I__Z3vecB5cxx11"},
{"ts":5136678066883.300,"ph":"B","pid":175379,"name":"std::ios_base::Init::Init"},
{"ts":5136678067040.062,"ph":"E","pid":175379,"name":"std::ios_base::Init::Init"},
{"ts":5136678067044.869,"ph":"B","pid":175379,"name":"__cxa_atexit"},
{"ts":5136678067045.179,"ph":"E","pid":175379,"name":"__cxa_atexit"},
{"ts":5136678067045.492,"ph":"B","pid":175379,"name":"__cxa_atexit"},
{"ts":5136678067045.599,"ph":"E","pid":175379,"name":"__cxa_atexit"},
{"ts":5136678067045.839,"ph":"E","pid":175379,"name":"_GLOBAL__sub_I__Z3vecB5cxx11"},
{"ts":5136678067046.415,"ph":"B","pid":175379,"name":"main"},
{"ts":5136678067046.575,"ph":"B","pid":175379,"name":"bench_vector_push_back"},
    ...

$ uftrace dump --flame-graph
std::ios_base::Init::~Init 1
std::vector::~vector 1
std::vector::~vector;operator delete 1
main 1
main;bench_vector_push_back 1
main;bench_vector_push_back;std::vector::_M_insert_aux 1
main;bench_vector_push_back;std::vector::_M_insert_aux;std::__cxx11::basic_string::_M_construct 1
main;bench_vector_push_back;std::vector::_M_insert_aux;std::__cxx11::basic_string::_M_construct;memcpy 1
main;bench_vector_push_back;std::vector::_M_insert_aux;operator new 1
main;bench_vector_push_back;std::__cxx11::basic_string::_M_construct 1
main;bench_vector_push_back;std::__cxx11::basic_string::_M_construct;memcpy 1
_GLOBAL__sub_I__Z3vecB5cxx11 1
_GLOBAL__sub_I__Z3vecB5cxx11;__cxa_atexit 2
_GLOBAL__sub_I__Z3vecB5cxx11;std::ios_base::Init::Init 1
```
3.7. info
```
# system information
# ==================
# program version     : uftrace v0.8.1-17-g7820
# recorded on         : Thu Oct 26 22:00:19 2017
# cmdline             : uftrace record a.out 
# cpu info            : Intel(R) Xeon(R) CPU E5-2630 v4 @ 2.20GHz
# number of cpus      : 40 / 40 (online / possible)
# memory info         : 0.6 / 62.7 GB (free / total)
# system load         : 1.00 / 1.07 / 1.13 (1 / 5 / 15 min)
# kernel version      : Linux 4.4.0-92-generic
# hostname            : intel20
# distro              : "Ubuntu 16.04.3 LTS"
#
# process information
# ===================
# number of tasks     : 1
# task list           : 175379
# exe image           : /home/honggyu/uftrace/a.out
# build id            : 0d20761b7f55a32e58dc8aa50337f0285be848eb
# exit status         : exited with code: 0
# elapsed time        : 0.003680066 sec
# cpu time            : 0.000 / 0.000 sec (sys / user)
# context switch      : 1 / 1 (voluntary / involuntary)
# max rss             : 3960 KB
# page fault          : 0 / 212 (major / minor)
# disk iops           : 0 / 16 (read / write)
```