## **Шаг 1. Настройка выполнения контрольной точки раз в 30 секунд.**
```
postgres=# SHOW checkpoint_timeout;
 checkpoint_timeout
--------------------
 30s
(1 row)
```

## **Шаг 2. Подача нагрузки 10 минут с помощью утилиты pgbench.** 
```
postgres@otus:~$ pgbench -i postgres
dropping old tables...
creating tables...
generating data (client-side)...
100000 of 100000 tuples (100%) done (elapsed 0.10 s, remaining 0.00 s)
vacuuming...
creating primary keys...
done in 0.25 s (drop tables 0.01 s, create tables 0.01 s, client-side generate 0.13 s, vacuum 0.04 s, primary keys 0.06 s).
postgres@otus:~$ pgbench -c 8 -j 8 -P 30 -T 600 -U postgres postgres
pgbench (15.14 (Ubuntu 15.14-1.pgdg22.04+1))
starting vacuum...end.
progress: 30.0 s, 1186.1 tps, lat 6.740 ms stddev 1.400, 0 failed
progress: 60.0 s, 1186.5 tps, lat 6.743 ms stddev 1.444, 0 failed
progress: 90.0 s, 1183.7 tps, lat 6.758 ms stddev 1.436, 0 failed
progress: 120.0 s, 1174.0 tps, lat 6.814 ms stddev 1.493, 0 failed
progress: 150.0 s, 1174.6 tps, lat 6.810 ms stddev 1.463, 0 failed
progress: 180.0 s, 1180.8 tps, lat 6.775 ms stddev 1.500, 0 failed
progress: 210.0 s, 1190.4 tps, lat 6.720 ms stddev 1.399, 0 failed
progress: 240.0 s, 1190.3 tps, lat 6.720 ms stddev 1.453, 0 failed
progress: 270.0 s, 1162.4 tps, lat 6.882 ms stddev 1.587, 0 failed
progress: 300.0 s, 1153.7 tps, lat 6.934 ms stddev 1.515, 0 failed
progress: 330.0 s, 1144.0 tps, lat 6.993 ms stddev 1.613, 0 failed
progress: 360.0 s, 1146.9 tps, lat 6.975 ms stddev 1.505, 0 failed
progress: 390.0 s, 1141.1 tps, lat 7.010 ms stddev 1.544, 0 failed
progress: 420.0 s, 1132.7 tps, lat 7.062 ms stddev 2.513, 0 failed
progress: 450.0 s, 1153.3 tps, lat 6.936 ms stddev 2.965, 0 failed
progress: 480.0 s, 1159.0 tps, lat 6.902 ms stddev 1.556, 0 failed
progress: 510.0 s, 1162.2 tps, lat 6.883 ms stddev 1.475, 0 failed
progress: 540.0 s, 1172.1 tps, lat 6.825 ms stddev 1.465, 0 failed
progress: 570.0 s, 1155.7 tps, lat 6.922 ms stddev 1.518, 0 failed
progress: 600.0 s, 1139.3 tps, lat 7.021 ms stddev 1.545, 0 failed
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 8
number of threads: 8
maximum number of tries: 1
duration: 600 s
number of transactions actually processed: 698678
number of failed transactions: 0 (0.000%)
latency average = 6.870 ms
latency stddev = 1.665 ms
initial connection time = 16.941 ms
tps = 1164.441710 (without initial connection time)
```


