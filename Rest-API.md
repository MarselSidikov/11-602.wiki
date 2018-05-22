# REST API

[Tutorial](http://www.restapitutorial.ru/)

1) Без состояний (сессии не используются)
2) Ориентируемся на ресурсы
3) Используем методы HTTP, чтобы показать, какое действие мы можем сделать.
4) Протокол HTTP
5) Формат обмена данными - JSON

## REST в Spring

* @RestController
* JacksonMapper
* @ResponseBody
* @RequestBody
* ResponseEntity<T>
* @PathVariable, @RequestParam

## Примеры запросов

* Добавить пользователя

```
POST /users
```

* Добавить друга

```
POST /users/3/friends

BODY 

{
	"userId" : 5
}
```

* Получить всех черных друзей 4-го пользователя, которые старше 30 лет

```
GET /users/4/friends?minAge=30&color=black
```
