## **Шаг 1. Развернуть вм и поставить на нее Postgres 15.**
```
postgres@otus:~$ psql
psql (15.14 (Ubuntu 15.14-1.pgdg22.04+1))
Type "help" for help.

postgres=#
```
## **Шаг 2. Настроить кластер PostgreSQL 15 на максимальную производительность не обращая внимание на возможные проблемы с надежностью в случае аварийной перезагрузки виртуальной машины**

**До изменения конфигурации**
```
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 50
number of threads: 2
maximum number of tries: 1
duration: 600 s
number of transactions actually processed: 341241
number of failed transactions: 0 (0.000%)
latency average = 87.542 ms
latency stddev = 29.658 ms
initial connection time = 104.545 ms
tps = 568.677786 (without initial connection time)
```
**После изменения конфигурации с помощью калькулятора PGTUNE**
```
# DB Version: 15
# OS Type: linux
# DB Type: oltp
# Total Memory (RAM): 2048 MB
# Data Storage: ssd

max_connections = 300
shared_buffers = 512MB
effective_cache_size = 1536MB
maintenance_work_mem = 128MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 873kB
huge_pages = off
min_wal_size = 2GB
max_wal_size = 8GB
```

```transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 50
number of threads: 2
maximum number of tries: 1
duration: 600 s
number of transactions actually processed: 342213
number of failed transactions: 0 (0.000%)
latency average = 87.283 ms
latency stddev = 27.891 ms
initial connection time = 91.025 ms
tps = 570.286850 (without initial connection time)
```

**TPS увеличился с 568 до 570 и  уменьшился показатель задержки**