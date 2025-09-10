## **Шаг 1. Cоздайте новый кластер PostgresSQL 14 и зайдите в созданный кластер под пользователем postgres**
```
postgres@otus:~$ psql
psql (14.18 (Ubuntu 14.18-1.pgdg22.04+1))
Type "help" for help.
```
## **Шаг 2. создайте новую базу данных testdb**
```
postgres=# create database testdb;
CREATE DATABASE
```
## **Шаг 3. зайдите в созданную базу данных под пользователем postgres и создайте новую схему testnm**
```
postgres=# \c testdb
You are now connected to database "testdb" as user "postgres".
testdb=# create schema testnm;
CREATE SCHEMA
```
## Шаг 4. **создайте новую таблицу t1 с одной колонкой c1 типа integer вставьте строку со значением c1=1**
```
testdb=# create table testnm.t1 (c1 integer);
CREATE TABLE
```
```
testdb=# insert into testnm.t1 values (1);
INSERT 0 1
```
## **Шаг 5. Создайте новую роль readonly**
```
testdb=# create role readonly;
CREATE ROLE
```
## **Шаг 6. Дайте новой роли право на подключение к базе данных testdb**
```
testdb=# grant connect on database testdb to readonly;
GRANT
```
## **Шаг 7. Дайте новой роли право на использование схемы testnm**
```
testdb=# grant usage on schema testnm to readonly;
GRANT
```
## **Шаг 8. Дайте новой роли право на select для всех таблиц схемы testnm**
```
testdb=# grant select on all tables in schema testnm to readonly;
GRANT
```
## **Шаг 9. Создайте пользователя testread с паролем test123**
```
testdb=# create user testread with password 'test123';
CREATE ROLE
```
## **Шаг 10. Дайте роль readonly пользователю testread**
```
testdb=# grant readonly to testread;
GRANT ROLE
```
## **Шаг 11. Зайдите под пользователем testread в базу данных testdb**
**Зайти не получилось**
```
postgres=# \c testdb testread\
connection to server on socket "/var/run/postgresql/.s.PGSQL.5432" failed: FATAL:  Peer authentication failed for user "testread"
```
**Ошибка из-за конфига pg_hba**
После изменения метода аунтификации с ***peer*** на ***md5*** **в строчке 
```
 # "local" is for Unix domain socket connections only
local   all             all                                     md5
```
**Зайти удалось**
```
\c testdb testread
Password for user testread:
You are now connected to database "testdb" as user "testread".
testdb=>
```
## **Шаг 12. Сделайте select * from t1**
```
testdb=> select * from testnm.t1;
 c1
----
  1
(1 row)
```
**Получилось выполнить select т.к изначально создал таблицу в схеме testnm**

## **Шаг 12. Создание таблицы create table t2(c1 integer); insert into t2 values (2)**

```
testdb=> create table t2(c1 integer); insert into t2 values (2);
CREATE TABLE
INSERT 0 1
```
**Команда отработала т.к при создании нового пользователя всегда добавляется роль *public*
Новый пользователь по умолчанию имеет право создавать объекты в схеме *public* при условии наличия у него прав на подключение к конкретной базе данных**

## **Шаг 13. Отзыв прав**
```
testdb=# revoke create on schema public from public;
REVOKE
testdb=# revoke all on database testdb from public;
REVOKE
```
**Пробую создать еще одну таблицу**
```
testdb=> create table t3(c1 integer); insert into t2 values (2);
ERROR:  permission denied for schema public
```
**Теперь пользователь не может создать таблицу в схеме *public***