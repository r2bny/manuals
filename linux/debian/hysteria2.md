# Установка и настройка Hysteria 2 на Debian GNU/Linux

**Важно:** В данной инструкции для наглядности в примерах и конфигурационных файлах **используется домен `r2bny.com`**. Перед применением обязательно **замените его на ваш собственный домен** во всех упоминаниях в конфигурациях сервисов, путях к файлам и директориях, ссылках и сертификатах.

## 1. Установка Hysteria 2
Установите Hysteria официальным установочным скриптом:
``` bash
bash <(curl -fsSL https://get.hy2.sh/)
```
Скрипт устанавливает бинарный файл и systemd-службу сервера. Если `curl`
ещё не установлен:
``` bash
sudo apt update
sudo apt install -y curl
```
Если сервер не может скачать бинарный файл автоматически, скачайте
подходящий релиз Hysteria 2 для архитектуры системы с официальной
страницы релизов и используйте поддерживаемый установщиком режим
локальной установки. Не используйте бинарный файл для другой
архитектуры.

Официальные ресурсы:
-   Сайт и документация: <https://v2.hysteria.network/>
-   Релизы: <https://github.com/apernet/hysteria/releases>

## 2. Конфигурация сервера
Откройте конфигурационный файл:
``` bash
sudo nano /etc/hysteria/config.yaml
```
Пример конфигурации с одним общим паролем:
``` yaml
listen: :443

acme:
  domains:
    - ovl.r2bny.com
  email: your-real-email@example.com

auth:
  type: password
  password: "REPLACE_WITH_A_LONG_RANDOM_PASSWORD"

masquerade:
  type: proxy
  proxy:
    url: https://news.ycombinator.com/
    rewriteHost: true
```
Замените `your-real-email@example.com` на действующий адрес электронной
почты, а `REPLACE_WITH_A_LONG_RANDOM_PASSWORD` --- на длинный случайный
пароль.

Для нескольких пользователей вместо блока `auth` выше используйте:
``` yaml
auth:
  type: userpass
  userpass:
    alice: "REPLACE_WITH_ALICE_PASSWORD"
    bob: "REPLACE_WITH_BOB_PASSWORD"
```
В этом случае каждому пользователю выдаётся отдельная пара логин/пароль.
Не оставляйте одновременно оба варианта блока `auth`.

Включите службу при загрузке и запустите её:
``` bash
sudo systemctl enable --now hysteria-server.service
```
Проверьте состояние:
``` bash
sudo systemctl status hysteria-server.service
```
Посмотрите журнал:
``` bash
sudo journalctl --no-pager -e -u hysteria-server.service
```

## 3. Настройка клиента 
Скачайте клиентский бинарный файл Hysteria 2 для архитектуры компьютера
с официальной страницы релизов:
<https://github.com/apernet/hysteria/releases>
Например, для `amd64` (версию в URL замените на актуальную):
``` bash
wget -O hysteria \
  'https://github.com/apernet/hysteria/releases/download/app%2Fv2.6.0/hysteria-linux-amd64'

chmod +x hysteria
```
Проверьте архитектуру системы:
``` bash
dpkg --print-architecture
```
При необходимости переместите бинарный файл в каталог, доступный
системным службам:
``` bash
sudo install -m 0755 hysteria /usr/local/bin/hysteria
```
Создайте каталог конфигурации и файл:
``` bash
sudo mkdir -p /etc/hysteria
sudo nano /etc/hysteria/client.yaml
```
Для сервера с одним паролем используйте:
``` yaml
server: ovl.r2bny.com:443
auth: "REPLACE_WITH_SERVER_PASSWORD"

tls:
  sni: ovl.r2bny.com

socks5:
  listen: 127.0.0.1:1080
```
Если на сервере настроен `userpass`, укажите в `auth` логин и пароль
через двоеточие:
``` yaml
server: ovl.r2bny.com:443
auth: "alice:REPLACE_WITH_ALICE_PASSWORD"

tls:
  sni: ovl.r2bny.com

socks5:
  listen: 127.0.0.1:1080
```
Замените пароль или пару логин/пароль на фактические данные сервера.
Ограничьте доступ к файлу конфигурации, поскольку в нём хранится секрет:
``` bash
sudo chmod 600 /etc/hysteria/client.yaml
sudo chown root:root /etc/hysteria/client.yaml
```
Запустите клиент:
``` bash
sudo /usr/local/bin/hysteria client -c /etc/hysteria/client.yaml
```
Оставьте процесс работающим. В журнале клиента проверьте, что соединение
с сервером установлено.
Откройте второй терминал и выполните проверку через SOCKS5:
``` bash
curl --socks5-hostname 127.0.0.1:1080 https://api.ipify.org
```
Команда должна вывести внешний IP-адрес, с которого сервер выходит в
интернет.

Параметр `--socks5-hostname` передаёт разрешение доменного имени через
прокси. Это полезно, чтобы DNS-запросы для указанного URL также
проходили через SOCKS5.
Создайте unit-файл:
``` bash
sudo nano /etc/systemd/system/hysteria-client.service
```
Добавьте:
``` ini
[Unit]
Description=Hysteria 2 Client
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/hysteria client -c /etc/hysteria/client.yaml
Restart=always
RestartSec=3
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

