# Отчет по ДЗ 5

Я нарешал на **6**

## 4. Готовый инструмент на localhost

- `initialize`:
`Команда`:
```
curl --request POST --url http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json" --data @instruction_1.json
```
`instruction_0.json`:
```
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {
      "roots": {
        "listChanged": true
      },
      "sampling": {},
      "elicitation": {
        "form": {},
        "url": {}
      },
      "tasks": {
        "requests": {
          "elicitation": {
            "create": {}
          },
          "sampling": {
            "createMessage": {}
          }
        }
      }
    },
    "clientInfo": {
      "name": "ExampleClient",
      "title": "Example Client Display Name",
      "version": "1.0.0",
      "description": "An example MCP client application",
      "icons": [
        {
          "src": "https://example.com/icon.png",
          "mimeType": "image/png",
          "sizes": ["48x48"]
        }
      ],
      "websiteUrl": "https://example.com"
    }
  }
}
```
`Ответ`:
```
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
- `notifications/initialized`:
`Команда`:
```
curl --show-headers --request POST --url http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data @instruction_2.json
```
`instruction_2.json`:
```
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```
`Ответ`:
```
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 14:20:18 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`: 
`Команда`:
```
curl --show-headers --request POST --url http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data @instruction_3.json
```
`instruction_3`:
```
{
  "jsonrpc": "2.0",
  "id": 67,
  "method": "tools/list",
  "params": {}
}
```
`Ответ`:
```
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 14:54:24 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":67,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`:
`Команда`:
```
curl --show-headers --request POST --url http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data @instruction_4.json
```
`instruction_4.json`:
```
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}
```
`Ответ`:
```
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 15:11:04 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":2,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
На всю inputSchema - в отличии от inputSchema для lookup_club_room в ней нет ни поля required, ни каких либо других полей, намекающих на параметы, которые надо передавать для вызова

## 6. Поиск аудитории на localhost

- Вывод тестов:
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 09:52:09 GMT
server: uvicorn
content-type: application/json
content-length: 768

{"jsonrpc":"2.0","id":67,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
Можем выделить `name:ping` и `name:lookup_club_room`

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

`Вызов для orbit`:
`Команда`:
```
curl --show-headers --request POST --url http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data @instruction_lookup_orbit.json
```
`instruction_lookup_orbit.json`:
```
{
  "jsonrpc": "2.0",
  "id": 69,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
		"club_id": "orbit"
	}
  }
}
```
`Ответ`:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:03:32 GMT
server: uvicorn
content-type: application/json
content-length: 136

{"jsonrpc":"2.0","id":69,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```
`Вызоы для ORBIT`:
`Команда`:
```
curl --show-headers --request POST --url http://127.0.0.1:8000/mcp --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data @instruction_lookup_big_orbit.json
```
`instruction_lookup_big_orbit.json`:
```
{
  "jsonrpc": "2.0",
  "id": 69,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
		"club_id": "ORBIT"
	}
  }
}
```
`Ответ`:
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:10:27 GMT
server: uvicorn
content-type: application/json
content-length: 176

{"jsonrpc":"2.0","id":69,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```
## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