## **Шаг 3. Измерьте, какой объем журнальных файлов был сгенерирован за это время. Оцените, какой объем приходится в среднем на одну контрольную точку.**
Был создан лог-файл размером 11 КБ (килобайт). По умолчанию каждый файл журнала предварительной записи (WAL) в PostgreSQL занимает 16 МБ.
```
postgres@otus:/var/log/postgresql$ ls -lh
total 28K
-rw-r----- 1 postgres adm 11K Sep  2 14:10 postgresql-15-main.log
-rw-r----- 1 postgres adm 14K Sep  2 13:02 postgresql-15-main.log.1
```
## **Шаг 4. Проверка данных статистики**
```
postgres=# SELECT * FROM pg_stat_bgwriter;
-[ RECORD 1 ]---------+------------------------------
checkpoints_timed     | 187
checkpoints_req       | 5
checkpoint_write_time | 3240839
checkpoint_sync_time  | 747
buffers_checkpoint    | 280908
buffers_clean         | 48593
maxwritten_clean      | 485
buffers_backend       | 380038
buffers_backend_fsync | 0
buffers_alloc         | 331253
stats_reset           | 2025-08-26 16:06:58.113301+00
```
## **Шаг 5. Сравниние tps в синхронном/асинхронном режиме утилитой pgbench.**
**Синхронный режим:**
```
postgres=# SHOW synchronous_commit;
 synchronous_commit
--------------------
 on
(1 row)
```
```
postgres@otus:/var/log/postgresql$ pgbench -c 8 -j 6 -P 30 -T 120 -U postgres postgres
pgbench (15.14 (Ubuntu 15.14-1.pgdg22.04+1))
starting vacuum...end.
progress: 30.0 s, 1176.6 tps, lat 6.794 ms stddev 1.414, 0 failed
progress: 60.0 s, 1062.9 tps, lat 7.527 ms stddev 5.697, 0 failed
progress: 90.0 s, 1178.8 tps, lat 6.787 ms stddev 1.404, 0 failed
progress: 120.0 s, 1157.5 tps, lat 6.911 ms stddev 1.471, 0 failed
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 8
number of threads: 6
maximum number of tries: 1
duration: 120 s
number of transactions actually processed: 137281
number of failed transactions: 0 (0.000%)
latency average = 6.992 ms
latency stddev = 3.034 ms
initial connection time = 15.957 ms
tps = 1143.929440 (without initial connection time)
```
**Асинхронный режим**
```
postgres=# SHOW synchronous_commit;
 synchronous_commit
--------------------
 off
(1 row)
```
```
postgres@otus:~$ pgbench -c 8 -j 6 -P 30 -T 120 -U postgres postgres
pgbench (15.14 (Ubuntu 15.14-1.pgdg22.04+1))
starting vacuum...end.
progress: 30.0 s, 2561.5 tps, lat 3.121 ms stddev 0.430, 0 failed
progress: 60.0 s, 2552.8 tps, lat 3.134 ms stddev 0.460, 0 failed
progress: 90.0 s, 2583.4 tps, lat 3.096 ms stddev 0.399, 0 failed
progress: 120.0 s, 2534.5 tps, lat 3.156 ms stddev 0.506, 0 failed
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 8
number of threads: 6
maximum number of tries: 1
duration: 120 s
number of transactions actually processed: 306974
number of failed transactions: 0 (0.000%)
latency average = 3.127 ms
latency stddev = 0.452 ms
initial connection time = 16.731 ms
tps = 2558.251614 (without initial connection time)
```
***tps - в асинхронном почти в два раза больше чем в синхронном***

**При синхронном режиме — при фиксации транзакции продолжение работы невозможно до тех пор, пока все записи журнала об этой транзакции не окажутся на диске.**

**При асинхронном режиме транзакция завершается немедленно, журнал записывается в фоновом режиме. Асинхронная запись эффективнее синхронной, поскольку фиксация изменений не ожидает завершения записи. Однако надёжность снижается, и зафиксированные данные могут быть утеряны в случае сбоя.**

**В реальности оба этих режима работают совместно. Даже при синхронной фиксации журнальные записи долгой транзакции будут записываться асинхронно, чтобы освободить буферы WAL.**

## **Шаг 6. Создание нового класстера с включенной контрольной суммой страниц.** 
**Создал новый кластер с включенной контрольной суммой страниц, cоздал таблицу, вставил несколько значений, включил кластер, изменил пару байт в таблице, включил кластер и сделал выборку из таблицы:**

*При выполнении этих действий возникла ошибка из-за несовпадения контрольной суммы страниц:*
```
page verification failed, calculated checksum 23134 but expected 3553
```
*Чтобы проигнорировать проблему, можно включить параметр ignore_checksum_failure.*