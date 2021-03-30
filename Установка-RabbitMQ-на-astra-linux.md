Устанавливаем rabbitmq-server командой `apt update && apt install rabbitmq-server`

**Базовая настройка:**

1. Включаем менеджер очередей `rabbitmq-plugins enable rabbitmq_management`
2. Добавление пользователя для RabbitMQ:
    * `rabbitmqctl add_user user password`
    * `rabbitmqctl set_user_tags user administrator`
    * `rabbitmqctl set_permissions -p / user ".*" ".*" ".*"`
3. Для выполнения дальнейших настроек остановить службу: `systemctl stop rabbitmq-server`
4. Cоздать каталоги для работы с ненулевой меткой безопасности и назначить их владельцем автоматически созданного при установке пакета пользователя rabbitmq:

    `mkdir -p /opt/rabbitmq/{etc,log,run}  && chown -R rabbitmq:rabbitmq /opt/rabbitmq/`
5. Переместить файлы настроек в ранее созданный каталог:

     `mv /etc/rabbitmq/* /opt/rabbitmq/etc/`
6. Отредактировать  конфигурационный файл /opt/rabbitmq/etc/rabbitmq-env.conf, добавив или изменив следующие строки (в параметре NODE_IP_ADDRESS указать ip-адрес сервера):
```
NODENAME=example-rabbit
NODE_IP_ADDRESS=<IP-address>
NODE_PORT=5672
LOG_BASE=/opt/rabbitmq/log
HOME=/opt/rabbitmq
MNESIA_BASE=/var/lib/rabbitmq/mnesia
```
**Настройка запуска с ненулевой меткой безопасности**

1. Отредактировать юнит (файл запуска) службы в /etc/systemd/system/multi-user.target.wants/rabbitmq-server.service, добавив в него параметр с нужной меткой безопасности:

```
[Unit]
Description=RabbitMQ Messaging Server
After=network.target
[Service]
PDPLabel=3:0:0
Type=simple
User=rabbitmq
SyslogIdentifier=rabbitmq
LimitNOFILE=65536
ExecStart=/usr/sbin/rabbitmq-server
ExecStartPost=/usr/lib/rabbitmq/bin/rabbitmq-server-wait
ExecStop=/usr/sbin/rabbitmqctl stop
[Install]
WantedBy=multi-user.target
```

2. После выполнения редактирования юнита запуска службы обновить конфигурацию для загрузки внесённых изменений:

    `systemctl daemon-reload `

**Создание файловых объектов с нужной меткой безопасности**

1. Отредактировать файл запуска службы в /etc/init.d/rabbitmq-server, исправив пути к файлам:

```
....
INIT_LOG_DIR=/opt/rabbitmq/log
PID_FILE=/opt/rabbitmq/run/pid
...
```
2. Отредактировать запускающий файл /usr/lib/rabbitmq/bin/rabbitmq-script-wrapper, исправив пути к файлам журналов:

```

if [ `id -u` = `id -u rabbitmq` -a "$SCRIPT" = "rabbitmq-server" ] ; then
 /usr/lib/rabbitmq/bin/rabbitmq-server "$@"  > "/opt/rabbitmq/log/startup_log" 2> "/opt/rabbitmq/log/startup_err"
```
3. Отредактировать файл переменных по умолчанию /usr/lib/rabbitmq/bin/rabbitmq-defaults. Изменить пути до файлов ENABLED_PLUGINS_FILE, CONF_ENV_FILE:

```

...
ENABLED_PLUGINS_FILE=${SYS_PREFIX}/opt/rabbitmq/etc/enabled_plugins
...
CONF_ENV_FILE=${SYS_PREFIX}/opt/rabbitmq/etc/rabbitmq-env.conf
...
```
4. Назначить уровень меток безопасности на директории и файлы:

```
pdpl-file 3:0:0:ccnr /opt/
pdpl-file -R 3:0:0:ccnr /opt/rabbitmq
pdpl-file 3:0:0:ccnr /var/lib
pdpl-file -R 3:0:0:ccnr /var/lib/rabbitmq
```
**Запуск службы**

Запустить службу:
1. systemctl start rabbitmq-server