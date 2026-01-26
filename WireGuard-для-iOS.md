# Инструкция по настройке WireGuard для iOS (iPhone / iPad)

Эта инструкция поможет вам установить и настроить VPN-клиент WireGuard на вашем устройстве Apple.

## 1. Скачивание и установка

1.  Откройте **App Store**.
2.  Найдите приложение **WireGuard** или перейдите по [ссылке](https://apps.apple.com/us/app/wireguard/id1441195209).
3.  Нажмите **Загрузить** (GET).

## 2. Настройка подключения

Вам был предоставлен файл конфигурации `.conf` или QR-код.
![WireGuard iOS config](https://raw.githubusercontent.com/funnyr1p/client-instructions/refs/heads/main/WG/wg-ios-tg-conf.png)

Сохраните конфигурацию `.conf` в "Файлы" на вашем iPhone/iPad или направть прямо в приложение WireGuard.
![WireGuard iOS config](https://raw.githubusercontent.com/funnyr1p/client-instructions/refs/heads/main/WG/wg-ios-save-to.png)
### Импорт файла

1.  Сохраните файл конфигурации `.conf` в "Файлы" на вашем iPhone/iPad.
![WireGuard iOS config](https://raw.githubusercontent.com/funnyr1p/client-instructions/refs/heads/main/WG/wg-ios-save-to.png)
2.  Откройте приложение **WireGuard**.
3.  Нажмите кнопку **Add a tunnel** (Добавить туннель) или значок **+** в правом верхнем углу.
![WireGuard iOS add config](https://raw.githubusercontent.com/funnyr1p/client-instructions/refs/heads/main/WG/wg-ios-add.png)
4.  Выберите **Create from file or archive** (Создать из файла или архива).
![WireGuard iOS config](https://raw.githubusercontent.com/funnyr1p/client-instructions/refs/heads/main/WG/wg-ios-add-conf.png)
5.  Найдите и выберите ваш файл `.conf`.
![WireGuard iOS config](https://raw.githubusercontent.com/funnyr1p/client-instructions/refs/heads/main/WG/wg-ios-tg-conf.png)
6.  При запросе на добавление конфигурации VPN нажмите **Allow** (Разрешить) и введите код-пароль устройства.
![WireGuard iOS config](https://raw.githubusercontent.com/funnyr1p/client-instructions/refs/heads/main/WG/wg-ios-allow.png)

## 3. Подключение

1.  В списке туннелей найдите ваше подключение.
2.  Нажмите на переключатель рядом с названием.
3.  Если подключение успешно, переключатель станет зеленым, а в статус-баре (сверху) появится значок **VPN**.
![WireGuard iOS config](https://raw.githubusercontent.com/funnyr1p/client-instructions/refs/heads/main/WG/wg-ios-connect.png)
## 4. Отключение

1.  Откройте приложение WireGuard (или используйте Настройки -> VPN на устройстве).
2.  Нажмите на переключатель, чтобы выключить VPN.

---

**Примечание:** Если после подключения интернет не работает, убедитесь, что ваш провайдер не блокирует протокол WireGuard.