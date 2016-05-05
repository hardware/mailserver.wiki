# Admin password lost ?

If you have lost your postfixadmin main account password, you can generate a new one like this :

Get salted-hash :
```
doveadm pw -s SHA512-CRYPT -p YOUR_NEW_PASSWORD | sed 's/{SHA512-CRYPT}//'
```

And edit database :
```
docker exec -it mondedie-mariadb bash

# mysql -u root -p

mysql> use postfix;
mysql> UPDATE admin SET password = 'HASH' WHERE username = 'user@domain.tld';

Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> quit

exit
```