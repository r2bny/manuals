# Установка и настройка Xray (VLESS + REALITY) на Debian GNU/Linux
**Важно:** В данной инструкции для наглядности в примерах и конфигурационных файлах **используется домен `r2bny.com`**. Перед применением обязательно **замените его на ваш собственный домен** во всех упоминаниях в конфигурациях сервисов, путях к файлам и директориях, ссылках и сертификатах.

## 1. Установка Xray
Выполните официальный скрипт установки Xray:
```bash
sudo apt install -y curl
bash <(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh) install
```
- Бинарный файл: `/usr/local/bin/xray`
- Конфигурация: `/usr/local/etc/xray/config.json`

## 2. Установка дополнительных пакетов
Установите необходимые пакеты:
```bash
sudo apt install -y uuid-runtime
```

## 3. Конфигурация Xray (VLESS + REALITY)
Сгенерируйте и сохарните ключи Reality:
```bash
xray x25519
```
Пример вывода:
```bash
Private Key: abcdef...
Public Key: 123456...
```
Сгенерируйте UUID который будет использоваться для аутентификации клиента:
```bash
xray uuid
```
Сгенерируйте shortId:
```bash
openssl rand -hex 8
```
Откройте в редакторе конфигурационный файл:
``` bash
sudo nano /usr/local/etc/xray/config.json
```
Замените '<UUID>', '<PRIVATE_KEY>', '<SHORT_ID>' на сгенерированные значения:
``` json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "listen": "0.0.0.0",
      "port": 443,
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "<UUID>", "flow": "xtls-rprx-vision" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "target": "kdvi.uva.nl:443",
          "serverNames": ["kdvi.uva.nl"],
          "privateKey": "<PRIVATE_KEY>",
          "shortIds": ["<SHORT_ID>"]
        }
      }
    }
  ],
  "outbounds": [{ "protocol": "freedom" }]
}
```
Блок 'clients':
``` json
        "clients": [
          {
            "id": "<UUID_1>",
            "flow": "xtls-rprx-vision",
            "email": "user1"
          },
          {
            "id": "<UUID_2>",
            "flow": "xtls-rprx-vision",
            "email": "user2"
          }
        ],
```
Выполните перезапуск сервисов:
``` bash
sudo systemctl restart xray
```
Просмотр логов Xray в реальном времени:
``` bash
journalctl -u xray -f
```

## 4. Клиентская ссылка
Скопируйте шаблон ниже и замените плейсхолдеры на свои данные:
- `<UUID>` — UUID пользователя
- `<YOUR_SERVER_IP_OR_DOMAIN>` — IP-адрес или домен вашего сервера
- `<PUBLIC_KEY>` — публичный ключ Reality (Public Key)
```vless
vless://<UUID>@<YOUR_SERVER_IP_OR_DOMAIN>:443?encryption=none&security=reality&sni=kdvi.uva.nl&fp=chrome&pbk=<PUBLIC_KEY>&sid=<SHORT_ID>&type=tcp&flow=xtls-rprx-vision#XRAY Server
```
Вставьте полученную ссылку в клиент Xray. Сохраните конфигурацию и подключитесь к серверу.

## 5. Настройка Xray Client как локального SOCKS5-прокси
Выполните установку Xray:
```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```
Создайте/отредактируйте файл с следующим содержимым (замените плейсхолдеры):
```bash
sudo nano /usr/local/etc/xray/config.json
```
**Конфигурация клиента (config.json): **
```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "listen": "127.0.0.1",
      "port": 1080,
      "protocol": "socks",
      "settings": { "udp": true }
    }
  ],
  "outbounds": [
    {
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "<YOUR_SERVER_IP_OR_DOMAIN>",
            "port": 443,
            "users": [
              { "id": "<UUID>", "flow": "xtls-rprx-vision", "encryption": "none" }
            ]
          }
        ]
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "serverName": "kdvi.uva.nl",
          "publicKey": "<PUBLIC_KEY>",
          "shortId": "<SHORT_ID>",
          "fingerprint": "chrome"
        }
      }
    }
  ]
}
```
Запуск сервиса:
```bash
sudo systemctl enable --now xray
journalctl -u xray -f
```
