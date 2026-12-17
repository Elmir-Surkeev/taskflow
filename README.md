# Taskflow

REST API для управления задачами. Проект в начале пути: ниже видно, что уже есть и что в плане.

## Готово

- каркас Spring Boot с пакетами `controller`, `service`, `repository`, `domain`
- сущность `User` с ролью
- первая миграция Flyway: таблица `users` и индекс по email
- логин и пароль к базе берутся из переменных окружения

## В плане

- [ ] проекты и задачи: создание, чтение, изменение, удаление
- [ ] вход по JWT и проверка ролей
- [ ] тесты
- [ ] Docker

## Технологии

Java 17, Spring Boot 3.5, Spring Data JPA, PostgreSQL, Flyway, Lombok, Maven

## Запуск

1. Создайте в PostgreSQL базу `taskflow`.
2. Задайте `DB_USERNAME` и `DB_PASSWORD`, если они отличаются от `postgres` и `secret`.
3. Запустите:

```bash
./mvnw spring-boot:run
```
