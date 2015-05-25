# DNS
masons.tomsk.ru www.masons.tomsk.ru

# Развёртывание
Завели пользователя _masons_ всё делаем из под него.

Есть X11:
 * на сервере в _/etc/ssh/sshd_config_ выставить `X11Forwarding yes`
 * убедиться что на сервере есть xauth:

_____
    masons@masons:~$ which xauth
    /usr/bin/xauth
     

Установлено согласно [инструкции](https://github.com/osboo/masonsmafia#%D0%A0%D0%B0%D0%B7%D0%B2%D1%91%D1%80%D1%82%D1%8B%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B0)

Также ставили:
 * ~~phpmyadmin~~
 * monit

## ~~phpmyadmin~~
~~Включается на время когда надо поработать с базой.~~

~~Апач настроен на прослушивание 81 порта специально ради phpmyadmin (http://www.masons.tomsk.ru:81/phpmyadmin).~~

В базе заведен пользователь _masons_ (прошит в исходниках).
Рабочая БД называется _masons_

В обычном режиме работает только MySQL~~, апач и phpmyadmin отключены~~.

## monit
    set daemon 120
    set logfile /var/log/monit.log
    <smtp is not public>
    set alert osboo.osboo@gmail.com
    set eventqueue
        basedir /var/lib/monit/events # set the base directory where events will be stored
        slots 100                     # optionally limit the queue size

подключен доступ из сети для монита

    check system masons.tomsk.ru
        if loadavg (1min) > 4 then alert
        if loadavg (5min) > 2 then alert
        if memory usage > 75% then alert
        if swap usage > 25% then alert
        if cpu usage (user) > 70% then alert
        if cpu usage (system) > 30% then alert
        if cpu usage (wait) > 20% then alert

    # nginx
    check process nginx with pidfile /var/run/nginx.pid
        start program = "/etc/init.d/nginx start"
        stop  program = "/etc/init.d/nginx stop"
        if failed host 127.0.0.1 port 80 then restart
        if cpu is greater than 40% for 2 cycles then alert
        if cpu > 60% for 5 cycles then restart 
        if 5 restarts within 5 cycles then timeout

    # mysql
    check process mysqld with pidfile /var/run/mysqld/mysqld.pid
        group database
        start program = "/etc/init.d/mysql start"
        stop program = "/etc/init.d/mysql stop"
        if failed host 127.0.0.1 port 3306 then restart
        if 5 restarts within 5 cycles then timeout

    #node
    check host node with address 127.0.0.1
        start "/sbin/start masonsapp"
        stop "/sbin/stop masonsapp"
        if failed host 127.0.0.1 port 3000 protocol http then restart
        if 5 restarts within 5 cycles then timeout


## Upstart config
    #/etc/init/masonsapp.conf
    description "Masons mafia statistics Node"
    author "osboo"

    start on startup
    stop on shutdown

    script
            cd /home/masons/masonsmafia
	    coffee -c src/ && coffee -c -o src/static/js src/client && coffee src/server/app.coffee >> log.txt 2>&1
    end script

## Nginx
    upstream masons.tomsk.ru {
        server 127.0.0.1:3000;
    }

    # the nginx server instance
    server {
        listen 0.0.0.0:80;
        server_name masons.tomsk.ru www.masons.tomsk.ru;
        access_log /var/log/nginx/masonsapp.log;
        error_log /var/log/nginx/masons.tomsk.ru debug;

        location ~ /\. {
	    deny all;
        }

        location / {
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header Host $http_host;
          proxy_set_header X-NginX-Proxy true;

          proxy_pass http://masons.tomsk.ru/;
          proxy_redirect off;
        }

        location /css/ {
            root /home/masons/masonsmafia/src/static;
        }

        location /js/ {
            root /home/masons/masonsmafia/src/static;
        }

        location /json/ {
            root /home/masons/masonsmafia/src/static;
        }

        location /fonts/ {
            root /home/masons/masonsmafia/src/static;
        }

        location /img/ {
            root /home/masons/masonsmafia/src/static;
        }
     }
