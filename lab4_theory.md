# Конспект к лабораторной работе №4: web-сервисы и веб-сокеты

Проекты: `WebApplication1` (REST-сервис HTML) и `TranslateSocket` (класс веб-сокета).  
Сервер: Apache Tomcat 9.0.111, JDK 19, порт **8075**.  
Индивидуальное задание — **вариант 3**: web-сервис возвращает HTML-файл; на клиенте файл открывается в браузере. Во второй части тот же сервис вызывается из веб-сокета.

## Содержание

1. [Устройство лабораторной](#1-устройство-лабораторной)
2. [Что такое web-сервис](#2-что-такое-web-сервис)
3. [Request и Response](#3-request-и-response)
4. [GET, POST, PUT](#4-get-post-put)
5. [Сокет](#5-сокет)
6. [Веб-сокет](#6-веб-сокет)
7. [Отличие HTTP от WebSocket](#7-отличие-http-от-websocket)
8. [Отдельные подключения](#8-отдельные-подключения)
9. [Как разворачиваем проект](#9-как-разворачиваем-проект)
10. [Где задаём веб-сокет и где подключаем сервис](#10-где-задаём-веб-сокет-и-где-подключаем-сервис)
11. [Методы incoming и broadcast](#11-методы-incoming-и-broadcast)
12. [Разбор HtmlResource](#12-разбор-htmlresource)
13. [web.xml и зависимости](#13-webxml-и-зависимости)
14. [Ответы на вопросы защиты](#14-ответы-на-вопросы-защиты)
15. [Apache Kafka — необходимый минимум](#15-apache-kafka--необходимый-минимум)

---

## 1. Устройство лабораторной

```text
Проект 1: WebApplication1  (REST web-сервис)
├── Web Pages
│   ├── WEB-INF
│   │   ├── web.xml                 Jersey на /api/*
│   │   └── pages/page.html         HTML-файл, который отдаёт сервис
│   └── META-INF/context.xml
└── Source Packages / com.example.service
    └── HtmlResource.java           @Path("/html"), @GET

Проект 2: TranslateSocket  (только сборка .class)
└── Source Packages / websocket.chat
    └── ChatAnnotation.java         @ServerEndpoint("/websocket/chat")

Tomcat 9
├── webapps/WebApplication1.war     REST-сервис
└── webapps/examples/.../ChatAnnotation.class + chat.xhtml
```

Цепочка варианта 3:

```text
Браузер открывает /api/html
        │
        ▼
Tomcat 9 → Jersey (web.xml) → HtmlResource
        │
        ▼
читает WEB-INF/pages/page.html → Response text/html
        │
        ▼
браузер показывает HTML

Чат (WebSocket):
клиент пишет "html" → ChatAnnotation.incoming
        → HTTP GET на /api/html
        → broadcast("OPEN_HTML:url")
        → chat.xhtml делает window.open(url)
```

Проверка:

- сервис: `http://localhost:8075/WebApplication1/api/html`
- чат: `http://localhost:8075/examples/websocket/chat.xhtml`

---

## 2. Что такое web-сервис

**Web-сервис** — программа на сервере, к которой обращаются по сети по стандартному протоколу.

В этой лабе используется **REST**:
- ресурс имеет адрес URL;
- действие задаёт метод HTTP (`GET`, `POST`, `PUT`);
- ответ имеет тип (`text/html`, `application/json` и т.д.).

**Управляемый web-сервис** — работает внутри контейнера (Tomcat + Jersey).  
Клиент сам объект Java не создаёт: он отправляет HTTP-запрос на URL, контейнер находит класс и вызывает метод.

Как клиент связывается с сервисом:
1. знает URL (`/WebApplication1/api/html`);
2. отправляет request;
3. Jersey по `web.xml` и `@Path` находит `HtmlResource`;
4. метод формирует response;
5. клиент получает HTML.

---

## 3. Request и Response

**Request (запрос)** — то, что клиент отправляет серверу.  
**Response (ответ)** — то, что сервер возвращает клиенту.

В HTTP это пара: один request → один response.

### Request содержит
- метод (`GET`, `POST`, `PUT`);
- URL;
- заголовки;
- иногда тело (у POST/PUT).

Пример:

```text
GET /WebApplication1/api/html HTTP/1.1
Host: localhost:8075
```

### Response содержит
- код статуса (`200`, `404`, `500`);
- заголовки (`Content-Type`, `Content-Disposition`);
- тело (HTML, JSON, текст, файл).

В коде ответ собирается объектом `Response`:

```java
Response.ok(html)
    .type("text/html;charset=UTF-8")
    .header("Content-Disposition", "inline; filename=\"page.html\"")
    .build();
```

`inline` означает: открыть в браузере, а не сразу скачать как вложение.

---

## 4. GET, POST, PUT

| Метод | Смысл | Где данные | В этой лабе |
|---|---|---|---|
| **GET** | получить ресурс | в адресе / без тела | да: `/api/html` |
| **POST** | отправить данные на обработку | в теле запроса | нет |
| **PUT** | создать или полностью заменить ресурс по адресу | в теле запроса | нет |

Коротко:
- GET — «дай HTML»;
- POST — «обработай то, что я прислал»;
- PUT — «по этому адресу теперь лежит вот это».

Для показа HTML-файла достаточно GET, поэтому в `HtmlResource` стоит `@GET`.

---

## 5. Сокет

**Сокет** — конечная точка сетевого соединения. Через него программа отправляет и принимает байты.

Чтобы соединиться, нужны IP-адрес и порт.  
Пример: `localhost:8075` — этот компьютер, порт Tomcat.

### TCP и UDP

| | TCP | UDP |
|---|---|---|
| Соединение | устанавливается заранее | без постоянного соединения |
| Надёжность | порядок и доставка | пакет может потеряться |
| Java | `Socket`, `ServerSocket` | `DatagramSocket` |
| В лабе №4 | HTTP и WebSocket поверх TCP | не используется |

В лабе №2 сокеты открывали вручную.  
В лабе №4 TCP-сокеты открывает Tomcat; вы пишете REST и WebSocket API.

---

## 6. Веб-сокет

**WebSocket** — протокол постоянного двустороннего обмена между браузером и сервером.

Работает поверх **TCP**.  
Адрес:
- `ws://...` — без шифрования;
- `wss://...` — с шифрованием (TLS).

В лабе:

```text
ws://localhost:8075/examples/websocket/chat
```

### Как устанавливается
1. Браузер делает HTTP-запрос с заголовком Upgrade.
2. Сервер соглашается перейти на WebSocket.
3. Дальше по тому же соединению идут сообщения в обе стороны.

### Аннотации сервера
| Аннотация | Когда вызывается |
|---|---|
| `@ServerEndpoint("/websocket/chat")` | задаёт адрес сокета |
| `@OnOpen` | клиент подключился |
| `@OnMessage` | пришло сообщение |
| `@OnClose` | клиент отключился |
| `@OnError` | ошибка |

На клиенте в `chat.xhtml`:

```javascript
Chat.socket = new WebSocket(host);
Chat.socket.send(message);
Chat.socket.onmessage = function (message) { ... };
```

---

## 7. Отличие HTTP от WebSocket

| | HTTP | WebSocket |
|---|---|---|
| Модель | request → response → часто закрытие | одно долгое соединение |
| Кто начинает обмен | обычно клиент каждым запросом | оба после открытия |
| Для чего | страница, API, файл | чат, уведомления, онлайн-обмен |
| Адрес | `http://.../api/html` | `ws://.../websocket/chat` |
| В лабе | `HtmlResource` | `ChatAnnotation` + `chat.xhtml` |

Фраза на защиту:  
«HTTP — короткий цикл запрос/ответ. WebSocket — постоянный канал, сообщения идут туда и обратно без нового соединения на каждое сообщение.»

---

## 8. Отдельные подключения

### HTTP
Каждый вызов REST — отдельный request/response.  
Открытие `/api/html` из браузера и вызов из `HttpClient` в сокете — это отдельные HTTP-запросы.

### WebSocket
Одно подключение обслуживает много сообщений подряд.  
Каждая вкладка чата — своё отдельное WebSocket-соединение и свой объект `ChatAnnotation` со своим `Session`.

В коде это множество:

```java
private static final Set<ChatAnnotation> connections = new CopyOnWriteArraySet<>();
```

`broadcast` проходит по всем подключениям и каждому отправляет текст отдельно.

---

## 9. Как разворачиваем проект

### Часть 1. REST-сервис

1. Создать Java Web Application (Java EE 7, Tomcat 9).
2. Пакет `com.example.service`, класс `HtmlResource`.
3. Файл `WEB-INF/pages/page.html`.
4. Библиотеки: Jersey 2 + `javax.ws.rs-api-2.1.1.jar`.
5. `web.xml`: `ServletContainer`, пакет `com.example.service`, URL `/api/*`.
6. Clean and Build → появляется `dist/WebApplication1.war`.
7. В `conf/server.xml` порт HTTP (у вас **8075**).
8. В `startup.bat` / окружении задать `JAVA_HOME` на JDK 19.
9. Скопировать war в `tomcat/webapps`.
10. Запустить `bin/startup.bat` (из cmd или PowerShell с `.\startup.bat`).
11. Проверить `http://localhost:8075/WebApplication1/api/html`.

Если меняли код:
1. `shutdown.bat`;
2. удалить `webapps/WebApplication1` и `WebApplication1.war`;
3. скопировать новый war;
4. снова `startup.bat`.

### Часть 2. Веб-сокет

1. Проект `TranslateSocket` с пакетом `websocket.chat` и классом `ChatAnnotation`.
2. Собрать `.class` (в NetBeans из‑за `-Xbootclasspath/p` удобнее через `javac`).
3. Остановить Tomcat.
4. Скопировать `ChatAnnotation.class` в:

```text
tomcat/webapps/examples/WEB-INF/classes/websocket/chat/ChatAnnotation.class
```

5. В `chat.xhtml` обработать сообщение `OPEN_HTML:` через `window.open`.
6. Запустить Tomcat.
7. Открыть чат, ввести `html`.

---

## 10. Где задаём веб-сокет и где подключаем сервис

### Где задаём сам веб-сокет

**На сервере** — в `ChatAnnotation.java`:

```java
@ServerEndpoint(value = "/websocket/chat")
public class ChatAnnotation { ... }
```

Полный адрес внутри приложения `examples`:

```text
ws://localhost:8075/examples/websocket/chat
```

**На клиенте** — в `chat.xhtml`:

```javascript
Chat.connect('ws://' + window.location.host + '/examples/websocket/chat');
```

### Где подключение web-сервиса к веб-сокету

В методе `incoming` при команде `html` вызывается `callHtmlService()`, а он делает обычный HTTP GET:

```java
String url = "http://localhost:8075/WebApplication1/api/html";
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder(URI.create(url)).GET().build();
HttpResponse<String> response = client.send(request,
        HttpResponse.BodyHandlers.ofString(StandardCharsets.UTF_8));
```

То есть сокет **не заменяет** сервис: он выступает клиентом REST и просит HTML у `/api/html`.  
Затем:

```java
broadcast("OPEN_HTML:" + HTML_URL);
```

а в `chat.xhtml`:

```javascript
if (message.data.indexOf('OPEN_HTML:') === 0) {
    window.open(url, '_blank');
}
```

Это и есть «добавить веб-сервис в веб-сокет» по методичке.

---

## 11. Методы incoming и broadcast

### `incoming(String message)` — `@OnMessage`

Вызывается, когда клиент отправил текст из поля чата.

Что делает у вас:
1. читает строку;
2. если это `html` — вызывает REST-сервис;
3. рассылает команду открыть HTML и служебное сообщение;
4. иначе просто показывает текст в чате.

### `broadcast(String msg)`

Статический метод рассылки.  
Проходит по всем объектам в `connections` и каждому делает:

```java
client.session.getBasicRemote().sendText(msg);
```

Поэтому сообщение видят все открытые вкладки чата.  
Если отправка не удалась, соединение удаляется из множества.

### Связанные методы жизненного цикла

- `start` (`@OnOpen`) — запоминает `Session`, добавляет клиента в `connections`, пишет «has joined»;
- `end` (`@OnClose`) — удаляет клиента, пишет «has disconnected»;
- `onError` (`@OnError`) — обработка ошибки.

---

## 12. Разбор HtmlResource

```java
@Path("/html")
public class HtmlResource {
    @Context
    private ServletContext servletContext;

    @GET
    @Produces(MediaType.TEXT_HTML)
    public Response getHtmlFile() { ... }
}
```

| Элемент | Смысл |
|---|---|
| `package com.example.service` | пакет из `web.xml` |
| `@Path("/html")` | путь ресурса; полный URL = `/api/html` |
| `@Context ServletContext` | доступ к файлам приложения |
| `@GET` | обрабатывает GET |
| `@Produces(TEXT_HTML)` | ответ — HTML |
| `getResourceAsStream("/WEB-INF/pages/page.html")` | чтение файла из war |
| `Response.ok(html)` | код 200 и тело |
| `Content-Disposition: inline` | открыть в браузере |
| `NOT_FOUND` / `serverError` | 404 / 500 при проблемах |

Файл лежит в `WEB-INF`, поэтому браузер не откроет его напрямую.  
Его отдаёт только сервис.

---

## 13. web.xml и зависимости

### web.xml

```xml
<servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
<param-name>jersey.config.server.provider.packages</param-name>
<param-value>com.example.service</param-value>
<url-pattern>/api/*</url-pattern>
```

- `ServletContainer` — сервлет Jersey;
- `provider.packages` — где искать классы с `@Path`;
- `/api/*` — все такие адреса идут в Jersey.

### Зависимости

| Что | Зачем |
|---|---|
| Jersey 2 | REST-контейнер |
| `javax.ws.rs-api-2.1.1.jar` | аннотации `@Path`, `@GET`, `@Produces` |
| Tomcat 9 | HTTP-сервер и контейнер WebSocket |
| JDK 19 | запуск Tomcat и `HttpClient` |
| `javax.websocket-api` | аннотации сокета при компиляции `ChatAnnotation` |

Импорты `javax.*`, не `jakarta.*`: Tomcat 9 / Java EE 7.

---

## 14. Ответы на вопросы защиты

**Что такое web-сервис?**  
Серверная программа, доступная по сети по стандартному протоколу. У нас REST-сервис на Jersey, который по URL возвращает HTML.

**Что такое веб-сокет? На чём работает (`ws://`)?**  
Протокол постоянного двустороннего обмена. Работает поверх TCP. Схема адреса `ws://` (или `wss://` с шифрованием).

**Чем HTTP отличается от WebSocket?**  
HTTP: короткий запрос-ответ. WebSocket: одно долгое соединение и сообщения в обе стороны.

**Где задаём веб-сокет?**  
Сервер: `@ServerEndpoint("/websocket/chat")` в `ChatAnnotation`.  
Клиент: `new WebSocket('ws://.../examples/websocket/chat')` в `chat.xhtml`.

**Где подключение веб-сервиса к веб-сокету?**  
В `incoming` → `callHtmlService()`: обычный HTTP GET на `http://localhost:8075/WebApplication1/api/html`.

**Что делают `incoming` и `broadcast`?**  
`incoming` обрабатывает сообщение клиента.  
`broadcast` рассылает текст всем подключённым WebSocket-клиентам.

**Как разворачиваем проект?**  
Clean and Build → war в `webapps` → `startup.bat` с `JAVA_HOME`.  
Для сокета: скомпилировать `ChatAnnotation.class` и положить в `examples/.../websocket/chat`, при необходимости поправить `chat.xhtml`, перезапустить Tomcat.

**Где показать `ChatAnnotation` в NetBeans?**  
Проект `TranslateSocket` → Source Packages → `websocket.chat` → `ChatAnnotation.java`.  
На сервере реально работает копия `.class` внутри Tomcat `examples`.

**Request и Response?**  
Request — запрос клиента, Response — ответ сервера. В лабе request = GET `/api/html`, response = HTML-файл.

**Полная фраза про реализацию:**  
«Вариант 3: `HtmlResource` читает `page.html` из `WEB-INF` и возвращает его через GET как `text/html`. Браузер открывает `/api/html`. Веб-сокет задан аннотацией `@ServerEndpoint` и страницей `chat.xhtml` по протоколу `ws://`. По команде `html` метод `incoming` вызывает REST-сервис через `HttpClient`, а `broadcast` отправляет клиентам сигнал открыть HTML.»

---

## 15. Apache Kafka — необходимый минимум

В методичке лабораторной №4 Kafka нет. Ниже — короткий конспект на случай вопросов по Kafka.

### Что такое Kafka

**Apache Kafka** — распределённая система обмена сообщениями (брокер событий).  
Продюсеры пишут сообщения в топики, консьюмеры читают их. Сообщения хранятся на диске и могут читаться много раз разными потребителями.

Отличие от обычной очереди «взял и удалил»: в Kafka сообщение остаётся в топике заданное время (retention), а консьюмер сам двигает своё смещение (offset).

### Основные понятия

| Понятие | Что это |
|---|---|
| **Broker** | Сервер Kafka. Кластер = несколько брокеров |
| **Topic (топик)** | Именованный канал/категория сообщений, например `orders` или `logs` |
| **Partition (партиция)** | Часть топика. Топик делится на одну или несколько партиций |
| **Producer (продюсер)** | Кто **пишет** сообщения в топик |
| **Consumer (консьюмер)** | Кто **читает** сообщения из топика |
| **Consumer group** | Группа консьюмеров, которые вместе читают топик: каждая партиция в один момент достаётся одному члену группы |
| **Offset** | Номер сообщения внутри партиции. По нему консьюмер знает, до куда дочитал |
| **Record / message** | Одно сообщение: ключ, значение, timestamp, иногда заголовки |
| **ZooKeeper / KRaft** | Служба координации кластера (в новых версиях чаще KRaft вместо ZooKeeper) |

### Топик и партиции

```text
Топик: orders
├── partition 0: [msg0][msg1][msg2]...
├── partition 1: [msg0][msg1]...
└── partition 2: [msg0][msg1][msg2][msg3]...
```

- Внутри **одной партиции** порядок сообщений сохраняется.
- Между партициями общий порядок не гарантируется.
- Больше партиций → выше параллелизм чтения и записи.
- Ключ сообщения обычно определяет, в какую партицию оно попадёт (одинаковый ключ → одна партиция).

### Продюсер и консьюмер

**Продюсер** отправляет запись в топик (часто с ключом и значением).  
**Консьюмер** подписывается на топик и читает новые записи.

Консьюмеры одной **consumer group**:
- делят партиции между собой;
- одно сообщение из партиции обрабатывает один член группы;
- разные группы читают один и тот же топик независимо (каждая со своим offset).

### Offset

Offset — курсор чтения в партиции.

- после обработки консьюмер фиксирует offset (commit);
- при перезапуске продолжает с последнего зафиксированного места;
- можно читать «с начала» (`earliest`) или «только новые» (`latest`).

### Зачем нужна Kafka

- развязать отправителя и получателя (asynchronous messaging);
- выдерживать пики нагрузки: сообщения буферизуются в топике;
- несколько независимых потребителей одних и тех же данных;
- логи, события, потоковая обработка, обмен между микросервисами.

### Kafka vs HTTP / WebSocket (для сравнения на защите)

| | HTTP / REST | WebSocket | Kafka |
|---|---|---|---|
| Модель | запрос → ответ | постоянный диалог двух сторон | публикация в топик / чтение из топика |
| Кто связан | клиент знает сервер | браузер ↔ один сервер | продюсер и консьюмер могут не знать друг друга |
| Хранение | обычно не хранит сообщения | не очередь | да, хранит в топике |
| Масштаб | один ответ одному клиенту | рассылка своим подключённым клиентам | много потребителей, партиции |

### Короткие ответы

**Что такое Kafka?**  
Распределённый брокер сообщений/событий: пишут в топики, читают из топиков.

**Что такое топик?**  
Логический канал сообщений с именем.

**Что такое партиция?**  
Часть топика для параллельной записи и чтения; внутри партиции есть порядок.

**Что такое продюсер?**  
Клиент, который отправляет сообщения в топик.

**Что такое консьюмер?**  
Клиент, который читает сообщения из топика (часто в составе consumer group).

**Что такое offset?**  
Порядковый номер сообщения в партиции; позиция чтения консьюмера.
