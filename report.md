# Отчёт по ДЗ 5

Я нарешал на 8

## 4. Готовый инструмент на localhost

Команды выполняются из папки `starter`. Адрес и общие заголовки curl читает из `mcp.conf` по флагу `-K`. `-i` показывает статус ответа, а `-d` передаёт JSON.

```
url = "http://127.0.0.1:8000/mcp"
header = "Content-Type: application/json"
header = "Accept: application/json, text/event-stream"
header = "MCP-Protocol-Version: 2025-11-25"
```

Для первой проверки используется временная копия сервера, в которой зарегистрирован только ping.

### initialize

```
curl -i -K mcp.conf -d '{
  "jsonrpc": "2.0",
  "method": "initialize",
  "id": 1,
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "club-check",
      "version": "1.0"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:51:48 GMT
server: uvicorn
content-type: application/json
content-length: 275

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

Согласованная версия протокола — `2025-11-25`.

### notifications/initialized

```
curl -i -K mcp.conf -d '{"jsonrpc": "2.0", "method": "notifications/initialized"}'
```

```
HTTP/1.1 202 Accepted
date: Sat, 12 Dec 2026 15:51:48 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Уведомление принято. Тело ответа пустое.

### tools/list

```
curl -i -K mcp.conf -d '{"jsonrpc": "2.0", "method": "tools/list", "id": 2}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:51:48 GMT
server: uvicorn
content-type: application/json
content-length: 334

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```

У ping нет обязательных параметров, поэтому в arguments передан пустой объект `{}`.

### tools/call · ping

```
curl -i -K mcp.conf -d '{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "id": 3,
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:51:48 GMT
server: uvicorn
content-type: application/json
content-length: 131

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```

## 6. Поиск аудитории на localhost

Функция сравнивает club_id с идентификатором в расписании с учётом регистра. При совпадении она возвращает room. Если совпадения нет, результатом служит строка «Клуб не найден».

```
python3.14 -m unittest discover -s tests -v
```

```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### initialize

```
curl -i -K mcp.conf -d '{
  "jsonrpc": "2.0",
  "method": "initialize",
  "id": 1,
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "club-check",
      "version": "1.0"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:51:49 GMT
server: uvicorn
content-type: application/json
content-length: 275

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

Согласованная версия протокола — `2025-11-25`.

### notifications/initialized

```
curl -i -K mcp.conf -d '{"jsonrpc": "2.0", "method": "notifications/initialized"}'
```

```
HTTP/1.1 202 Accepted
date: Sat, 12 Dec 2026 15:51:49 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Уведомление принято. Тело ответа пустое.

### tools/list

```
curl -i -K mcp.conf -d '{"jsonrpc": "2.0", "method": "tools/list", "id": 2}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:51:49 GMT
server: uvicorn
content-type: application/json
content-length: 767

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

### tools/call · orbit

```
curl -i -K mcp.conf -d '{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "id": 3,
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:51:49 GMT
server: uvicorn
content-type: application/json
content-length: 135

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

### tools/call · ORBIT

```
curl -i -K mcp.conf -d '{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "id": 4,
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:51:49 GMT
server: uvicorn
content-type: application/json
content-length: 175

{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

## 8. Контейнер на локальном ноутбуке

Сервер слушает все интерфейсы контейнера. Docker публикует порт только на 127.0.0.1 хоста.

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY server.py tools.py schedule.json ./
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

```
docker build -t hw5-clubs .
```

```
docker run -d -p 127.0.0.1:8000:8000 hw5-clubs
```

```
docker ps
```

```
CONTAINER ID   IMAGE       COMMAND                  CREATED        STATUS                  PORTS                      NAMES
bc70a39097bd   hw5-clubs   "python server.py --…"   1 second ago   Up Less than a second   127.0.0.1:8000->8000/tcp   elegant_booth
```

### initialize

```
curl -i -K mcp.conf -d '{
  "jsonrpc": "2.0",
  "method": "initialize",
  "id": 1,
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "club-check",
      "version": "1.0"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:53:44 GMT
server: uvicorn
content-type: application/json
content-length: 275

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```

Согласованная версия протокола — `2025-11-25`.

### notifications/initialized

```
curl -i -K mcp.conf -d '{"jsonrpc": "2.0", "method": "notifications/initialized"}'
```

```
HTTP/1.1 202 Accepted
date: Sat, 12 Dec 2026 15:53:44 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Уведомление принято. Тело ответа пустое.

### tools/list

```
curl -i -K mcp.conf -d '{"jsonrpc": "2.0", "method": "tools/list", "id": 2}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:53:44 GMT
server: uvicorn
content-type: application/json
content-length: 767

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

### tools/call · orbit

```
curl -i -K mcp.conf -d '{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "id": 3,
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:53:44 GMT
server: uvicorn
content-type: application/json
content-length: 135

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

### tools/call · ORBIT

```
curl -i -K mcp.conf -d '{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "id": 4,
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sat, 12 Dec 2026 15:53:44 GMT
server: uvicorn
content-type: application/json
content-length: 175

{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```
