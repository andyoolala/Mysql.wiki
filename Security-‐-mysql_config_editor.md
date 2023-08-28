## How to Use

```bash
$> mysql_config_editor --help
```

## setup a profile

```bash
$>mysql_config_editor set 
--login-path='andyroot' 
--user='root'
--host='127.0.0.1'
--socket='/var/lib/mysql/mysql.sock'
--port=3306
--password  

Enter password:
```

## login Mysql with no password prompt

```bash
$> mysql --login-path='andyroot'
 Welcome to the MySQL monitor. Commands end with ; or \g.
 mysql>
```

## List profiles

```bash
$> mysql_config_editor print --all
 [andyroot]
 user = root
 password = *****
 host = 127.0.0.1
 socket = /var/lib/mysql/mysql.sock
 port = 3306
```
> the password is masked