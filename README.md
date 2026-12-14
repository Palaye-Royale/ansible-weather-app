# Ansible Weather App

Учебный проект: инвентарь и плейбуки Ansible для двух серверов (Docker-контейнеры с SSH).

## Состав

- `inventory.ini` — описание серверов `web1` и `web2` через алиасы, группы `staging`, `production`, `webservers`, локальный `localhost`.
- `playbook.yml` — установка Nginx (`apt`: `state: present`, `update_cache: true`, `cache_valid_time: 3600`) и запуск службы (`service`: `started`, `enabled`), `become: true`.
- `install-git.yml` — установка Git через `apt`.
- `remove-git.yml` — удаление Git (`state: absent`).
- `Dockerfile` — образ Ubuntu с SSH для тестовых серверов.

## Запуск

```bash
ansible-playbook -i inventory.ini playbook.yml
ansible-playbook -i inventory.ini install-git.yml
ansible-playbook -i inventory.ini remove-git.yml
```



## Настраиваемый сайт на Nginx (templates)

Плейбук `site.yml` разворачивает сайт с параметрами из переменных:
- `app_name` — название сайта (подставляется в HTML и конфиг);
- `root_dir` — каталог сайта (по умолчанию `/var/www/weather-app`);
- `nginx_port` — порт прослушивания (по умолчанию `8080`).

### Состав
- `templates/index.html.j2` — HTML-страница с `{{ app_name }}` и `{{ root_dir }}`.
- `templates/nginx.conf.j2` — конфиг Nginx с `{{ nginx_port }}` и `{{ root_dir }}`.
- `site.yml` — создаёт каталог, рендерит страницу и конфиг, включает сайт и перечитывает Nginx.

### Запуск
```bash
ansible-playbook -i inventory.ini site.yml
```

## Ansible: циклы, блоки и обработчики

Плейбук `site.yml` оптимизирован:
- **Переменные (мапа)**: параметры сайта вынесены в словарь `site_config` (название, каталог, порт).
- **Циклы (`loop`)**: пакеты (`nginx`, `git`, `curl`, `htop`) заданы списком и устанавливаются одной задачей.
- **Блоки (`block` + `when`)**: задачи настройки сайта сгруппированы и выполняются только для ОС семейства Debian.
- **Обработчики (`handler` + `listen`)**: перезагрузка Nginx вынесена в хендлер, который срабатывает по событию `notify: "reload nginx"` только при изменении конфигурации.

### Состав
- `site.yml` — установка пакетов циклом, настройка сайта в блоке с условием, вызов хендлера при изменениях.
- `templates/index.html.j2` — использует `{{ site_config.app_name }}` и `{{ site_config.root_dir }}`.
- `templates/nginx.conf.j2` — использует `{{ site_config.nginx_port }}` и `{{ site_config.root_dir }}`.