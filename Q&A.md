# java进程内存问题排查
## 现象随着时间推移，可用内存变少
### 查看内存`cat /proc/[PID]/status`
### 查看内存分配`cat /proc/7325/smaps > smaps.txt`，或者`less /proc/7325/smaps`