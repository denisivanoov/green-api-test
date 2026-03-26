# GREEN-API test task

## Что внутри
- `index.html` — готовая HTML-страница для тестового задания.

## Что реализовано
- Поля подключения: `idInstance`, `ApiTokenInstance`
- Методы:
  - `getSettings`
  - `getStateInstance`
  - `sendMessage`
  - `sendFileByUrl`
- Поле ответа только для чтения
- Вёрстка, близкая к макету из тестового задания

## Как запустить
1. Откройте `index.html` в браузере.
2. Введите `idInstance` и `ApiTokenInstance`.
3. Для отправки сообщения укажите `chatId` в формате `77771234567@c.us` и текст.
4. Для отправки файла укажите `chatId` и прямую ссылку на файл.

## Эндпоинты
- `GET https://api.green-api.com/waInstance{idInstance}/getSettings/{apiTokenInstance}`
- `GET https://api.green-api.com/waInstance{idInstance}/getStateInstance/{apiTokenInstance}`
- `POST https://api.green-api.com/waInstance{idInstance}/sendMessage/{apiTokenInstance}`
- `POST https://api.green-api.com/waInstance{idInstance}/sendFileByUrl/{apiTokenInstance}`
