## Establishing connection
```sql
function pdo_mysql(){
$servername = "localhost";
$username = "moz";
$password = "moazsql123";
$dbname = "users";
try {
return new PDO('mysql:host=' . $servername . ';dbname=' . $dbname . ';charset=utf8', $username, $password);
} catch (PDOException $exception) {
}}
```

## Display tables

```sql
$pdo = pdo_mysql();
$stmt = $pdo->prepare('SELECT * FROM user_info ');
$stmt->execute();
$user_info = $stmt->fetchAll(PDO::FETCH_ASSOC);
<?php foreach ($user_info as $contact): ?
<tr>
<td><?=$contact['user_id']?></td>
<td><?=$contact['user_n']?></td>
</tr>
```

## Binding 
```sql
$stmt = $pdo->prepare('SELECT * FROM contacts WHERE user=:uname);
$stmt->bindValue(':uname,$anyval, PDO::PARAM_INT);

```

## Insert

```sql

$stmt = $pdo->prepare("INSERT INTO `user_info` (`user_n`, `user_e`) VALUES (:usern, :email)");
$stmt->bindValue(':usern',$in_n);
$stmt->bindValue(':usern',$in_n); --idk why no pdo
```

## Interacting 
```sql
USE database_name;
drop database security; --Deleting 
DROP USER 'root'@'localhost';
--show data
show databases;
show tabeles;

--Create tables
create table prodc (id int auto_increment primary key,prod_n varchar(30) not null,des varchar(50)null);;

--show coluns in table
desc table ;
describe table ;

--shor 
--------------order by 1 firest col 2 secon ..
select * from users order by id decs --
-------Like
select * from users where id like 'sahm__'


----JOINS
--inner join to include other data
select * from soaq inner join users.cid = prod.id; --the matching columns

left join --for firest table 
right join -- second table 
full oter join -- all the data
 

--to link to another column in athor data 
create table products(id int(30) primary key ,cid int,constraint cat_id foreign key (cid) references prodc(id))
--rename 
RENAME TABLE users TO app_users;

--add user and add all priv
CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON *.* TO 'user'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;

--alter new pass
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';

--
```
### Wild Card



| pattern | result      |
| ------- | ----------- |
| 'a%'    | apple,art   |
| 'a_'    | as,an       |
| 'a__'   | ant,add     |
| '%a'    | pizza,z6ra  |
| '_a'    | ma,1a       |
| '%a%'   | again,back` |
| `'_a_'` | car,ban     |


## other Codes
### all users and hosts
SELECT User, Host FROM mysql.user;
### File where php store pass
phpmyaadmin pass
sudo nano /etc/phpmyadmin/config-db.php
### Union
select id,usern from users where id=2 UNION select pass,keyp from users;

