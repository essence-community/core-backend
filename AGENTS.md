# Ungate

HTTP-шлюз Essence/CORE (`ungate` 3.1.0). Запрос `query` + `action` идёт так: контекст по `cv_path` (по умолчанию `/api`) → сессия → data-плагины → провайдер. Действия: `sql`, `dml`, `auth`, `file`, `upload`, `getfile`.

Подробности: `README.md`. Планы изменений: `openspec/config.yaml`.

## Куда править

| Поведение | Каталог |
| --- | --- |
| HTTP, сессии, админка, загрузка плагинов | `server/` |
| Интерфейсы и базовые классы плагинов | `plugininf/` (`NullPlugin`, `NullProvider`, `NullContext`) |
| Маршрут API | `contexts/` |
| Данные и авторизация | `providers/` |
| Обработка запроса | `plugins/` |
| Уведомления, семафоры | `events/` |
| Расписание | `schedulers/` |
| Схема PostgreSQL | `dbms*`, Liquibase. Сначала `dbms`, потом зависимые |

Плагин подключается полем `ck_d_plugin` в YAML, не новым импортом в ядро. Конфиг рантайма — YAML в `resources/config/` (`PROPERTY_DIR`). TOML не добавлять. Логер — обёртка pino в `plugininf/lib/Logger.ts` (снаружи интерфейс `IRufusLogger`), конфиг `logger.json` (`LOGGER_CONF`).

Меняй только пакет, которому принадлежит поведение. `bin/` — результат сборки, его не редактировать.

## Сборка

Node `>= 22`, Yarn Classic workspaces.

```bash
yarn build
```

`gulp all` пишет артефакты в `bin/`. Тестового набора нет. Для TypeScript проверка — успешный `yarn build`. Если затронуты HTTP, сессия или параметры плагина и это не прогнано, так и напиши.

## Стиль

Prettier: отступ 4, точки с запятой, двойные кавычки, висячая запятая. Комментарии в коде — по-русски, как в соседнем файле. Имена, пути и ключи конфига не переводить.

Новый плагин наследует существующий базовый класс и отдаёт параметры через `getParamsInfo()`. Зависимость или абстракцию на один вызов не добавлять.

```typescript
export = GridToExcel;
```

## Колонки БД

В SQL и в `name` у TypeORM колонка всегда с префиксом. Свойство entity — без префикса, camelCase. Не писать префикс в имя свойства и не убирать его из `name` и из SQL.

| Префикс | Смысл | Свойство |
| --- | --- | --- |
| `ck_` | идентификатор | `id` |
| `ck_r_` | FK / relation | `page`, `provider` |
| `ck_d_` | идентификатор справочника | `plugin` |
| `cv_` | текст | `name`, `description` |
| `cn_` | число | `order`, `action` |
| `cl_` | флаг, в БД 0/1 | `isRequired` |
| `cd_` | дата | `birthDate` |
| `ct_` | дата и время | `create` |
| `cj_` | JSON | `params`, `data` |
| `cct_` | длинный JSON-текст | `body` |
| `ca_` | JSON-массив | `items` |
| `cb_` | binary или blob | `file` |
| `cr_` | enum | `type`, `access` |
| `cc_` | CLOB или длинный текст | `query` |

```typescript
@Column({ name: "ck_r_page", nullable: false })
page!: string;
```

## Функции Postgres

Пакетов нет. Один пакет — схема и файл `dbms/s_mp/<schema>.sql`. `<name>` совпадает на обоих слоях (`patcher`, `meta`, `scenario`). JSON не разбирать в `p_modify_*`, DML не класть в `pkg_json_*`. `f_modify_*` вызывает `p_modify_*`.

| Слой | Схема | Функция | Вход |
| --- | --- | --- | --- |
| JSON | `pkg_json_<name>` | `f_modify_<entity>` | `pc_json jsonb`, обычно `pv_user`, `pk_session`. Возврат `varchar` с JSON (`ck_id`, `cv_error`) |
| DML | `pkg_<name>` | `p_modify_<entity>` | rowtype (`INOUT pot_*`), не JSON |

```sql
pkg_json_meta.f_modify_page(...)
pkg_meta.p_modify_page(pv_action, pot_page, ...)
```
