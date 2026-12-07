# Ansible Collection - my_own_namespace.yandex_cloud_elk

Коллекция содержит кастомный модуль `my_own_module` и роль `my_own_role` для создания текстовых файлов на целевом хосте.

## Состав коллекции

* **Модуль:** `my_own_namespace.yandex_cloud_elk.my_own_module` — создаёт файл по заданному пути `path` с содержимым `content`.
* **Роль:** `my_own_namespace.yandex_cloud_elk.my_own_role` — обёртка над модулем с параметрами по умолчанию.

## Переменные роли (`my_own_role`)

| Переменная | Значение по умолчанию | Описание |
| :--- | :--- | :--- |
| `my_own_module_path` | `/tmp/role_default_file.txt` | Путь к создаваемому файлу |
| `my_own_module_content` | `Default content from my_own_role` | Текст внутри файла |

## Пример использования в Playbook

```yaml
---
- name: Run my_own_role
  hosts: localhost
  connection: local
  roles:
    - role: my_own_namespace.yandex_cloud_elk.my_own_role
      vars:
        my_own_module_path: "/tmp/test.txt"
        my_own_module_content: "Hello, World!"
```
