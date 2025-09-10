## **Шаг1. Настройте сервер так, чтобы в журнал сообщений сбрасывалась информация о блокировках, удерживаемых более 200 миллисекунд. Воспроизведите ситуацию, при которой в журнале появятся такие сообщения.**
**Значения по умолчанию параметров log_lock_waits и deadlock_timeout:**
```
postgres=# show log_lock_waits;
 log_lock_waits
----------------
 off
(1 row)
```
**Настраиваем параметры из дз:**
```
postgres=# show log_lock_waits;
 log_lock_waits
----------------
 on
(1 row)

postgres=# show deadlock_timeout;
 deadlock_timeout
------------------
 200ms
(1 row)
```
## **Шаг2. Смоделируйте ситуацию обновления одной и той же строки тремя командами UPDATE в разных сеансах. Изучите возникшие блокировки в представлении pg_locks и убедитесь, что все они понятны. Пришлите список блокировок и объясните, что значит каждая.**
**Создание базы данных и таблицы**
```
postgres=# create database test_locks;
CREATE DATABASE
postgres=# \c
You are now connected to database "postgres" as user "postgres".
postgres=# create table accounts (acc_no integer PRIMARY KEY, amount numeric);
CREATE TABLE
postgres=# insert into accounts values (1,1000.00),(2,2000.00),(3,3000.00);
INSERT 0 3
```
**Выведу активные блокировки:**
```
test_locks=# select pg_backend_pid();
 pg_backend_pid
----------------
          17913
(1 row)

test_locks=# SELECT locktype, relation::REGCLASS, virtualxid AS virtxid, transactionid AS xid, mode, granted FROM pg_locks WHERE pid = 17913;
  locktype  | relation | virtxid | xid |      mode       | granted
------------+----------+---------+-----+-----------------+---------
 relation   | pg_locks |         |     | AccessShareLock | t
 virtualxid |          | 3/213   |     | ExclusiveLock   | t
(2 rows)
```
**Запущу транзакцию в новом сеансе и обновлю строку, чтобы посмотреть на новые блокировки:**
```
test_locks=#  begin;
BEGIN
test_locks=*# UPDATE accounts SET amount = amount + 100 WHERE acc_no = 1;
UPDATE 1
test_locks=*# SELECT locktype, relation::REGCLASS, virtualxid AS virtxid, transactionid AS xid, mode, granted FROM pg_locks WHERE pid = 31816;
 locktype | relation | virtxid | xid | mode | granted
----------+----------+---------+-----+------+---------
(0 rows)

test_locks=*# select pg_backend_pid();
 pg_backend_pid
----------------
          34153
(1 row)

test_locks=*# SELECT locktype, relation::REGCLASS, virtualxid AS virtxid, transactionid AS xid, mode, granted FROM pg_locks WHERE pid = 34153;
   locktype    |      relation       | virtxid |   xid   |       mode       | granted
---------------+---------------------+---------+---------+------------------+---------
 relation      | pg_locks            |         |         | AccessShareLock  | t
 relation      | accounts_acc_no_idx |         |         | RowExclusiveLock | t
 relation      | accounts_pkey       |         |         | RowExclusiveLock | t
 relation      | accounts            |         |         | RowExclusiveLock | t
 virtualxid    |                     | 6/49    |         | ExclusiveLock    | t
 transactionid |                     |         | 2503529 | ExclusiveLock    | t
(6 rows)

```

