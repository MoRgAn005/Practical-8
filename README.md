# Практическая работа №8. Фильтры Ansible

Цель: настроить Nginx на двух учебных серверах и вывести на странице имя сервера в верхнем регистре и время развёртывания.

## Запуск (Docker Desktop с Linux-контейнерами или Docker Engine с Compose v2)

Открой папку проекта в VS Code и терминал в этой папке. Проверь `docker version` и `docker compose version`. Для первого запуска нужны интернет и свободные локальные порты 8081 и 8082. На Windows Docker Desktop должен быть запущен.

1. Создать и запустить два учебных Linux-сервера:

   ```bash
   docker compose up -d --build web1 web2
   ```

2. Проверить подключение по SSH через Ansible:

   ```bash
   docker compose run --rm --build controller ansible -i inventory.ini webservers -m ping
   ```

3. Запустить плейбук (установка Nginx при первом запуске может занять время):

   ```bash
   docker compose run --rm controller ansible-playbook -i inventory.ini playbook.yml
   ```

4. Открыть в браузере http://localhost:8081 и http://localhost:8082. На первой странице должно быть WEB1, на второй WEB2. Сравнить с фактическими именами:

   ```bash
   docker compose exec web1 hostname
   docker compose exec web2 hostname
   ```

5. Через несколько секунд повторить команду запуска плейбука из пункта 3. Обновить обе страницы браузера (Ctrl+F5). Время должно измениться, а задача `Update web page` сообщить `changed` для обоих серверов. Сделать скриншоты реальных результатов.

## Что находится в проекте

- `inventory.ini` — группа webservers и параметры SSH для учебных контейнеров.
- `playbook.yml` — сбор фактов, вывод имени через debug, настройка Nginx и развёртывание страницы.
- `templates/index.html.j2` — имя из ansible_facts с фильтром upper и время из date_time.iso8601.
- `files/nginx-default.conf` — конфигурация Nginx.
- `compose.yaml` и `docker/` — только среда для воспроизведения работы без предыдущих практических. SSH-ключ создаётся автоматически в отдельном Docker-томе и не хранится в Git. Проверка ключа сервера настроена на accept-new для изолированной учебной среды.

Время на странице — время сбора фактов целевого сервера в UTC, а не время открытия страницы браузером. Если запустить playbook позже, оно обновится. При отключённом сборе фактов и отсутствии кеша шаблон не сможет получить эти значения.

## Отправка в Git

Если в папке ещё нет репозитория, создай пустой репозиторий на GitHub, затем выполни в терминале проекта (замени URL на адрес своего репозитория):

```bash
git init
git add .
git commit -m "Practice 8: Ansible filters"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Если работаешь в уже существующем репозитории, не выполняй повторно git init или remote add: используй git status, git add, git commit, git push. Отправь преподавателю ссылку и, если нужны, скриншоты запуска и двух страниц.

## Остановка

```bash
docker compose down
```

Для уже имеющихся Debian/Ubuntu-серверов Docker не обязателен: можно изменить inventory.ini (IP-адреса, имя пользователя, путь к SSH-ключу, проверку ключей сервера) и выполнить ansible-playbook непосредственно из Linux или WSL. Потребуется доступ SSH и право sudo. Пути конфигурации и HTML выбраны стандартные для Debian, так как предыдущей практической работы нет.
