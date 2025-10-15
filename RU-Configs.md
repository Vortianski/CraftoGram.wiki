# О конфигах
Файлы конфигурации — важная часть этого мода, поскольку большая часть данных берётся именно из них.  
Никакие данные, сохранённые в конфигурациях, **не передаются третьим лицам**

---

## Конфигурация бота
```telegram_bot_config.json
{
  "version": 1,
  "bot_token": "REPLACE THIS WITH BOT TOKEN",
  "chat_id": 0,
  "updateInTicks": 100,
  "topicsEnabled": false,
  "topicId": 0,
  "legacyConnector": false
}
```

### Поля
**Не изменяйте**

`version` - не изменяйте это поле, оно используется для правильного обновления конфигураций

**Обязательные**

`bot_token` - чтобы получить токен, создайте нового бота в Telegram с помощью @BotFather и вставьте токен в это поле

`chat_id` - используйте @getidsbot, чтобы узнать ID вашего чата, и вставьте его сюда (обычно начинается с -100)

`updateInTicks` - время синхронизации новых сообщений в тиках (по умолчанию 5 секунд). Рекомендуется держать значение выше 20 для лучшей производительности

**Необязательные**

`topicsEnabled` - включает ограничение работы бота только в определённой теме чата

`topicId` - указывает ID темы, за которой бот будет следить

`legacyConnector` - дополнительно отправляет сообщения в чат Minecraft; по умолчанию выключено

---

## Language Config
```language_config.json
{
  "version": 1,
  "language": "en_us",
  "en_us": {
    "serverStart": "Server started!",
    "serverStop": "Server stopped!",
    "playerJoin": "\u003cuser\u003e joined the game!",
    "playerLeave": "\u003cuser\u003e left the game!",
    "playerDeath": "\u003cdeathmessage\u003e",
    "advancement": "\u003cuser\u003e received advancement \u003cadvname\u003e \n\u003cadvdesc\u003e",
    "playerMessage": "\u003cuser\u003e: \u003cmessage\u003e",
    "baseMessage": "\u003cuser\u003e: \u003ctext\u003e",
    "photo": "\u003cuser\u003e sent photo with size: \u003cfilesize_bytes\u003e Bytes",
    "audio": "\u003cuser\u003e sent audio with size: \u003cfilesize_bytes\u003e Bytes and duration: \u003cduration\u003e",
    "document": "\u003cuser\u003e sent document with size: \u003cfilesize_bytes\u003e Bytes and name: \u003cfilename\u003e",
    "sticker": "\u003cuser\u003e sent sticker with emoji: \u003cemoji\u003e is video: \u003cisvideo\u003e is animated: \u003cisanimated\u003e",
    "video": "\u003cuser\u003e sent video with size: \u003cfilesize_bytes\u003e Bytes and duration: \u003cduration\u003e seconds",
    "videoNote": "\u003cuser\u003e sent video note with size: \u003cfilesize_bytes\u003e Bytes and duration \u003cduration\u003e seconds",
    "voice": "\u003cuser\u003e sent voice with size: \u003cfilesize_bytes\u003e Bytes and duration: \u003cduration\u003e seconds",
    "poll": "\u003cuser\u003e sent poll",
    "pinnedMessage": "\u003cuser\u003e pinned message: \"\u003cmessage\u003e\"",
    "newMembers": "\u003cusers\u003e joined the chat",
    "leftMember": "\u003cuser\u003e left the chat",
    "videoChatInvite": "\u003cuser\u003e sent video chat invite"
  },
  "ru_ru": {
    "serverStart": "Сервер запущен!",
    "serverStop": "Сервер остановлен",
    "playerJoin": "\u003cuser\u003e присоединился к игре!",
    "playerLeave": "\u003cuser\u003e покинул игру!",
    "playerDeath": "\u003cdeathmessage\u003e",
    "advancement": "\u003cuser\u003e получил достижение \u003cadvname\u003e \n\u003cadvdesc\u003e",
    "playerMessage": "\u003cuser\u003e: \u003cmessage\u003e",
    "baseMessage": "\u003cuser\u003e: \u003ctext\u003e",
    "photo": "\u003cuser\u003e отправил фото с размером: \u003cfilesize_bytes\u003e Байт",
    "document": "\u003cuser\u003e отправил файл с размером: \u003cfilesize_bytes\u003e Байт и именем: \u003cfilename\u003e",
    "sticker": "\u003cuser\u003e отправил стикер с эмодзи: \u003cemoji\u003e видео: \u003cisvideo\u003e анимирован: \u003cisanimated\u003e",
    "video": "\u003cuser\u003e отправил видео с размером: \u003cfilesize_bytes\u003e Байт и длинной: \u003cduration\u003e секунд",
    "videoNote": "\u003cuser\u003e отправил кружок с размером: \u003cfilesize_bytes\u003e Байт и длинной \u003cduration\u003e секунд",
    "voice": "\u003cuser\u003e отправил голосовое сообщение с размером: \u003cfilesize_bytes\u003e Байт и длинной \u003cduration\u003e секунд",
    "poll": "\u003cuser\u003e отправил опрос",
    "pinnedMessage": "\u003cuser\u003e закрепил сообщение: \"\u003cmessage\u003e\"",
    "newMembers": "\u003cusers\u003e присоединился/лись к чату",
    "leftMember": "\u003cuser\u003e покинул/ла чат",
    "videoChatInvite": "\u003cuser\u003e отправил приглашение в видео чат"
  }
}
```

**Не изменяйте**

`version` - не изменяйте это поле, оно используется для правильного обновления конфигураций

**Обязательные**

`ВСЕ ПОЛЯ` - если вы удалите какое-либо поле из языкового пакета, оно будет заменено значением из en_us

Чтобы добавить новый язык, используйте пример ru_ru как шаблон


---

## Client config
```client_config.json
{
  "version": 1,
  "fileSizeLimitKB": 2048,
  "totalSizeLimitMB": 100
}
```
**Не изменяйте**

`version` - не изменяйте это поле, оно используется для правильного обновления конфигураций

**Обязательные**

`fileSizeLimitKB` - ограничивает размер одного файла. Можно установить 0, чтобы запретить загрузку изображений

`totalSizeLimitMB` - ограничивает общий размер всех файлов. Можно установить 0, чтобы полностью отключить загрузку изображений