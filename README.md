# Лабораторна робота №1 — «Розробка простого корпоративного додатку за допомогою Java Spring»

**Варіант 1:** Система управління співробітниками компанії.

## Стек
Java 17, Spring Boot 3.3, Spring Web, Spring Data JPA, Bean Validation, H2 (in-memory).

## Запуск
```bash
mvn spring-boot:run
```
Додаток стартує на `http://localhost:8080`. Консоль БД: `http://localhost:8080/h2-console`
(JDBC URL: `jdbc:h2:mem:employeesdb`, user `sa`, пароль порожній).

## Структура
```
model/       Employee, Department, Project (JPA-сутності)
repository/  JpaRepository-інтерфейси
dto/         Dtos (record-и з валідацією)
service/     EmployeeService (бізнес-логіка, логування)
controller/  REST-контролери
exception/   ResourceNotFoundException + GlobalExceptionHandler
```

## Зв'язки
* `Employee` → `Department`: `@ManyToOne`
* `Department` → `Employee`: `@OneToMany(mappedBy = "department")`
* `Employee` ↔ `Project`: `@ManyToMany` (таблиця `employee_project`)

## REST API
| Метод | URL | Опис |
|---|---|---|
| POST | /api/departments | створити відділ |
| GET | /api/departments | список відділів |
| GET | /api/departments/{id}/employees | співробітники відділу |
| POST | /api/projects | створити проєкт |
| GET | /api/projects | список проєктів |
| GET | /api/employees | усі співробітники |
| GET | /api/employees/{id} | співробітник за id |
| POST | /api/employees | додати співробітника |
| PUT | /api/employees/{id} | оновити співробітника |
| DELETE | /api/employees/{id} | видалити співробітника |
| POST | /api/employees/{employeeId}/projects/{projectId} | додати співробітника до проєкту |

## Тестування (cURL)
```bash
# 1. Відділ і проєкт
curl -X POST localhost:8080/api/departments -H "Content-Type: application/json" -d '{"name":"IT"}'
curl -X POST localhost:8080/api/projects -H "Content-Type: application/json" \
     -d '{"name":"CRM","description":"Внутрішня CRM-система"}'

# 2. Створення співробітника
curl -X POST localhost:8080/api/employees -H "Content-Type: application/json" \
     -d '{"firstName":"Іван","lastName":"Петренко","email":"ivan@company.com","position":"Developer","salary":2500,"departmentId":1}'

# 3. Оновлення
curl -X PUT localhost:8080/api/employees/1 -H "Content-Type: application/json" \
     -d '{"firstName":"Іван","lastName":"Петренко","email":"ivan@company.com","position":"Senior Developer","salary":3500,"departmentId":1}'

# 4. Список співробітників відділу
curl localhost:8080/api/departments/1/employees

# 5. Додавання до проєкту
curl -X POST localhost:8080/api/employees/1/projects/1

# 6. Перевірка валідації (очікується 400)
curl -i -X POST localhost:8080/api/employees -H "Content-Type: application/json" \
     -d '{"firstName":"","lastName":"X","email":"bad","salary":-5}'

# 7. Неіснуючий запис (очікується 404)
curl -i localhost:8080/api/employees/999

# 8. Видалення (очікується 204)
curl -i -X DELETE localhost:8080/api/employees/1
```

## Висновок
У ході роботи було створено REST-додаток на Spring Boot: описано JPA-сутності зі зв'язками
`ManyToOne` та `ManyToMany`, реалізовано репозиторії на базі `JpaRepository`, CRUD-операції
через `@RestController`, додано валідацію (`@Valid`), DTO, логування та глобальну обробку винятків.
