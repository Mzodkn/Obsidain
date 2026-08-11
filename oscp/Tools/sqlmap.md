

| command        | perpos                 | E.X          |
| -------------- | ---------------------- | ------------ |
| -u             | URL                    |              |
| -p             | Vuln Parm              | -p id,name   |
| --dbms         | db taybe               | --dbms=mysql |
| --dump         | dump all the tables    |              |
| --os-shell     | execute command shell  |              |
| --risk         | if the is filtering    | --risk 3     |
| --level        | if the is filtering    | --level 5    |
| --ramdom-agent | if the server blocking |              |


```bash
sqlmap -u http://10.11.0.22/debug.php?id=1 -p "id"
```

[[Bugs/sql|sql]]