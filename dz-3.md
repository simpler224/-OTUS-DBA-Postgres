## **Шаг 1.Создайте виртуальную машину c Ubuntu 20.04/22.04 LTS в ЯО/Virtual Box/докере поставьте на нее PostgreSQL 15 через sudo apt**
**Импортировал ключ для подписи репозитория**:
```
sudo apt install curl ca-certificates
sudo install -d /usr/share/postgresql-common/pgdg
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc
```

**Создал файл конфигурации репозитория:**
```
. /etc/os-release
sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt $VERSION_CODENAME-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
```

**Обновил списки пакетов:**
sudo apt update


** Установил postgres-15**
```
sudo apt -y install postgresql-15
```

## **Шаг 2. Проверьте что кластер запущен через sudo -u postgres pg_lsclusters
```
root@otus:/home/gubin# sudo -u postgres pg_lsclusters
Ver Cluster Port Status Owner    Data directory              Log file
15 main    5432 online postgres /var/lib/postgresql/15main /var/log/postgresql/postgresql-15main.log
```
## **Шаг 3. Зайдите из под пользователя postgres в psql и сделайте произвольную таблицу с произвольным содержимым**
```
postgres=# create table test(c1 text);
CREATE TABLE
postgres=# insert into test values('1');
INSERT 0 1
```
## **Шаг 4. Остановите postgres, создайте новый диск к ВМ размером 10GB и добавьте свеже-созданный диск к виртуальной машине**
```
 /dev/sdc                           9.8G   24K  9.3G   1% /mnt/vmdk
```
## **Шаг 5. Перезагрузите инстанс и убедитесь, что диск остается примонтированным**
```
/dev/sdc                           9.8G   24K  9.3G   1% /mnt/vmdk
```
**Добавил UUID диска в системный файл /etc/fstab**

## **Шаг 6. Сделайте пользователя ***postgres*** владельцем ***/mnt/data - chown -R postgres:postgres /mnt/data/*** перенесите содержимое ***/var/lib/postgres/15*** в ***/mnt/data - mv /var/lib/postgresql/15/mnt.data*** и попытайтесь запустить кластер - ***sudo -u postgres pg_ctlcluster 15 main start*****

***Перенес каталог postgres в */mnt/vmdk/*.
В субд зайти не получилось т.к в файле конфигурации *postgres.conf*, в параметре *data_directory* не указал новый путь.***

**После того как изменил путь - субд заработала**
 ## **Шаг 7. Зайдите через через psql и проверьте содержимое ранее созданной таблицы.**
```
  postgres=# select * from test;
 c1
----
 1
(1 row)
```


