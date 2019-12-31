# **How to Configure MariaDB Replication on Ubuntu 18.04**

Make sure uninstall MariaDB if already on system.

  - Run Following commands:
    ```cmd
    sudo service mysql stop
    sudo apt-get --purge remove "mysql*"
    sudo rm -rf /etc/mysql/
    ```

## **Step 1: Install MariaDB on Ubuntu 18.04 / Debian 9**

We have two nodes which will be used for setting up MariaDB Master-Slave
replication. The first node will act as Master node, while the second
being a Slave.

> Node 1: 2607:f798:f:903::ff

> Node 2: \<slave ipv6\>

The version of MariaDB used in this demonstration is **v10.3.** You can
replace **10.3** with the version of MariaDB you intend to install.

1.  **Install MariaDB 10.3 on Ubuntu 18.04**
    - Use the commands below to have MariaDB 10.3 installed on Ubuntu 18.04 server.
    ```cmd
    sudo apt update
    sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
    sudo add-apt-repository 'deb [arch=amd64] http://mirror.zol.co.zw/mariadb/repo/10.3/ubuntu bionic main'
    sudo apt update
    sudo apt install mariadb-server mariadb-client
    ```

2.  Set root password when prompted
    - New password for the MariaDB "root" user: **rIsMANcYONDIONeI**
    - Repeat password for the MariaDB "root" user: **rIsMANcYONDIONeI**

## **Step 2: Configure MariaDB Master Server**
- Once MariaDB is installed on both servers, login to **Node 1 (Master node)** change Listening address to the actual IP address of the server.

- Edit the file **/etc/mysql/my.cnf** and add the following line under mysqld section.
    ```shell
    #bind-address = 127.0.0.1
    bind-address = 2607:f798:f:903::ff
    ```
- Set the server ID which will be a unique identifier of the master server.
    ```shell
    server-id = 100
    ```
- Create a database replication user
    ```cmd
    mysql -u root -p
    Enter password: rIsMANcYONDIONeI
    ```
    Grant Replication to slave.
    ```sql
    grant replication slave on *.* to mysql_replica_thirdeyeuser@'%' identified by 'icIThedThErEFORe';
    ```
    Result: 
    ```txt
    Query OK, 0 rows affected (0.001 sec)
    ```
    Flush Privileges:
    ```sql
    flush privileges;
    ```
    Result: 
    ```text
    Query OK, 0 rows affected (0.001 sec)
    ```
    ```sql
    exit
    ```

> **Note:** Restart the MariaDB server for changes to take effect.
```cmd
sudo systemctl restart mysql
```
Check status using ss or netstat command.
```cmd
# ss -tunelp | grep 3306
```
> If you have a firewall running, open port **3306**
```cmd
sudo ufw allow 3306
```
## **Step 3: Configure MariaDB Slave Server**
- Login to the slave server/servers and configure MariaDB:
    ```cmd
    sudo vim /etc/mysql/my.cnf
    ```

- Set below values under \[mysqld\] section.
    ```txt
    [mysqld]
    bind-address = <slave ipv6>
    server-id = 101
    log_bin = /var/log/mysql/mariadb-bin
    read_only = 1
    report-host = mariadb-slave1
    expire-logs-days = 7
    ```
- Restart mariadb after the change.
    ```cmd
    sudo systemctl restart mysql
    ```
## **Step 4: Initialize Replication process**

- We should be ready to start Replication process on the slave server. Start by checking Status on the master:
    ```sql
    show master status\G
    ```
    Result:
    ```txt
    *************************** 1. row * **************************
    File: mariadb-bin.000003
    Position: 344
    Binlog_Do_DB:
    Binlog_Ignore_DB:
    1 row in set (0.000 sec)
    ```
    > Take a note of current Master log file and position. Then configure Slave server with details obtained from the master status command.
- Login to MariaDB Slave server as root user and configure connection to the Master server
    ```cmd
    mysql -u root -p
    ```
    ```sql
    CHANGE MASTER TO MASTER_HOST='2607:f798:f:903::ff',MASTER_USER='mysql_replica_thirdeyeuser',
    MASTER_PASSWORD='icIThedThErEFORe',
    MASTER_LOG_FILE='mariadb-bin.000003',
    MASTER_LOG_POS=344;
    ```
- Then start replication on the slave:
    ```sql
    start slave;
    ```
    Result:
    ```txt
    Query OK, 0 rows affected (0.002 sec)
    ```

- To check slave status, use:
    ```sql
    show slave status\G
    ```
    Slave IO and SQL should indicate running state:
    Result: 
    ```txt
    Slave_IO_Running: Yes
    Slave_SQL_Running: Yes
    ```
- Check of process list on the master should also display connections from slave servers.
    ```sql
    select ID,user,host,db,command,time,state from information_schema.processlist order by time desc limit 5;
    ```

## **Step 5: Restore database from Dump.**
- Syntex: 
    ```cmd
    mysql -u username -p password db_name < file.sql
    ```

## ** Step6: Create New User**
- Syntex:
    ```sql
    CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
    GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
    FLUSH PRIVILEGES;
    ```
- Example:
    ```sql
    CREATE USER 'thirdeyedbauser'@'2607:f798:f:903::ff' IDENTIFIED BY 'striTImoUsEncery';
    GRANT ALL PRIVILEGES ON * . * TO 'thirdeyedbauser'@'2607:f798:f:903::ff';
    FLUSH PRIVILEGES;
    ```