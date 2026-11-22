# Wake your PC from an iPhone (Shortcuts + Action Button)

Turn your computer on with one press of the iPhone Action Button, from Siri, a Home Screen icon or Control Center. No app needed — just the built-in **Shortcuts** app calling the `wake` endpoint.

[Русская версия ниже](#русский)

```
iPhone (Action Button / Siri)
        │  HTTPS POST /computers/{id}/wake
        │  X-Api-key: <your key>
        ▼
reverse proxy (HTTPS)  ──►  wake-on-lan  ──►  UDP Magic Packet  ──►  your PC
```

## Before you start

- The service is running and you have added your computer (see the main [README](../README.md#add-a-computer)). Note its `id` from `GET /computers`.
- Your phone can reach the service. Two common options:
  - **VPN** (WireGuard, Tailscale) — the safest option; use the internal address, e.g. `http://192.0.2.10:8084`.
  - **Reverse proxy with HTTPS** (Nginx Proxy Manager, Caddy, Traefik) on a subdomain such as `https://wol.example.com`. Never expose the service over plain HTTP: the API key would travel in clear text.

## Create the shortcut

1. Open **Shortcuts** → **+** → name it, e.g. **Wake PC**, and pick an icon.
2. Add the action **URL** and enter:
   ```
   https://wol.example.com/computers/1/wake
   ```
   Replace the domain with yours and `1` with your computer's `id`.
3. Add the action **Get Contents of URL** (it takes the URL from the previous step automatically). Expand it and set:

   | Setting | Value |
   |---|---|
   | Method | `POST` |
   | Headers | `X-Api-key` → your `API_KEY` |
   | Request Body | leave empty (no fields needed) |

4. *(Optional)* Add **Show Result** to see the server's answer, or **Show Notification** with `Wake signal sent 💻` for a quiet confirmation. Note that Shortcuts does not treat HTTP errors as failures, so a notification alone will also appear when the key is wrong — use **Show Result** while setting things up.
5. Tap **▶** to test. The service replies `202 Accepted` (`401` means a wrong key, `404` an unknown id):
   ```json
   { "message": "WOL packet sent successfully", "computer_name": "Workstation" }
   ```

## Put it on the Action Button

iPhone 15 Pro and newer: **Settings → Action Button** → swipe to **Shortcut** → choose **Wake PC**. A long press now wakes your computer.

Other ways to run it: say *"Hey Siri, Wake PC"*, add it to the Home Screen (share menu → **Add to Home Screen**) or to Control Center (iOS 18+). On Apple Watch, enable **Show on Apple Watch** in the shortcut details.

## Several computers

Create one shortcut per computer, or use **Choose from Menu** with one **Get Contents of URL** per item (`/computers/1/wake`, `/computers/2/wake`, …).

## Security notes

- The key is stored inside the shortcut in plain text. Do not share the shortcut file or iCloud link — remove the header first.
- Use a long random key (`openssl rand -hex 32`) and rotate it if your phone is lost.
- If the service is reachable from the internet, add rate limiting or an IP allowlist on the reverse proxy.

---

## Русский

# Включение ПК с iPhone (Команды + кнопка «Действие»)

Компьютер включается одним нажатием кнопки «Действие», через Siri, иконку на экране «Домой» или Пункт управления. Отдельное приложение не нужно, хватает встроенного приложения **Команды**.

### Что нужно заранее

- Сервис запущен и компьютер добавлен в базу (см. [README](../README.md#add-a-computer)). Узнайте его `id` через `GET /computers`.
- Телефон должен видеть сервис:
  - **VPN** (WireGuard, Tailscale) — самый безопасный вариант, адрес внутренний, например `http://192.0.2.10:8084`;
  - **reverse proxy с HTTPS** (Nginx Proxy Manager, Caddy, Traefik) на поддомене вида `https://wol.example.com`. Не открывайте сервис наружу по обычному HTTP: ключ уйдёт открытым текстом.

### Создание команды

1. **Команды** → **+** → назовите, например, **Включить ПК**.
2. Добавьте действие **URL**:
   ```
   https://wol.example.com/computers/1/wake
   ```
   Подставьте свой домен и `id` компьютера вместо `1`.
3. Добавьте действие **Получить содержимое URL** и раскройте его:

   | Параметр | Значение |
   |---|---|
   | Метод | `POST` |
   | Заголовки | `X-Api-key` → ваш `API_KEY` |
   | Тело запроса | оставьте пустым |

4. *(Необязательно)* Добавьте **Показать результат**, чтобы видеть ответ сервера, или **Показать уведомление** с текстом `Сигнал отправлен 💻`. Учтите: «Команды» не считают HTTP-ошибку сбоем, поэтому уведомление появится и при неверном ключе. Пока настраиваете, используйте **Показать результат**.
5. Нажмите **▶** для проверки. Сервис отвечает `202 Accepted`. `401` — неверный ключ, `404` — нет компьютера с таким `id`.

### Кнопка «Действие»

iPhone 15 Pro и новее: **Настройки → Кнопка «Действие»** → пролистайте до **Быстрая команда** → выберите **Включить ПК**.

Также команду можно запускать фразой *«Привет, Siri, включить ПК»*, с экрана «Домой», из Пункта управления (iOS 18+) или с Apple Watch.

### Несколько компьютеров

Сделайте по команде на каждый компьютер или используйте **Выбрать из меню** с отдельным запросом на каждый `id`.

### Безопасность

- Ключ хранится в команде открытым текстом. Не делитесь файлом или ссылкой iCloud на команду, не убрав заголовок.
- Используйте длинный случайный ключ (`openssl rand -hex 32`) и смените его, если потеряете телефон.
- Если сервис доступен из интернета, включите на reverse proxy ограничение частоты запросов или allowlist IP.