**Открою новую сессию и попробую создать индекс для поля acc_no integer PRIMARY KEY: Начинаем новую транзакцию**
```
test_locks=# select pg_backend_pid();
 pg_backend_pid
----------------
          18275
(1 row)

test_locks=# begin;
BEGIN
test_locks=*# CREATE INDEX ON accounts(acc_no);

```
**Смотрим, на какую блокировку он ссылается (в первом сеансе делаем запрос) и находим номер блокирующего процесса:**
```
test_locks=# SELECT locktype, relation::REGCLASS, virtualxid AS virtxid, transactionid AS xid, mode, granted FROM pg_locks WHERE pid = 18275;
  locktype  | relation | virtxid | xid |     mode      | granted
------------+----------+---------+-----+---------------+---------
 virtualxid |          | 5/17    |     | ExclusiveLock | t
 relation   | accounts |         |     | ShareLock     | f
(2 rows)

test_locks=# SELECT pg_blocking_pids(18275);
 pg_blocking_pids
------------------
 {34153}
(1 row)

test_locks=# SELECT * FROM pg_stat_activity WHERE pid = ANY(pg_blocking_pids(18275)) \gx
-[ RECORD 1 ]----+---------------------------------------------------------------------------------------------------------------------------------
datid            | 24672
datname          | test_locks
pid              | 34153
leader_pid       |
usesysid         | 10
usename          | postgres
application_name | psql
client_addr      |
client_hostname  |
client_port      | -1
backend_start    | 2025-09-10 13:09:48.165054+00
xact_start       | 2025-09-10 13:10:31.788404+00
query_start      | 2025-09-10 13:14:19.630493+00
state_change     | 2025-09-10 13:14:19.63069+00
wait_event_type  | Client
wait_event       | ClientRead
state            | idle in transaction
backend_xid      | 2503529
backend_xmin     |
query_id         |
query            | SELECT locktype, relation::REGCLASS, virtualxid AS virtxid, transactionid AS xid, mode, granted FROM pg_locks WHERE pid = 34153;
backend_type     | client backend
```

**Когда мы завершим транзакцию во второй сессии, в третьей сессии будет выполнена транзакция по созданию индекса.**

## **Шаг 3. Взаимоблокировка трёх транзакций:**
**Создаю таблицу в базе данных test_lock и вставляю в нее данные:**
```
test_locks=# create table public.zoo (zoo_id integer, zoo_name text, zoo_animal_population integer);
CREATE TABLE
test_locks=# insert into public.zoo (zoo_id, zoo_name, zoo_animal_population) values (1, 'Moscow_zoo', 1000), (2, 'Germany_zoo', 1000), (3, 'Japanese_zoo', 1000);
INSERT 0 3
```
**Запускаю 3 сеанса транзакций:**

1 транзакция
```
test_locks=# BEGIN;
BEGIN
test_locks=*# update public.zoo
set zoo_animal_population = zoo_animal_population + 1000
where zoo_id = 1;
UPDATE 1
```
2 транзакция

```
test_locks=# BEGIN;
BEGIN
test_locks=*# update public.zoo
set zoo_animal_population = zoo_animal_population + 1000
where zoo_id = 2;
UPDATE 1

```
3 транзакция
```
test_locks=# BEGIN;
BEGIN
test_locks=*# update public.zoo
set zoo_animal_population = zoo_animal_population + 1000
where zoo_id = 3;
UPDATE 1
```
Далее еще один круг:

1 транзакция 
```
test_locks=*# update public.zoo
set zoo_animal_population = zoo_animal_population - 100
where zoo_id = 2;

```

2 транзакция 
```
test_locks=*# update public.zoo
set zoo_animal_population = zoo_animal_population - 200
where zoo_id = 3;
```

3 транзакция
```
test_locks=*# update public.zoo
set zoo_animal_population = zoo_animal_population - 300
where zoo_id = 1;

```

В третьем сеансе получили ошибку:
```
ERROR:  deadlock detected
DETAIL:  Process 18275 waits for ShareLock on transaction 2503538; blocked by process 17913.
Process 17913 waits for ShareLock on transaction 2503539; blocked by process 34153.
Process 34153 waits for ShareLock on transaction 2503540; blocked by process 18275.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,8) in relation "zoo"
```
## **Шаг4.Могут ли две транзакции, выполняющие единственную команду UPDATE одной и той же таблицы (без where), заблокировать друг друга?**

Две транзакции, одновременно выполняющие операцию UPDATE над одной и той же таблицей без использования предложения WHERE, могут столкнуться с взаимоблокировкой. Это происходит, когда одна транзакция обновляет строки в одном порядке, а другая - в противоположном. Такая ситуация, хоть и редкая, может возникнуть, если система управления базами данных (СУБД) выбирает разные планы выполнения запросов для каждой транзакции. Например, одна транзакция может читать таблицу последовательно, а другая - использовать индекс для доступа к строкам.