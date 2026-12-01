# Указатель инженерных правил

Перед изменением прочитай **все подходящие строки**, а не только первую. Ссылки с якорем ведут на нужный раздел: читай его до следующего заголовка того же уровня. Технологические профили применяй только там, где проект выбрал соответствующую технологию.

## По задаче

| Что меняешь | Что читать |
|---|---|
| Use case или доменное поведение в DDD-проекте | [Краткая основа](docs/ddd-style-guide.md#core-rules), [граница координации и бизнес-логики](docs/ddd-style-guide.md#responsibility-boundary), [скелет use case](docs/ddd-style-guide.md#use-case-skeleton) |
| Новый тип, порт, адаптер или зависимость между модулями | [Направление зависимостей и владение](docs/architecture.md#условный-профиль-модульный-ddd-и-hexagonal-architecture), [размещение ответственности](docs/architecture.md#type-placement), [контракты портов](docs/ddd-style-guide.md#ports) |
| Создание, нормализация или восстановление агрегата | [Создание и value objects](docs/ddd-style-guide.md#creation-and-values), [восстановление](docs/ddd-style-guide.md#reconstitution) |
| Переход состояния, дочерние сущности или конкурентная запись | [Состояние и no-op](docs/ddd-style-guide.md#state-changes), [коллекции](docs/ddd-style-guide.md#collections), [конкурентность](docs/ddd-style-guide.md#concurrency) |
| Доступ, связь агрегатов или внешняя синхронизация | [Идентичность и доступ](docs/ddd-style-guide.md#identity-and-access), [координация агрегатов](docs/ddd-style-guide.md#multiple-aggregates), [синхронизация](docs/ddd-style-guide.md#synchronization) |
| Запрос, сигнатура, DTO, payload или контракт ошибки | [Чтение и списки](docs/ddd-style-guide.md#queries), [Command / Query / Result](docs/ddd-style-guide.md#signatures), [границы payload](docs/ddd-style-guide.md#payload-contracts), [ошибки](docs/ddd-style-guide.md#exceptions) |
| Событие, эффект после коммита или длительный процесс | [События и доставка](docs/ddd-style-guide.md#events), [оркестрация длительных процессов](docs/ddd-style-guide.md#process-orchestration) |
| Новая настройка, флаг или вспомогательный тип | [Границы конфигурации](docs/architecture.md#configuration-scope), [простота без лишних обёрток](docs/ddd-style-guide.md#keep-code-simple) |
| Тесты, приёмка или сдача изменения | [Сценарное тестирование](docs/testing.md#scenario-tests), [наборы проверок](docs/testing.md#разделение-проверок), [финальный гейт](docs/testing.md#гейт-перед-мержем); для DDD-правок — [чек-лист](docs/ddd-style-guide.md#completion-checklist) |

## По технологии

| Если работа затрагивает | Что читать |
|---|---|
| Temporal workflow, activity или повторный старт | [Temporal](docs/technology/temporal-usage.md) |
| Транзакционную публикацию и повторную доставку | [Transactional Outbox](docs/technology/outbox-usage.md) |
| Бины, транзакции или HTTP-адаптер на Spring Boot | [Spring Boot](docs/technology/spring-boot-usage.md) |
| Рукописный Java-код | [Java](docs/technology/java-usage.md) |
| Контекст выполнения, потоки, callbacks или async-код | [Виртуальные потоки и контекст](docs/technology/java-usage.md#virtual-threads-context) |
| HTTP-контракт, кодогенерацию или публичные ошибки | [OpenAPI](docs/technology/openapi-usage.md) |
| Схему, запросы, миграции или генерацию запросов на выбранном стеке | [PostgreSQL / jOOQ / Liquibase](docs/technology/postgresql-persistence-usage.md) |
| Контейнеры и реальные зависимости тестов | [Testcontainers](docs/technology/testcontainers-usage.md) |
