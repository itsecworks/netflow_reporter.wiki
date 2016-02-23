Welcome to the netflow_reporter wiki!
***

This is an experiment ONLY of creating netflow reports with jquery and sql database.
The netflow exporter was a Palo Alto Firewall with Netflow Version 9
the netflow collector was a simple perl script.
The rest is just javascript with php...
The good news that the my test was successful, so its worth to make it publicly available.
I need actually many reviews since this is code is not from a real developer :-)

Installation Guide

***

1. Install apache, php, mysql
   - mysql username and password must be changed!
2. Install perl with modules:
   - Net::Flow
   - IO::Socket::INET
   - DBI
3. Configure Palo Alto Firewall for Netflow. Currently only one device can be used.
4. Start the netflow_collector.pl
5. Copy the files (see below) into your DocumentRoot Folder of your Apache webserver.
   - for Clean JQuery Date and Time Picker from here:
     [Clean-jQuery-Date-Time-Picker-Plugin](http://www.jqueryscript.net/time-clock/Clean-jQuery-Date-Time-Picker-Plugin-datetimepicker.html)
   - for Fusion Chart from here:
     [Fusion Chart](http://www.fusioncharts.com/download/)

For Example on my test the DocumentRoot from apache was /var/www/phpmysql:
`````
$ less /etc/apache2/sites-enabled/000-default.conf
...
<VirtualHost *:8081>


        ServerAdmin webmaster2@localhost
        DocumentRoot /var/www/phpmysql
...
`````
File list on webserver:

`````
$ ls -latR /var/www/phpmysql/netflow_reporter/
/var/www/phpmysql/netflow_reporter/:
total 24
drwxr-xr-x 4 root root 4096 Feb 23 22:17 .
-rw-r--r-- 1 root root 3203 Feb 23 22:12 index.html
-rw-r--r-- 1 root root 2842 Feb 23 21:55 get_data.php
drwxr-xr-x 3 root root 4096 Feb 23 16:00 js
drwxr-xr-x 2 root root 4096 Feb 23 15:57 css
drwxr-xr-x 3 root root 4096 Feb 23 15:40 ..

/var/www/phpmysql/netflow_reporter/js:
total 1048
drwxr-xr-x 4 root root   4096 Feb 23 22:17 ..
drwxr-xr-x 3 root root   4096 Feb 23 16:00 .
-rw-r--r-- 1 root root 109769 Feb 23 15:43 jquery.datetimepicker.full.js
-rwxr-xr-x 1 root root 107623 Feb 23 15:36 fusioncharts.charts.js
drwxr-xr-x 2 root root   4096 Feb 23 15:36 themes
-rwxr-xr-x 1 root root 247597 Feb 23 15:36 jquery-2.1.4.js
-rwxr-xr-x 1 root root 587771 Feb 23 15:36 fusioncharts.js

/var/www/phpmysql/netflow_reporter/js/themes:
total 40
drwxr-xr-x 3 root root 4096 Feb 23 16:00 ..
drwxr-xr-x 2 root root 4096 Feb 23 15:36 .
-rwxr-xr-x 1 root root 5693 Feb 23 15:36 fusioncharts.theme.carbon.js
-rwxr-xr-x 1 root root 5718 Feb 23 15:36 fusioncharts.theme.fint.js
-rwxr-xr-x 1 root root 5691 Feb 23 15:36 fusioncharts.theme.ocean.js
-rwxr-xr-x 1 root root 5689 Feb 23 15:36 fusioncharts.theme.zune.js

/var/www/phpmysql/netflow_reporter/css:
total 28
drwxr-xr-x 4 root root  4096 Feb 23 22:17 ..
drwxr-xr-x 2 root root  4096 Feb 23 15:57 .
-rw-r--r-- 1 root root 18420 Feb 23 15:36 jquery.datetimepicker.css
`````