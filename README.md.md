### Сервис рекомендаций пользователям банковских продуктов.

### Разработчики:
[Irina Serebryakova](https://github.com/IrinaSerebryakova)
### Язык программирования:
**Java**

### Стек технологий:
**Среда выполнения Java:**
_Для запуска приложения требуется Java Development Kit (JDK) версии 17 или выше._

**Базы данных:**

_H2 в формате read-only_

_PostgreSQL (версия 13 или выше)_

Убедитесь, что база данных создана и доступна по сети.
Настройте пользователя с правами на чтение/запись в базу данных.

**Библиотека миграций:**
_Liquibase_

**Система управления версиями:**
_Git_

**Библиотеки и фреймворки:**
_Spring Boot_
_Spring Web_
_Spring MVC_
_Spring Data JPA_
_Spring Security_

**Тестирование API:**
_Swagger_

**HTML-страницы:**
_Thymeleaf_
для отображения таблицы книг в веб-интерфейсе
_Bootstrap_
для стилизации таблицы книг

**Система сборки:**
_Maven_

[Требования к проекту]
Разработать небольшой веб-сервис с авторизацией и возможностью управления списком книг.
1. Авторизация по логину и паролю (можно in-memory, без регистрации)
2. Добавлять, редактировать, удалять книги
3. Хранить поля: id, vendorCode, title, year, brand, stock, price. Все данные сохраняются в базу данных.
4. Выводить список книг в виде таблицы (Bootstrap+Thymeleaf)
5. Поддерживать пагинацию и фильтрацию по title, brand, year
6. REST API: GET /api/books, POST /api/books, PUT /api/books/{id}, DELETE /api/books/{id}

Документация REST API:
[Bookman](http://localhost:8080/swagger-ui/index.html)

**PostgreSQL**

# PostgreSQL
spring.datasource.url= jdbc:postgresql://localhost:5432/books
spring.datasource.username= bookman
spring.datasource.password= 123
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

server.port=8080

# Spring
spring.application.name= bookman
spring.jpa.hibernate.ddl-auto= update
springdoc.swagger-ui.path=/swagger-ui.html
springdoc.swagger-ui.enabled=true
springdoc.api-docs.enabled=true
spring.jpa.properties.hibernate.format_sql=true

# Liquibase
spring.liquibase.enabled=true
spring.liquibase.change-log= classpath:liquibase/changelog-master.yml