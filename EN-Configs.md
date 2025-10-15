# About configs
Configs are essential part of this mod, since it gets most of the data out of them. No data saved in configs will be shared with 3rd partied

---

## Bot Config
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

### Fields
**Do not modify**

`version` - do not change this field, it is used to correctly update your configs

**Required**

`bot_token` - to get this field create new bot in telegram using @BotFather and copy it's bot token inside this field

`chat_id` - use @getidsbot to obtain your chat id and copy it inside this field (should start with -100)

`updateInTicks` - time it takes to sync new messages in ticks (default: 5 seconds). Recommended to keep above 20 for better performance

**Optional**

`topicsEnabled` - allows you to limit bot to a certain topic

`topicId` - tells bot which topic it should listen in

`legacyConnector` - additionally sends messages in chat, disabled by default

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

**Do not modify**

`version` - do not change this field, it is used to correctly update your configs

**Required**

`EVERY FIELD` - if you remove any field inside language pack, it will be sent as en_us one

To add additional language you can follow ru_ru example


---

## Client config
```client_config.json
{
  "version": 1,
  "fileSizeLimitKB": 2048,
  "totalSizeLimitMB": 100
}
```
**Do not modify**

`version` - do not change this field, it is used to correctly update your configs

**Required**

`fileSizeLimitKB` - Used to limit per file size. Can be set to 0 to prevent photo download

`totalSizeLimitMB` - Used to limit total files size. Can be set to 0 to prevent photo download