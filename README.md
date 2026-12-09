# Ansible Weather App

Учебный проект: инвентарь и плейбуки Ansible для двух серверов (Docker-контейнеры с SSH).

## Состав

- `inventory.ini` — описание серверов `web1` и `web2` через алиасы, группы `staging`, `production`, `webservers`, локальный `localhost`.
- `playbook.yml` — установка Nginx (`apt`: `state: present`, `update_cache: true`, `cache_valid_time: 3600`) и запуск службы (`service`: `started`, `enabled`), `become: true`.
- `install-git.yml` — установка Git через `apt`.
- `remove-git.yml` — удаление Git (`state: absent`).
- `Dockerfile` — образ Ubuntu с SSH для тестовых серверов.

## Проверки

- `ansible-inventory -i inventory.ini --graph` — дерево групп: `webservers` → `staging` (web1) + `production` (web2), `localhost` в `ungrouped`.
- `ansible webservers -i inventory.ini -m ping` — `pong` от обоих серверов.
- `ansible staging -i inventory.ini -m ping` — только web1.
- `ansible webservers -i inventory.ini -m ping --limit web2` — только web2.
- `ansible localhost -i inventory.ini -m ping` — `pong` локально.
- Пользователь SSH задан в `inventory.ini` (`ansible_user`), адреса — только там, в плейбуках их нет.

## Идемпотентность

- Повторный `playbook.yml` → `changed=0`.
- Повторный `remove-git.yml` → `changed=0`.

## Nginx в Docker

Контейнеры без systemd, поэтому `systemctl is-active nginx` неприменим. Работоспособность подтверждена через `pgrep -a nginx` (мастер-процесс и воркеры запущены) и `curl` (HTTP 200). После удаления Git Nginx продолжает работать.

## Запуск

```bash
ansible-playbook -i inventory.ini playbook.yml
ansible-playbook -i inventory.ini install-git.yml
ansible-playbook -i inventory.ini remove-git.yml
```