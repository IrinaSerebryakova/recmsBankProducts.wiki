### Командная работа по созданию сервиса рекомендаций пользователям банковских продуктов.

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

**Тестирование API:**
_Swagger_

**Фреймворк для unit-тестирования:**
_JUnit_

**Система сборки:**
_Maven_

[Требования к проекту](https://github.com/IrinaSerebryakova/recmsBankProducts/wiki/%D0%A4%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D0%BE%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%82%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%BA-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%83)

[Трейсинг требований](https://github.com/users/IrinaSerebryakova/projects/2/views/6?sliceBy%5BcolumnId%5D=)

[Диаграмма вариантов использования системы](https://img.plantuml.biz/plantuml/png/NL5BIWD15DpFAHvP6J0RbxEG15Vk1F40Wvb5C9D8PaJSJHBHY44l88XuWSbdJ3CPsokyToFhTOS8BlhtkkfLTNKxpQ9HTfFqW_IgDxYEHb52qMKs79rdT_sOejiu7IPnqE0tBlaROyrVN4hUe2YbJZVf3G8tKwjrJ0VyoJ-ISy5BtiehS1C2mO1OSCr67b4QSuKAJhJ76jvwm27Xsl82KBrHlenbmWM6SJl3bKoRGSZlm6rbpXkiImSezHnw8nTft8Hf3vf2TzSi1wf2iNQlMOFtW9QmOdX3dRDJRA08PmvZvKdcyaA-ESRAsQfRS6ZLbal1YuNyiRDOWbcGqY5XKB1WQGOhBlxi7S7V2I-q8LZF-WQVLuLbvdtyYqARoBrhLtldyCQMD5wPgQwFLEEq-asgpsPl4fBjUD3Lp_u5)

[Диаграмма классов](https://github.com/IrinaSerebryakova/recmsBankProducts/wiki/%D0%94%D0%B8%D0%B0%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2)

Документация REST API:
[Recommendation Service](http://localhost:8080/swagger-ui/index.html)

**Команды для сборки JAR-архива**
Убедитесь, что Maven установлен и доступен через командную строку:
mvn -v
Выполните следующую команду в корневой директории проекта:
mvn clean package
После сборки JAR-архива приложение можно запустить с помощью команды:
java -jar target/command.jar

**Настройка переменных среды**

**H2**

application.recommendations-db.url= jdbc:h2:file:./transaction

**PostgreSQL**

spring.datasource.url= jdbc:postgresql://localhost:5432/dynamic_rules
spring.datasource.username= user
spring.datasource.password= 123
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect