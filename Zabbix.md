Зайти на оф.сайт, ввести все команды.

## ### Как установить пакет .deb:


## 2. **Установите нужную версию** (рекомендуется последняя 6.4 или 7.0):

`sudo dpkg -i zabbix-release_6.4-1+ubuntu*.deb`

или для версии 7.0:

`sudo dpkg -i zabbix-release_latest_7*.deb`


## 3. **Обновите список пакетов**:

`sudo apt update`


### Дополнительные команды:

- **Просмотреть содержимое .deb-пакета** (без установки):

`dpkg -c zabbix-release_6.4-1+ubuntu*.deb`


- **Удалить пакет** (если нужно):

`sudo dpkg -r zabbix-release`


### Что делать дальше:
После установки пакета можно устанавливать компоненты Zabbix:

`sudo apt install zabbix-server-mysql zabbix-frontend-php zabbix-agent`


Если нужно просто посмотреть содержимое файлов внутри .deb-пакета без установки, используйте:

`ar x zabbix-release_6.4-1+ubuntu*.deb`
`tar -xf control.tar.gz`

Если вместо установки программы Zabbix у вас остались только `.deb`-файлы репозитория, а сама программа не установилась, вот как правильно исправить ситуацию:

## ### 1. Сначала установите пакет репозитория (если ещё не сделали)
## Выберите нужную версию (рекомендую 6.4 LTS или 7.0) и выполните:

`sudo dpkg -i zabbix-release_6.4-1+ubuntu*.deb`  # Для версии 6.4
# ИЛИ

`sudo dpkg -i zabbix-release_latest_7*.deb `     # Для версии 7.0
```

## ### 2. Обязательно обновите список пакетов

`sudo apt update`


## ### 3. Теперь установите компоненты Zabbix
Основной набор компонентов:


`sudo apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-agent`


Дополнительные компоненты (если нужны):

`sudo apt install -y zabbix-proxy-mysql zabbix-sql-scripts zabbix-get`


## ### 4. Проверьте, что пакеты установились

`dpkg -l | grep zabbix`

Должны увидеть что-то вроде:
```
ii  zabbix-agent      6.4.1-1+ubuntu... 
ii  zabbix-frontend-php 6.4.1-1+ubuntu...
ii  zabbix-server-mysql 6.4.1-1+ubuntu...


### Если возникают ошибки:

1. **Ошибки зависимостей**:

`sudo apt --fix-broken install`


2. **Пакеты не находятся**:
Проверьте, что репозиторий добавился:

`ls -l /etc/apt/sources.list.d/zabbix.list`

3. **Для Ubuntu 22.04+** может потребоваться:

`sudo apt install software-properties-common`


Где искать установленную программу?
- Веб-интерфейс: `http://ваш-сервер/zabbix` (ip a)
- Конфиги: `/etc/zabbix`
- Логи: `/var/log/zabbix`
- Демоны: `systemctl status zabbix-server`

После установки нужно будет настроить базу данных и веб-интерфейс. 