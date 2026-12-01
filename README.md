# Socks Warehouse
Ссылка на задание: https://github.com/Hexlet/ru-test-assignments/blob/main/java/raiffeisen/cib-interns-test-task.md

Простое REST API приложение для учёта носков на складе.

## Возможности

- Добавление носков на склад (`income`).
- Выдача носков со склада (`outcome`).
- Получение количества носков по цвету и содержанию хлопка.
- Фильтрация складских остатков.

## Технологии

- Java
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Maven

## Запуск

1. Установить PostgreSQL.
2. Создать базу данных `socks_warehouse`.
3. Указать пароль базы данных через переменную окружения `DB_PASSWORD`.
4. Открыть проект в IntelliJ IDEA.
5. Запустить приложение.

Приложение использует порт `8080`.

## API

| Метод | Endpoint | Назначение |
|---|---|---|
| POST | `/api/socks/income` | Добавление носков |
| POST | `/api/socks/outcome` | Выдача носков |
| GET | `/api/socks?color=red&operation=equal&cottonPart=100` | Получение остатков |

### Пример запроса

```json
{
  "color": "red",
  "cottonPart": 100,
  "quantity": 10
}
```

### Пример результата

После успешного добавления носков API возвращает результат операции. Точный формат ответа зависит от реализации приложения.
