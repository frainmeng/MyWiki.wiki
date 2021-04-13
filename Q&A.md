# java进程内存问题排查
## 现象随着时间推移，可用内存变少
 查看内存：`cat /proc/[PID]/status`

 查看内存分配：`cat /proc/[PID]/smaps > smaps.txt`，或者`less /proc/[PID]/smaps`

 查看栈信息：`jstack [PID]`
## 问题定位
 线程增多，大量线程处于blocked状态，线程池错误使用，造成线程越来越多