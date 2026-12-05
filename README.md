Vector
=========

Роль для установки Вектора

Requirements
------------

- Ansible >= 2.18.3 (It might work on previous versions, but we cannot guarantee it)

Role Variables
--------------
All variables which can be overridden are stored in defaults/main.yml file as well as in table below.

| Name           | Default Value | Description                        |
| -------------- | ------------- | -----------------------------------|
| `vector_user` | "vector" | Пользователь - владелец каталогов вектора(конфиги, логи, данные) |
| `vector_group` | "vector" | Группа - владелец каталогов вектора(конфиги, логи, данные) |
| `vector_dpkg_src` | "https://github.com/vectordotdev/vector/releases/download/v0.62.0/vector_0.62.0-1_amd64.deb" | Ссылка на deb пакет вектора |
| `vector_config` | см. [`defaults/main.yml`](defaults/main.yml) | Полный конфиг Vector. |

### Default `vector_config`

```yaml
vector_config:
  data_dir: "{{ vector_data_dir }}"
  sources:
    journald:
      type: "journald"
      include_units: ["ssh", "cron"]
  sinks:
    file_out:
      type: "file"
      inputs: ["journald"]
      path: "{{ vector_log_dir }}/export.log"
      encoding:
        codec: "json"
```

Example Playbook
----------------
```
---
  hosts: all
  roles:
    - vector
```

License
-------

BSD
