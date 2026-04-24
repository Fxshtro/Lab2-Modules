# Workflow для ЛР2

## 1. Issue
1. Создать Issue с названием: `ЛР2: требования и сценарии`.
2. В описании указать, что в `docs/` должны быть добавлены:
   - `requirements.md`
   - `scenarios.md`

## 2. Ветка
1. Создать ветку: `docs/requirements-scenarios`.
2. Выполнять работу только в этой ветке.

## 3. Коммит
Использовать сообщение коммита:

`docs: add requirements and scenarios`

## 4. Pull Request
Создать PR из `docs/requirements-scenarios` в `main`.

Описание PR должно содержать:
- цель;
- что добавлено;
- как проверить;
- `Closes #<номер issue>`.

## 5. Критерий готовности
PR считается готовым, если:
- в репозитории есть `docs/requirements.md` и `docs/scenarios.md`;
- оба файла покрывают требования ЛР2;
- в `docs/scenarios.md` есть раздел `Проверяемость`.