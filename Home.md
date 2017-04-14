### After ssh config now start to install LAMP

Step 1: Install Apache and Allow in Firewall
```
$ sudo apt-get update
$ sudo apt-get install apache2

$ sudo /etc/init.d/apache2 restart
$ sudo /etc/init.d/mysql start   // stop - restart
$sudo dpkg-reconfigure mysql-server-5.6   //reconfig password


```
## Port viewing in Linux

```
netstat -tlpn
```
