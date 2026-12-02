# Раздельная маршрутизация Discord в Podkop

- `discord-domains.srs` — домены оболочки Discord для секции VPN/прокси.
- `discord-voice.json` — UDP-подсети и порты голоса/видео для секции
  исключения, чтобы трафик шёл напрямую и обрабатывался Zapret.

Для Podkop используйте именно исходный JSON голосового списка:

```text
https://raw.githubusercontent.com/ElGriskado/podkop-zapret-discord-rules/main/discord-voice.json
```

Текущая функция импорта SRS в Podkop ожидает массив `ip_cidr`, но после
декомпиляции одиночное значение превращается в строку. JSON сохраняет правильный
тип и импортируется без ошибки `Cannot iterate over string`.
