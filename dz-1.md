### **1 Шаг. Развернуть в VirtualBox OS Ubuntu и установить на нее Субд postgres.** 
### **2 Шаг. Сделать в первой сессии новую таблицу и наполнить ее данными.**
```
create table persons(id serial, first_name text, second_name text); 
insert into persons(first_name, second_name) values('ivan', 'ivanov'); 
insert into persons(first_name, second_name) values('petr', 'petrov'); 
commit;
```
### **3 Шаг. Посмотреть текущий уровень изоляции.**
```
postgres=*# show transaction isolation level;
 transaction_isolation
-----------------------
 read committed
(1 row)

```
*READ COMMITTED На этом уровне транзакция может считывать только те изменения в других параллельных транзакциях, которые уже были зафиксированы. Это защищает нас от грязного чтения, но не защищает от неповторяющегося чтения и фантомного чтения.*
### **4 Шаг. Начать новую транзакцию в обоих сессиях с дефолтным (не меняя) уровнем изоляции.**
**В первой сессии добавить новую запись:**
```
postgres=*# insert into persons(first_name, second_name) values('sergey', 'sergeev');
INSERT 0 1
```
**Во второй сессии сделать**:
```
postgres=# select * from persons;
 id | first_name | second_name
----+------------+-------------
  1 | ivan       | ivanov
  2 | petr       | petrov
(2 rows)
 
 ```
 *Строчка не добавилась т.к не была выполнена команда "commit".*
### **5 Шаг. Завершить первую транзакцию и сделать select from persons во второй сессии.**
```
postgres=*# commit;
COMMIT
```
```
postgres=# select * from persons;
 id | first_name | second_name
----+------------+-------------
  1 | ivan       | ivanov
  2 | petr       | petrov
  3 | sergey     | sergeev
(3 rows)
```
*После потверждения транзации строчка появилась.*
### **6 Шаг. Начать новые но уже repeatable read транзации.**
```
postgres=# set transaction isolation level repeatable read;
SET
```
**В первой сессии добавить новую запись:**
```
postgres=*# insert into persons(first_name, second_name) values('sveta', 'svetova');
INSERT 0 1
```
**Cделать "select * from persons" во второй сессии**
```
postgres=# select * from persons;
 id | first_name | second_name
----+------------+-------------
  1 | ivan       | ivanov
  2 | petr       | petrov
  3 | sergey     | sergeev
(3 rows)
```
*Строчка не добавилась т.к не была выполнена команда "commit". Строчка появится после выполнения commit в первой и второй сессии*
  ```
  postgres=# select * from persons;
 id | first_name | second_name
----+------------+-------------
  1 | ivan       | ivanov
  2 | petr       | petrov
  3 | sergey     | sergeev
  4 | sveta      | svetova
(4 rows)
```



