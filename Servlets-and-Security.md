# Spring и Сервлеты = LOVE

## Подключение Spring Context к Servlets API

### Способ первый

* Загрузить spring-контекст внутри метода init сервлета и доставать оттуда бины.

Недостатки: у каждого сервлета будет свой spring-контекст, что неправильно по определению.

Решение: сделать один spring-контекст для всех сервлетов

### Способ второй

* Поскольку у сервлетов есть свой servlet-контекст, можно передать spring-context туда, предварительно его проинициализировав, далее каждый сервлет дергает spring-контекст как атрибут servlet-контекста.

Испольуется ServletListener.

По MVC

- DispatcherServlet
- HandlerMapping
- ViewResolver
- Интерфейс Controller
- @Controller + @RequestMapping

## Spring Security

* Предоставляет каркас для обеспечения безопасности приложения

* Чтобы Spring Security мог обеспечить безопасность вашего приложения, необходимо сопоставить ваши классы-модели с моделями утврежденными в Spring (User -> UserDetals), и далее сказать, как имеено следует доставать пользователя (UserDetailsService)

* Чтобы обеспечить remember-me, необходимо создать таблицу PersistentLogins и передать dataSource бину tokenRepository

### Principal, UserDetails
