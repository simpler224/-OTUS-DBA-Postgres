## **Шаг 1. Создать БД для тестов: выполнить pgbench -i postgres Запустить pgbench -c8 -P 6 -T 60 -U postgres postgres**
**Виртуальная машина настроена со следующими характеристиками**
```
CPU: 2core
RAM: 2GB
sdd: 25GB
```
**Вывод pgbench**
```
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 8
number of threads: 1
maximum number of tries: 1
duration: 60 s
number of transactions actually processed: 68502
number of failed transactions: 0 (0.000%)
latency average = 7.005 ms
latency stddev = 1.738 ms
initial connection time = 16.249 ms
tps = 1141.642385 (without initial connection time)
```
## **Шаг 2. Применить параметры настройки PostgreSQL из прикрепленного к материалам занятия файла и протестировать заново**
**Конфиг из урока**
```
max_connections = 40
shared_buffers = 1GB
effective_cache_size = 3GB
maintenance_work_mem = 512MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 500
random_page_cost = 4
effective_io_concurrency = 2
work_mem = 6553kB
min_wal_size = 4GB
max_wal_size = 16GB
```
**Вывод pgbench**
```
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 8
number of threads: 1
maximum number of tries: 1
duration: 60 s
number of transactions actually processed: 69518
number of failed transactions: 0 (0.000%)
latency average = 6.903 ms
latency stddev = 1.623 ms
initial connection time = 17.723 ms
tps = 1158.509527 (without initial connection time)

```
**Показатель tps немного ухудшился, но количество успешно обработанных транзакций увеличилось, а показатель latency практически не изменился.**

## **Шаг 3. Создать таблицу с текстовым полем и заполнить случайными или сгенерированными данным в размере 1млн строк**

**Создал таблицу и добавил 1000000 строк**
```
CREATE TABLE test(
  id serial,
  fio char(100));
CREATE TABLE
```
```
postgres=# INSERT INTO test(fio) SELECT 'noname' FROM generate_series(1,1000000);
INSERT 0 1000000
```
**Размер таблицы**
```
postgres=# SELECT pg_size_pretty(pg_total_relation_size('test'));
 pg_size_pretty
----------------
 135 MB
(1 row)
```
**5 раз обновить все строчки и добавить к каждой строчке любой символ**
```
postgres=# update test set fio = '1';
UPDATE 1000000
postgres=# update test set fio = '1';
UPDATE 1000000
postgres=# update test set fio = '1';
UPDATE 1000000
postgres=# update test set fio = '1';
UPDATE 1000000
postgres=# update test set fio = '1';
UPDATE 1000000
```
**Просмотр мертвых строк в таблице и когда последний раз проходил автовакум**
```
postgres=# SELECT relname, n_live_tup, n_dead_tup, trunc(100*n_dead_tup/(n_live_tup+1))::float "ratio%", last_autovacuum
FROM pg_stat_user_TABLEs WHERE relname = 'test';
 relname | n_live_tup | n_dead_tup | ratio% |        last_autovacuum
---------+------------+------------+--------+-------------------------------
 test    |    1000000 |          0 |      0 | 2025-08-29 13:12:43.644669+00
```
**5 раз обновить все строчки и добавить к каждой строчке любой символ**
```
update test set fio = '2';
UPDATE 1000000
postgres=# update test set fio = '2';
UPDATE 1000000
postgres=# update test set fio = '2';
UPDATE 1000000
postgres=# update test set fio = '2';
UPDATE 1000000
postgres=# update test set fio = '2';
UPDATE 1000000
```
**Посмотреть размер файла с таблицей**
```
 SELECT relname, n_live_tup, n_dead_tup, trunc(100*n_dead_tup/(n_live_tup+1))::float "ratio%", last_autovacuum
FROM pg_stat_user_TABLEs WHERE relname = 'test';
 relname | n_live_tup | n_dead_tup | ratio% |        last_autovacuum
---------+------------+------------+--------+-------------------------------
 test    |    1000000 |          0 |      0 | 2025-08-29 13:16:47.399749+00
(1 row)
```
**Отключить Автовакуум на конкретной таблице**
```
postgres=# ALTER TABLE test SET (autovacuum_enabled = off);
ALTER TABLE
```
**10 раз обновить все строчки и добавить к каждой строчке любой символ**
```
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
postgres=# update test set fio = '3';
UPDATE 1000000
```
**Посмотреть размер файла с таблицей**
```
postgres=# SELECT relname, n_live_tup, n_dead_tup, trunc(100*n_dead_tup/(n_live_tup+1))::float "ratio%", last_autovacuum
FROM pg_stat_user_TABLEs WHERE relname = 'test';
 relname | n_live_tup | n_dead_tup | ratio% |        last_autovacuum
---------+------------+------------+--------+-------------------------------
 test    |    1000000 |    9998277 |    999 | 2025-08-29 13:16:47.399749+00
(1 row)
```

## Заключение:
**Автовакум нужен для удаления мертвых строк, которые переполняют хранилище и замедляют производительность запросов.**
