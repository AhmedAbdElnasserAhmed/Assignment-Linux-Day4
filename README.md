# Assignment-Linux-Day4

1. cat /dev/zero > /dev/null &

result:

[1] 9246

2. ps -f -p 9246

result:

UID          PID    PPID  C STIME TTY          TIME CMD
u1          9246    5323 99 15:18 pts/2    02:04:53 cat /dev/zero

3.  ps -f -p 9246 > process_info.txt

output:

cat process_info.txt

result:

UID          PID    PPID  C STIME TTY          TIME CMD
u1          9246    5323 99 15:18 pts/2    02:11:55 cat /dev/zero

4. renice 12 -p 9246

output:
9246 (process ID) old priority 0, new priority 12

5. ps -o pid,ni,cmd -p 9246 >> process_info.txt

output:
cat process_info.txt

result:
UID          PID    PPID  C STIME TTY          TIME CMD
u1          9246    5323 99 15:18 pts/2    02:11:55 cat /dev/zero
    PID  NI CMD
   9246  12 cat /dev/zero

6. kill 9246
output: 
[1]+  Terminated              cat /dev/zero > /dev/null

7. ps -p 9246

output:

    PID TTY          TIME CMD


