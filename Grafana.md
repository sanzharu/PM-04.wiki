

## 1. **Проверьте подключение к серверу Grafana**:
```bash
ping packages.grafana.com
curl -v https://packages.grafana.com/gpg.key
```

## 2. **Альтернативный метод установки GPG-ключа**:
```bash
sudo apt install -y gnupg2
gpg2 --keyserver hkps://keyserver.ubuntu.com --recv-keys 8C8C34C524098CB6
gpg2 --export 8C8C34C524098CB6 | sudo tee /usr/share/keyrings/grafana.gpg >/dev/null
```

## 3. **Добавьте репозиторий вручную**:
```bash
echo "deb [signed-by=/usr/share/keyrings/grafana.gpg] https://download.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
```

## 4. **Обновите и установите**:
```bash
sudo apt update
sudo apt install -y grafana
```

### Если проблема сохраняется:

## **Вариант 1. Установка через прямой .deb-пакет**: (помогло)
```bash
`wget https://dl.grafana.com/oss/release/grafana_10.4.1_amd64.deb`
`sudo dpkg -i grafana_*.deb`
`sudo apt --fix-broken install -y`
```

## **Вариант 2. Через Docker (если не критична нативная установка)**:
```bash
`docker run -d -p 3000:3000 --name=grafana grafana/grafana-oss`
```

## **Вариант 3. Проверьте блокировки**:
1. Временное отключение фаервола:
```bash
`sudo ufw disable`
```
2. Проверка через VPN
3. Тестирование с другого сетевого подключения

### После успешной установки:
```bash
`sudo systemctl start grafana-server`
`sudo systemctl enable grafana-server`
```

Доступ к веб-интерфейсу: `http://ваш_сервер:3000`  
Логин/пароль по умолчанию: `admin/admin`

**Примечание:** Ошибка 403 обычно означает, что ваш IP/сеть блокируется серверами Grafana. Если все варианты выше не помогли, попробуйте:
1. Обратиться к интернет-провайдеру
2. Использовать зеркало репозитория
3. Установить из исходников (https://grafana.com/docs/grafana/latest/setup-grafana/installation/)