# Управление процессами 
    
Задание: Реализация аналога ps ax 

    Создать скрипт, который получает информацию о процессах через файловую систему /proc.
    Реализовать вывод ледующих полей: PID, PPID, состояние процесса, имя или команда запуска.

1. Определяем как выглядит вывод `ps ax` с требуемыми полями

   ```
   ps ax -o pid,ppid,stat,comm | head 
   ```
   результат

   ```
       PID    PPID STAT COMMAND
         1       0 Ss   systemd
         2       0 S    kthreadd
         3       2 S    pool_workqueue_release
         4       2 I<   kworker/R-rcu_g
         5       2 I<   kworker/R-rcu_p
         6       2 I<   kworker/R-slub_
         7       2 I<   kworker/R-netns
        10       2 I<   kworker/0:0H-events_highpri
        11       2 I    kworker/u4:0-scsi_tmf_1
   ```

2. посмотрим файл `stat` для какого-нибудь процесса, напрмиер с PID 3 `cat /proc/3/stat

   ```
   3 (pool_workqueue_release) S 2 0 0 0 -1 2129984 0 0 0 0 0 0 0 0 20 0 1 0 19 0 0 18446744073709551615 0 0 0 0 0 0 0 2147483647 0 0 0 0 17 0 0 0 0 0 0 0 0 0 0 0 0 0 0
   ```

   видно совпадение по первцым четырем параметрам, правда в другом порядке

   проверим догадку:
   ```
   awk '{print $1, $2, $3, $4}' /proc/3/stat
   ```
   получили результат
   ```
   3 (pool_workqueue_release) S 2
   ```

   проверяем на процессе 4:
   ```
   awk '{print $1, $2, $3, $4}' /proc/4/stat
   4 (kworker/R-rcu_g) I 2
   ```
   тиражируем для вывода всех процессов, подгоняя порядок под нужный нам и сортируя
   ```
   awk '{print $1, $4, $3, $2}' /proc/*/stat | sort -n
   ```
   Результат
   ```
   1 0 S (systemd)
   2 0 S (kthreadd)
   3 2 S (pool_workqueue_release)
   4 2 I (kworker/R-rcu_g)
   5 2 I (kworker/R-rcu_p)
   6 2 I (kworker/R-slub_)
   7 2 I (kworker/R-netns)
   10 2 I (kworker/0:0H-events_highpri)
   11 2 I (kworker/u4:0-scsi_tmf_1)
   12 2 I (kworker/R-mm_pe)
   13 2 I (rcu_tasks_kthread)
   ```
3. Создаем скрипт `ps.sh` очищая вывод от лишних символов и подбирая нужные оступы:

   ```
   echo -e 'PID  PPID STAT\tCOMMAND'
   awk '{gsub(/["(),]/, "", $2); print $1, "\t" $4, $3, "\t" $2}' /proc/[0-9]*/stat | sort -n
   ```
   сравнительный результат работы команды `ps ax -o pid,ppid,stat,comm` и работы нашего скрипта

   ![img.png](https://github.com/leaf013/OHW-1-10/blob/main/ps.png)



## Структура проекта
* `README.md` — документация проекта.
